# Day 8 Task1 - Audio Recording on M5 & Analysis in PyCharm

## 1. Objective
- Record a **song audio** on the **M5** device and analyze it in **PyCharm** using Python.
- Visualize the audio in three perspectives:
  - **Time domain:** Waveform
  - **Frequency domain:** Spectrogram, FFT
  - **Feature domain:** MFCC (13 coefficients)
- Apply a **band-pass filter** to emphasize a target frequency range and observe how the spectrum changes.

---

## 2. Environment
- **Device:** M5 (audio recording)
- **PC:** Windows + PyCharm
- **Libraries:** `librosa`, `numpy`, `matplotlib`, `scipy`

---

## 3. Input Files
The recorded `.wav` files were placed in the PyCharm project directory (working directory).

Example files used:
- `rec_167919.wav` (Spectrogram visualization)
- `rec_23926.wav` (MFCC visualization)
- `original.wav` (Filtering + FFT analysis)

---

## 4. Scripts and Results

## A. `spectrogram_display.py` — Waveform + Spectrogram

### What the code does
1. Loads the audio file using:
   - `librosa.load(file_path, sr=None)`  
   (`sr=None` keeps the **original sample rate** from the file.)
2. Prints basic audio characteristics:
   - Sample rate, duration, number of samples, shape (mono/stereo)
3. Plots:
   - **Waveform (Time Domain)** using `librosa.display.waveshow`
   - **Spectrogram (Frequency Domain)** using STFT + dB conversion:
     - `D = librosa.stft(y)`
     - `S_db = librosa.amplitude_to_db(np.abs(D), ref=np.max)`

### Interpretation 
<img width="824" height="469" alt="image" src="https://github.com/user-attachments/assets/7de4754c-54fb-473d-827a-345dabb7fc46" />

- **Waveform:** shows loud/quiet sections over time.
- **Spectrogram:** brighter colors indicate stronger energy at specific frequencies over time.
  - Singing/voice typically appears strongly in mid-frequency ranges.

---

## B. `mfcc_display.py` — Waveform + MFCC (13 Coefficients)

### What the code does
1. Loads the audio file with the native sample rate.
2. Displays audio characteristics (SR, duration, samples).
3. Plots:
   - **Waveform (Time Domain)**
   - **MFCC Spectrogram (Feature Domain)**:
     - `mfccs = librosa.feature.mfcc(y=y, sr=sr, n_mfcc=13)`

### Interpretation 
<img width="733" height="484" alt="image" src="https://github.com/user-attachments/assets/36f1e48d-611a-4b78-9d06-ccc50da0d873" />

- **MFCC (Mel-Frequency Cepstral Coefficients)** are widely used features in speech/audio tasks.
- Lower coefficients (e.g., 0–2) represent broad spectral/energy shape.
- Higher coefficients capture finer spectral details.
- MFCC patterns change over time depending on vocals, pitch changes, or instrument/background variations.

---

## C. `myfilter.py` — Band-pass Filter + FFT + Spectrogram

### What the code does
1. Loads audio via `librosa.load()`.
2. Applies a **band-pass Butterworth filter**:
   - `apply_bandpass_filter(audio, sr, 800, 3000)`
   - Keeps energy mainly in **800–3000 Hz**
3. Visualizes filtered results:
   - **FFT**: frequency magnitude distribution
   - **Spectrogram**: time-frequency energy after filtering

### Interpretation 
<img width="777" height="489" alt="image" src="https://github.com/user-attachments/assets/ea2a9f48-1605-45b2-b2c6-621eb84564ba" />

<img width="756" height="484" alt="image" src="https://github.com/user-attachments/assets/37b001a4-c0e0-4930-a567-c4300c02395c" />

- **Filtered Spectrogram:**
  - Energy outside the passband (below ~800 Hz and above ~3000 Hz) is reduced.
  - The target band becomes clearer and less noisy.
- **FFT Plot:**
  - Magnitude is more concentrated within the chosen band (800–3000 Hz).
  - Helps confirm which frequency ranges dominate the recorded audio after filtering.

---

## 5. How to Run (PyCharm)
1. Put `.py` scripts and `.wav` files in the same project folder.
2. Update filenames in the scripts:
   - `file_name = 'rec_167919.wav'`
   - `file_name = 'rec_23926.wav'`
   - `file_path = 'original.wav'`
3. Run each script:
   - `spectrogram_display.py` → waveform + spectrogram
   - `mfcc_display.py` → waveform + MFCC
   - `myfilter.py` → band-pass filtering + FFT + spectrogram

---

## 6. Conclusion
- The **spectrogram** visualized how audio energy is distributed over time and frequency.
- The **MFCC** plot extracted and visualized compact audio features (13 coefficients) commonly used for recognition tasks.
- The **band-pass filter (800–3000 Hz)** reduced unwanted frequency components, and the effect was verified using **FFT** and **spectrogram** outputs.

---

# TASK 2 — AHT20 + M5Core2 → Raspberry Pi Zero W2 (Temperature & Humidity via MQTT)

## 1. Objective
- Measure **temperature (Temp)** and **humidity (Hum)** using **AHT20 + M5Core2**.
- Publish the sensor readings using **MQTT (Pub)** to a **Raspberry Pi Zero W2** running a Mosquitto broker.
- Subscribe on the Raspberry Pi to verify that the JSON messages are received correctly.

> This task validates the full pipeline: **Sensor → Network Publish → MQTT Broker → Subscriber (RPi)**.

---

## 2. System Overview (Pipeline)
1. **Raspberry Pi Zero W2** runs **Mosquitto (MQTT Broker)**  
2. **M5Core2 (Publisher)** reads AHT20 data and publishes to an MQTT topic  
3. **Raspberry Pi (Subscriber)** subscribes to the topic and prints the received JSON payload

---

## 3. Part A — MQTT Broker Setup on Raspberry Pi

### Step 1) Update Raspberry Pi
```bash
sudo apt update
sudo apt upgrade -y
```

### Step 2) Install Mosquitto
```
sudo apt install mosquitto mosquitto-clients -y
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
systemctl status mosquitto
```

### Step 3) Enable Remote MQTT Access (for M5Core2 connection)

Edit the Mosquitto config:
```
sudo nano /etc/mosquitto/mosquitto.conf
```

Append the following lines at the end:

listener 1883
allow_anonymous true


Restart Mosquitto and verify the port:
```
sudo systemctl restart mosquitto
ss -tulpn | grep 1883
```


## 4. Part B — Broker Test (Local Pub/Sub)
Terminal 1 (Subscriber)
```
mosquitto_sub -h localhost -t lab/temphum
```

Terminal 2 (Publisher)
```
mosquitto_pub -h localhost -t lab/temphum -m '{"temp":25.5,"hum":60.2}'
```

Expected result:

The JSON message should appear in the Subscriber terminal.

## 5. Real Sensor Publish Success (M5Core2 → RPi)

After running the M5Core2 publisher sketch, the Raspberry Pi subscriber terminal continuously printed incoming JSON messages.

Example received payloads:

{"loc":"team8","temp":26.11,"hum":49.01}
{"loc":"master11","temp":24.21,"hum":24.67}
{"loc":"TEAM5","temp":27.29,"hum":63.92}


Field meanings:

temp: temperature in °C

hum: humidity in %

loc: device/team identifier (used to distinguish publishers)

Continuous output in the subscriber terminal confirms successful data flow:
M5Core2 Publisher → Mosquitto Broker → Raspberry Pi Subscriber

<img width="380" height="348" alt="image" src="https://github.com/user-attachments/assets/e62b2ba6-e802-4141-b742-a0a4905f355a" />
