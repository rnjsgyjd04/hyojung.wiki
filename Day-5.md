# Day 5 Activities

## 1: Build the IMU Data Pipeline

### **Goal**
Build an end-to-end pipeline that works reliably:

**M5Core IMU measurement → Serial Plotter check → SD card logging → Laptop transfer**

### **Tasks**
- Connect **M5Core** to the laptop via **USB**
- Upload `IMU_SD_ST_AGEQ.ino` to **M5Core**
- Check IMU output using **Serial Monitor / Serial Plotter**
- Save IMU logs to the **SD card** as a **CSV** file
- Copy the CSV file from the SD card to the laptop

### **Step-by-step (Ordered List)**
1. Insert the **SD card** into **M5Core**.
2. Upload `IMU_SD_ST_AGEQ.ino` using **Arduino IDE** (or *PlatformIO*).
3. Open **Serial Plotter** and move the device to confirm live sensor changes.
4. Confirm that a **CSV file** is created and updated on the SD card.
5. Remove the SD card and copy the CSV file to the laptop.

---

## Data Analysis

### **Script**
- `m5imu_data_analysis.py`

### **What it does (high-level)**
- Loads the CSV data and cleans/converts **`Timestamp`**.
- Saves raw **3-axis accelerometer/gyroscope** time-series plots.
- Applies **SMA smoothing** (moving average).
- Removes gravity (**DC component**) using a **high-pass filter**.
- Extracts features (e.g., **SMV**, **ZCR**) using a **250 ms window**.
- Saves plots that visualize the extracted features.

---

## Preprocessing

### **1) Smoothing (Simple Moving Average)**
- Reduces sensor noise/spikes to stabilize feature computation.
- Example: **`window = 5 samples`** *(tens of milliseconds range)*

### **2) Gravity Removal (High-pass Filter)**
- Removes the gravity-related **DC component** from acceleration to emphasize motion-driven changes.
- Example: **Butterworth high-pass filter**
  - **`cutoff = 0.5 Hz`**
  - **`order = 4`**

---

## Feature Extraction

### **Window setting**
- Computes summary features over a sliding window (e.g., **250 ms**) to make events easier to observe.

---

### features.png
<img width="629" height="520" alt="image" src="https://github.com/user-attachments/assets/fd3fde83-8475-42ba-bfcf-740855fd8a79" />

### gravity_removal.png
<img width="630" height="210" alt="image" src="https://github.com/user-attachments/assets/6bc64970-5938-44fe-aa95-a77f6f766c69" />

### raw_imu_data.png
<img width="630" height="418" alt="image" src="https://github.com/user-attachments/assets/6a058d1b-4774-455b-b7c8-cde318c0fa54" />

### smoothed_data.png
<img width="624" height="205" alt="image" src="https://github.com/user-attachments/assets/acb52b3d-f0b5-4cec-a6db-e761255f583a" />

---

## 2: Smooth IMU Data Collection & Roll Regression

### **Goal**
Collect **smooth IMU data** during a *slow-moving action*, then train and compare regression models to predict **Roll**.

### **Dataset**
- Saved file: `imu_smooth.csv`
- **Features (Input):** `ax, ay, az, gx, gy, gz`
- **Target (Ground Truth):** `roll` *(computed using Device Fusion)*
- **Time column:** `Timestamp`

### **Notes**
- For **Roll prediction**, I mainly used **`ax, ay, az`** as input features.
- Models such as **SVR (SVM Regression)** and **MLP** are sensitive to feature scales, so I applied **StandardScaler**.

---

## Python Scripts Used
The following scripts were used to generate plots and results:

- `m5imu_data_analysis.py`
- `m5imu_Roll_linear_regression.py`
- `m5imu_Roll_MLP_regression.py`
- `m5imu_Roll_SVM_regression.py`
- `m5imu_Roll_decisiontree_regression.py`
- `m5imu_Roll_randomforest_regression.py`

---

## Fix: Timestamp String (`str`) Type Error (`m5imu_data_analysis.py`)

### **Problem**
When running time-based calculations (e.g., `diff()`), I encountered an error like:

> **TypeError:** unsupported operand type(s) for -: 'str' and 'str'

### **Cause**
The `Timestamp` column was read as a **string (`str`)** instead of numeric values, so subtraction-based operations failed.

### **Solution (Code Added)**
Convert `Timestamp` to numeric values (invalid values become `NaN`) and remove invalid rows:

```python
df['Timestamp'] = pd.to_numeric(df['Timestamp'], errors='coerce')
df = df.dropna(subset=['Timestamp'])
```

### **Result**
After applying the fix, **Timestamp-based operations** worked correctly, including:
- time interval calculation
- sorting
- plotting

---

## Performance Metric: **R²** (Coefficient of Determination)

### **What is R²?**
**R²** measures how well a regression model explains the variance of the target values.

- **R² close to 1.0** → predictions closely match the ground truth  
- **R² close to 0.0** → similar to predicting the mean  
- **R² < 0** → worse than predicting the mean  

---
### Performance Comparison of Different Methods

#### 1) Roll Results (Physics / Filtering Perspective)
| Method | R² (Roll) |
|---|---:|
| Accel-only (Trigonometry) | 0.9998 |
| Gyro-only (Integration) | 0.7501 |
| Complementary Filter (α = 0.96) | 0.9998 |

Interpretation:
- **Gyro-only** performance drops significantly due to drift (R² = 0.7501).
- **Complementary filtering** corrects drift and maintains top performance comparable to accel-only.

#### 2) Roll Results (ML Regression Models)
| Model | R² (Roll) |
|---|---:|
| Analytic (Trigonometry) | 0.9998 |
| Linear Regression | 0.9975 |
| Polynomial Regression (deg 3) | 0.9998 |
| Decision Tree (max_depth = 3) | 0.9888 |
| Random Forest (n = 100, depth = 5) | 0.9995 |
| SVR (RBF, scaled) | 0.9997 |
| FFNN/MLP (scaled, 64-32) | 0.9998 |

Interpretation:
- In slow-motion conditions, the **analytic baseline** already achieves near-ceiling performance (0.9998), and most models approach it.
- **Linear regression** is lower because it approximates the nonlinear `atan2` relationship linearly.
- **Decision tree** is lower due to step-like approximation and limited depth.
- **RF / SVR / FFNN / Polynomial** perform very well, but do not clearly outperform the analytic baseline.


---

## Results

### Linear Regression
![](https://github.com/user-attachments/assets/e755507b-6809-499d-bc57-34ad5964be8a)

### MLP Regression
<img width="793" height="392" alt="image" src="https://github.com/user-attachments/assets/f198b020-9f23-4a9d-bc3e-eacedbb8d4c4" />

![](https://github.com/user-attachments/assets/84e92f8c-451d-4217-a115-d4f83da54a5c)

### Non-linear Regression
![](https://github.com/user-attachments/assets/a3ed7909-b628-471d-8348-ca95421c56d5)

### SVM Regression
![](https://github.com/user-attachments/assets/237cde16-4fa4-4d61-8b04-268e5441321d)

### Decision Tree Regression
<img width="802" height="330" alt="image" src="https://github.com/user-attachments/assets/04748fd5-8a23-451f-9281-7155a2f4d312" />

![](https://github.com/user-attachments/assets/2b81ea49-abe6-4444-8d2f-fdcbd184350a)

### Random Forest Regression
<img width="799" height="326" alt="image" src="https://github.com/user-attachments/assets/d3c4b37d-0b49-4ac4-8b80-03e9e4e996e7" />

![](https://github.com/user-attachments/assets/9a5fd2b7-0fd0-43b4-bc02-6765f205a764)

### Compfilter
![](https://github.com/user-attachments/assets/a4af6471-2088-450f-a0b6-815590dbf6f7)

---
### Which Algorithm Is the Best?

#### Conclusion under this experiment setting (slow-moving)
- **Overall best baseline (most efficient): Analytic formula (Trigonometry)**
  - Roll: **R² = 0.9998** (best)
  - No training required, minimal computation, physically interpretable

- **Best sensor-fusion approach: Complementary filter**
  - Solves gyro drift while maintaining 최고 성능 on roll (**R² = 0.9998**)

- **Best learned model (ML perspective)**
  - Roll: **Polynomial (deg 3)** / **FFNN** tie with analytic (**R² = 0.9998**)
  - However, the improvement is small and comes with additional training/tuning cost

