# DAY 9 Activity

### 1. Hardware & Connection
- Connect the **USB microphone (or USB sound card)** to the Raspberry Pi Zero 2 W using a **USB OTG adapter**.
- Power on the Pi and make sure it is connected to the network (Wi-Fi).

---
### 2. Connect to the Pi (PuTTY)
1. Open **PuTTY**
2. Set:
   - **Host Name:** `raspberrypi.local` (or the Pi’s IP address)
   - **Port:** `22`
   - **Connection type:** `SSH`
3. Log in with your Raspberry Pi username/password.

---
### 3. Verify the USB Mic is Detected
we confirm the Pi detects the USB mic and we find the correct ALSA card/device numbers.

---
### 4. Create/Edit ALSA Config File
Paste ALSA Config (Replace hw:1,0 if Needed)
Paste the following into `~/.asoundrc`:

```conf
pcm.!default {
  type asym
  capture.pcm "mic"
  playback.pcm "speaker"
}

pcm.mic {
  type plug
  slave {
    pcm "hw:1,0"
  }
}

pcm.speaker {
  type plug
  slave {
    pcm "hw:1,0"
  }
}
```
---
### 5. Set Input Gain / Unmute (alsamixer)
- Many USB mics start muted or with low capture gain.
- We use `alsamixer` to select the USB device and adjust capture volume.
1) Select USB Audio Device (F6)
- Press `F6`
- Select your **USB Audio Device**
2) Switch to Capture View (F4)
- Press `F4` to open the **Capture** view
3) Increase Capture Gain + Unmute
- Use `↑` (Up Arrow) to raise capture volume to about **80–90%**
- If you see **MM**, press `M` to unmute (it should change to **00**)
4) Exit alsamixer
- Press `Esc`

<img width="825" height="522" alt="image" src="https://github.com/user-attachments/assets/9505ba8b-312d-4472-a0dc-2d7564a9c273" />


---
### 6. Test Recording from Terminal (ALSA)
- We do a short terminal recording to confirm ALSA capture works.
- If the file exists and there were no errors, recording is working.

---
### 7. Python Recording Setup (sounddevice) — rpi_usb_mic.py
1) Install System Dependencies + Python Packages
Run:
```bash
sudo apt-get update
sudo apt-get install -y libportaudio2 portaudio19-dev libsndfile1 python3-pip python3-numpy
pip3 install --upgrade pip
pip3 install sounddevice scipy numpy
```

2) Create the Python Script File
Run:
```bash
nano rpi_usb_mic.py
```
Choose the device ID that matches your USB mic.
A WAV file will be saved as rpi_mic_recording.wav.

---

### 8. Dataset Recording (3 Classes)
- We collected samples for 3 sound classes:
  - **Keyboard Tap**
  - **Knock**
  - **Clap**

1) Recommended File Naming Convention
Use consistent numbering:
- `keytap_001.wav`, `keytap_002.wav`, ...
- `knock_001.wav`, `knock_002.wav`, ...
- `clap_001.wav`, `clap_002.wav`, ...
2) Move Each Recording into the Correct Folder
Example:
```bash
mv rpi_mic_recording.wav dataset/Clap/clap_001.wav