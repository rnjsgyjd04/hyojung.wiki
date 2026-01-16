# Day 7 Embedded ML (IMU)

### 1) Environment & Tools
Devices
- Raspberry Pi Zero W2: IMU logging/analysis
- M5Core2: Mic recording, SD storage (used in the overall session)

Tools
- PuTTY (SSH): Connect to RPi, run commands, collect logs
- FileZilla (SFTP): Transfer logs/results (CSV/PNG) between RPi and PC

---

### 2) IMU — Explore IMU interface on RPi Zero W2
(1) Check I2C connection (verify BMI160 is detected on I2C bus)
sudo i2cdetect -y 1

---

### 3) Record IMU data on RPi Zero W2
(1) Create a storage directory for IMU logs
mkdir -p imu_logs
cd ..

(2) Create and activate a Python virtual environment for IMU logging/analysis
python3 -m venv ~/imu_env
source ~/imu_env/bin/activate

(3) Update pip and install required libraries
pip install --upgrade pip
pip install smbus2 BMI160-i2c
pip install numpy ahrs
pip install pandas
pip install matplotlib --prefer-binary

(4) Place codes in the imu_logs directory and run the fusion logger
cd imu_logs/
python bmi160_screen_fusion.py

Recording controls (keyboard-triggered)
- Press Enter to START recording
- Press Enter again to STOP recording
- Type 'q' + Enter to QUIT data collection

Output file
- CSV is saved as: ~/imu_logs/bmi160_fusion_YYYYMMDD_HHMMSS.csv

---

### 4) Perform data analysis (same flow as Day 5 codes)
python analyzebmi160.py ~/imu_logs/bmi160_20260113_150737.csv

<img width="603" height="516" alt="image" src="https://github.com/user-attachments/assets/243ff74e-aace-4000-86f0-0060a33e4e2c" />



Analysis outputs included
- Acc magnitude + gravity reference line (9.81 m/s^2)
- Gyro magnitude (deg/s)
- Euler angles (roll/pitch/yaw)
- Quaternion components (qw/qx/qy/qz)
- Motion state timeline (stationary/slow/fast/unknown)
- Motion distribution pie chart
- Saved plot image: *_analysis.png

---

### 5) Output / display handling
- Disable 'show', OR use 'xl | forwarding' to reduce excessive terminal output

---

### 6) Close the virtual environment
deactivate
