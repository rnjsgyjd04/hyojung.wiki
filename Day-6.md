# Day 6 Activities


## Data Collection


This is my tasks
-one
-two
-three

this is a ordered list
1. one again
2. two again.

math would be
the formula is ~~

## images

This is a start of data collection

```
sudo apt install pip
```

////////

# HandsOn Day 6 Report
**Task:** IMU Smooth Data Collection & Classification Benchmark  
**Repository:** Flow the Codes @ http://github.com/venki666/embai

---

## 1. Objective
Build a reliable pipeline to collect **stable IMU data** for **slow-moving actions**, construct a labeled dataset, and benchmark classification algorithms.

### **Classifiers Evaluated**
- Decision Tree  
- Random Forest  
- SVM (RBF Kernel)  
- MLP Neural Network  
- MLP-BP Neural Network (epoch loop + early stopping)

---

## 2. Data Collection (IMU_SD_ST_AGE.ino / Smooth Logging)

### 2.1 Hardware & Sampling
- **Device:** M5 (built-in IMU) + SD Card  
- **Sampling rate:** **100 Hz** (`SENSOR_RATE = 100.0f`)  
- **Recording control:** Button **A** toggles recording **ON/OFF**

### 2.2 Smoothing (Low-pass / Exponential Moving Average)
To reduce sensor noise, an EMA-style low-pass smoothing filter was applied:

\[
x_{\text{smooth}} = \alpha x_{\text{raw}} + (1-\alpha)x_{\text{smooth(prev)}}
\]

- **ALPHA = 0.2**, chosen for stable smoothing suitable for slow motion.

### 2.3 Sensor Fusion (Madgwick Filter)
- Orientation (**roll/pitch/yaw**) computed using the **Madgwick** filter.
- Madgwick update uses **raw IMU data** (fast response).
- Logged signals are the **smoothed IMU signals** plus fused orientation.

### 2.4 CSV Logging Format
Each sample is logged with the following columns:

`timestamp, ax_smooth, ay_smooth, az_smooth, gx_smooth, gy_smooth, gz_smooth, roll, pitch, yaw`

### 2.5 File Naming (Per-Action Recording)
A unique filename is generated at recording start:

`/imu_smooth_<millis>.csv`

This enables separate CSV logs for each action recording.

---

## 3. Dataset & Feature Engineering

### 3.1 Classes (5 Actions)
- `static`  
- `shortdmbl`  
- `longdmbl`  
- `underdmbl`  
- `rotationdmbl`

### 3.2 Windowing (100 Hz IMU)
(Used for **Decision Tree / Random Forest / SVM / MLP-BP**)

- **Window length:** 100 samples = **1 second**
- **Stride:** 50 samples = **0.5 second overlap**

### 3.3 Feature Extraction (45-D)
For each window, 5 statistical features were computed for 9 channels.

- **Channels (9):** `ax, ay, az, gx, gy, gz, roll, pitch, yaw`
- **Stats (5):** `mean, std, min, max, msq (mean-square energy proxy)`

✅ Total features: **9 × 5 = 45 features per window**

### 3.4 Dataset Summary
- **Total windows:** 296  
- **Feature dimension:** 45  
- **Class counts:** ~59–60 windows per class (nearly balanced)

### 3.5 Train/Validation/Test Split
- **60% / 20% / 20%** stratified split
  - Train: 177
  - Validation: 59
  - Test: 60

---

## 4. Classification Experiments & Results

---

## 4.1 Decision Tree (`m5imu_decisiontree_classifier2.py`)

### **Tuning**
- Swept `max_depth` from **1 to 25**
- Selected by **minimum validation log loss**
- **Best depth = 3**

### **Test Metrics (Macro Avg)**
- **Accuracy:** 0.80  
- **Precision:** 0.70  
- **Recall:** 0.80  
- **F1-score:** 0.7333  
- **Log Loss:** 0.2773  

### **Confusion Matrix Insight**
- All `static` samples were misclassified as `longdmbl`.
- A shallow tree (depth=3) lacked enough rules to separate `static` vs `longdmbl`.

### **ROC-AUC (OvR)**
- `longdmbl`: 0.88  
- `static`: 0.88  
- other classes: 1.00  
→ `static` and `longdmbl` were the most confusing pair.

### **Figures**
- `roc_auc_dt_test.png`
- `logloss_dt_vs_depth.png`
- `decision_tree_dt.png`

---

## 4.2 Random Forest (`m5imu_randomforest_classifier2.py`)

### **Hyperparameter Sweep**
- `n_estimators ∈ {50, 100, 200}`
- `max_depth ∈ {None, 3, 5, 8, 12}`
- Selected by **minimum validation log loss**

✅ **Best params**
- `n_estimators = 50`, `max_depth = 5`
- best validation log loss = **0.01286**

### **Test Metrics (Macro Avg)**
- **Accuracy:** 1.00  
- **Precision:** 1.00  
- **Recall:** 1.00  
- **F1-score:** 1.00  
- **Log Loss:** 0.01539  

### **Feature Importance**
- Top features were dominated by **roll/pitch/yaw statistics** (msq/min/mean),
  indicating orientation features strongly contributed to action separation.

### **Figures**
- `roc_auc_rf_test.png`
- `logloss_rf_sweep.png`
- `feature_importance_rf.png`
- `one_tree_rf.png`

---

## 4.3 SVM (RBF) (`m5imu_svm_classifier2.py`)

### **Pipeline**
- `StandardScaler + SVC(kernel="rbf", probability=True)`

### **Hyperparameter Sweep**
- `C ∈ {0.1, 1, 10, 100}`
- `gamma ∈ {"scale", 0.01, 0.1, 1}`
- Selected by **minimum validation log loss**

✅ **Best params**
- `C = 10`, `gamma = 0.01`
- best validation log loss = **0.0682**

### **Test Metrics (Macro Avg)**
- **Accuracy:** 1.00  
- **Precision:** 1.00  
- **Recall:** 1.00  
- **F1-score:** 1.00  
- **Log Loss:** 0.0760  

### **Visualization (PCA 2D Decision Regions)**
- Visualized decision regions in **2D PCA space** to illustrate separability.
- Note: PCA is **only for visualization**; classification is done in **45-D**.

### **Figures**
- `roc_auc_svm_test.png`
- `logloss_svm_heatmap.png`
- `decision_regions_svm_pca_svm.png`

---

## 4.4 MLP Neural Network (`m5imu_MLP_classifier2.py`)

### **Input Features**
- Used 9 sensor/orientation channels (excluding timestamp):
  - `ax, ay, az, gx, gy, gz, roll, pitch, yaw` (**9-D**)
- Applied `StandardScaler`

### **Architecture & Training**
- **Input(9) → Hidden(64) → Hidden(32) → Output(5)**
- ReLU + Adam
- **Epochs:** 50 (`partial_fit` loop to record log loss)

### **Test Metrics (Weighted Avg)**
- **Accuracy:** 1.00  
- **Precision:** 1.00  
- **Recall:** 1.00  
- **F1-score:** 1.00  

### **Figures**
- `log_loss_curve_mlp.png`
- `roc_auc_curve_mlp.png`
- `architecture_visualization_mlp.png`

---

## 4.5 MLP-BP (`m5imu_mlpBP_classifier2.py`)

### **Input Features**
- Used **45-D window statistical features** (same as DT/RF/SVM)
- Applied `StandardScaler`

### **Architecture & Training**
- Hidden layers: **(64, 32)**, ReLU, Adam
- Epoch loop + early stopping (`patience=12`)
- Best epoch = **120**, best validation log loss = **0.0065**

### **Test Metrics (Macro Avg)**
- **Accuracy:** 1.00  
- **Precision:** 1.00  
- **Recall:** 1.00  
- **F1-score:** 1.00  

### **Figures**
- `roc_auc_mlpBP_test.png`
- `logloss_mlpBP_epochs.png`
- `mlpBP_architecture_mlpBP.png`
- `first_layer_weights_mlpBP.png`

---

## 5. Overall Comparison

| Model | Accuracy | Notes |
|---|---:|---|
| Decision Tree | 0.80 | Strong confusion: `static → longdmbl`; limited capacity at shallow depth |
| Random Forest | 1.00 | Ensemble stabilizes boundaries and fixes DT confusion |
| SVM (RBF) | 1.00 | Nonlinear boundary separates classes well in 45-D feature space |
| MLP NN | 1.00 | Perfect separation using only 9 sensor/orientation inputs |
| MLP-BP | 1.00 | Stable training + strong performance with 45-D window features |

---

## 6. Discussion

### 6.1 Why Decision Tree performed worse
The tuned tree was shallow (`max_depth=3`), so it lacked enough rule complexity to separate classes with similar statistics.  
In this dataset, it failed to distinguish **`static` vs `longdmbl`**, reducing overall accuracy.

### 6.2 Why Random Forest improved performance
Random Forest averages decisions across many trees, reducing variance and stabilizing decision boundaries.  
This ensemble effect eliminated the `static` vs `longdmbl` confusion observed in the single tree.

### 6.3 Strength of SVM (RBF)
The RBF kernel learns nonlinear boundaries and is effective for separating clustered classes in the extracted feature space.  
The validation heatmap showed that a moderate gamma (`0.01`) produced the best generalization.

### 6.4 Why MLP / MLP-BP achieved very high performance
Neural networks learn nonlinear mappings and effectively combine multi-channel IMU + orientation features.  
Orientation (roll/pitch/yaw) statistics likely played a major role in making the classes highly separable.

> **Note:** Perfect test accuracy may be influenced by the dataset being relatively small and collected under similar conditions.  
> More diverse recordings (different people, speeds, sensor positions) or cross-validation would strengthen generalization claims.

