# Day 7 Embedded ML (IMU)

## Environment & Tools
Devices
- Raspberry Pi Zero W2: IMU logging/analysis
- M5Core2: Mic recording, SD storage (used in the overall session)

Tools
- PuTTY (SSH): Connect to RPi, run commands, collect logs
- FileZilla (SFTP): Transfer logs/results (CSV/PNG) between RPi and PC

---
## task1

### 1) IMU — Explore IMU interface on RPi Zero W2
(1) Check I2C connection (verify BMI160 is detected on I2C bus)
sudo i2cdetect -y 1

---

### 2) Record IMU data on RPi Zero W2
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

### 3) Perform data analysis (same flow as Day 5 codes)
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

### 4) Output / display handling
- Disable 'show', OR use 'xl | forwarding' to reduce excessive terminal output

---

### 5) Close the virtual environment
deactivate

---
## task2

### 1) Microphone — Test microphones (M5Core2 + RPi Zero W2)
- Verified mic capture works on both devices (M5Core2 mic + RPi Zero W2 audio input).
- Goal: Record audio and analyze using Spectrogram and MFCC coefficients.

### 2) RPi Zero W2 Audio Setup (Enable audio + install dependencies)

(1) Install editor and edit config for audio overlay
sudo apt install vim
sudo vim /boot/firmware/config.txt

(2) /boot/firmware/config.txt (expected config)
Uncomment some or all of these to enable the optional hardware interfaces
dtparam=i2c_arm=on
dtparam=i2s=on
dtparam=spi=on
Enable audio (loads snd_bcm2835)
dtparam=audio=off
dtoverlay=googlevoicehat-soundcard

### 3) Create Python virtual environment for audio
python3 -m venv ~/audio_proj
source ~/audio_proj/bin/activate

### 4) Install Python dependencies
pip install --upgrade pip setuptools wheel
pip install numpy
pip install sshkeyboard==2.3.1
pip install scipy
pip install --no-cache-dir --force-reinstall pyaudio==0.2.14
pip install matplotlib --prefer-binary

### 5) Install system dependencies + refresh linker cache
sudo apt install git
sudo apt install htop -y
sudo ldconfig

### 6) Check PyAudio install
python -c "import pyaudio; print(pyaudio.__version__)"

### 7) Record audio on RPi Zero W2
- record.py is used for capturing microphone input and saving as a WAV file.
chmod +x record.py
python record.py

### 8) Analyze the recorded audio (envelope/silence/transients)
- analyze_audio.py prints:
(a) duration (seconds)
(b) approximate silence ratio (envelope thresholding via Hilbert transform)
(c) number of sharp transient events (clap/snap/knock-like)
python analyze_audio.py rec_key_1768431585_lp.wav

### 9) Visualize audio results (Waveform / FFT / Spectrogram / MFCC)
- visualize_audio.py generates plots to include in the report:
(a) waveform over time
(b) FFT spectrum
(c) spectrogram (time-frequency)
(d) MFCC coefficients (feature visualization, if implemented in the script)
python visualize_audio.py rec_key_1768431585_lp.wav

### 10) Close the virtual environment
deactivate

### 11) (M5Core2) Audio recording to SD card + plotting
- Recorded audio on M5Core2 microphone and saved WAV files to SD card.
- Used PuTTY + FileZilla workflow to move WAV/plot results to PC:
(a) Record on M5Core2 -> SD card stores *.wav
(b) Transfer files via FileZilla (SFTP) for analysis/plotting
(c) Generate plots (waveform/FFT/spectrogram/MFCC) and include them in the report

<img width="698" height="454" alt="image" src="https://github.com/user-attachments/assets/bfae105e-2685-44f5-abef-8340a7687684" />
