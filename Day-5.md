# Day 5 Activities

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





# IMU Project (Task1 + Task2)

## Task1: Build the IMU Data Pipeline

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

## Task2: Smooth IMU Data Collection & Roll Regression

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

## Results

### Linear Regression
![](https://github.com/user-attachments/assets/e755507b-6809-499d-bc57-34ad5964be8a)

### MLP Regression
![](https://github.com/user-attachments/assets/84e92f8c-451d-4217-a115-d4f83da54a5c)

### Non-linear Regression
![](https://github.com/user-attachments/assets/a3ed7909-b628-471d-8348-ca95421c56d5)

### SVM Regression
![](https://github.com/user-attachments/assets/237cde16-4fa4-4d61-8b04-268e5441321d)

### Decision Tree Regression
![](https://github.com/user-attachments/assets/2b81ea49-abe6-4444-8d2f-fdcbd184350a)

### Random Forest Regression
![](https://github.com/user-attachments/assets/9a5fd2b7-0fd0-43b4-bc02-6765f205a764)

### Compfilter
![](https://github.com/user-attachments/assets/a4af6471-2088-450f-a0b6-815590dbf6f7)

## Task1: Build the IMU Data Pipeline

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

## Task2: Smooth IMU Data Collection & Roll Regression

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

## Results

### Linear Regression
![](https://github.com/user-attachments/assets/e755507b-6809-499d-bc57-34ad5964be8a)

### MLP Regression
![](https://github.com/user-attachments/assets/84e92f8c-451d-4217-a115-d4f83da54a5c)

### Non-linear Regression
![](https://github.com/user-attachments/assets/a3ed7909-b628-471d-8348-ca95421c56d5)

### SVM Regression
![](https://github.com/user-attachments/assets/237cde16-4fa4-4d61-8b04-268e5441321d)

### Decision Tree Regression
![](https://github.com/user-attachments/assets/2b81ea49-abe6-4444-8d2f-fdcbd184350a)

### Random Forest Regression
![](https://github.com/user-attachments/assets/9a5fd2b7-0fd0-43b4-bc02-6765f205a764)

### Compfilter
![](https://github.com/user-attachments/assets/a4af6471-2088-450f-a0b6-815590dbf6f7)
