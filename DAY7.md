# HandsOn Session — Embedded ML (IMU)
# Code location: Organized in the GitHub DAY folder.

# 1) IMU — Explore IMU interface on RPi Zero W2
# (1) Check I2C connection (verify BMI160 is detected on I2C bus)
sudo i2cdetect -y 1

# 2) Record IMU data on RPi Zero W2
# (1) Create a storage directory for IMU logs
mkdir -p imu_logs
cd ..

# (2) Create and activate a Python virtual environment for IMU logging/analysis
python3 -m venv ~/imu_env
source ~/imu_env/bin/activate

# (3) Update pip and install required libraries
pip install --upgrade pip
pip install smbus2 BMI160-i2c
pip install numpy ahrs
pip install pandas
pip install matplotlib --prefer-binary

# (4) Place codes in the imu_logs directory and run the fusion logger
cd imu_logs/
python bmi160_screen_fusion.py

# Recording controls (keyboard-triggered)
# - Press Enter to START recording
# - Press Enter again to STOP recording
# - Type 'q' + Enter to QUIT data collection

# Output file
# - CSV is saved as: ~/imu_logs/bmi160_fusion_YYYYMMDD_HHMMSS.csv

# 3) Perform data analysis (same flow as Day 5 codes)
python analyzebmi160.py ~/imu_logs/bmi160_20260113_150737.csv

<img width="2080" height="1770" alt="image" src="https://github.com/user-attachments/assets/e52fa4d9-71c2-499c-97e8-3796b79498cb" />


# Analysis outputs included
# - Acc magnitude + gravity reference line (9.81 m/s^2)
# - Gyro magnitude (deg/s)
# - Euler angles (roll/pitch/yaw)
# - Quaternion components (qw/qx/qy/qz)
# - Motion state timeline (stationary/slow/fast/unknown)
# - Motion distribution pie chart
# - Saved plot image: *_analysis.png

# 4) Output / display handling
# - Disable 'show', OR use 'xl | forwarding' to reduce excessive terminal output

# 5) Close the virtual environment
deactivate
