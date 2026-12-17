# AirGrid Optical Encoder

Send files from any screen to your phone completely offline — no internet, no Wi-Fi, no Bluetooth, no USB cables, and no cloud accounts.

This repository contains the standalone offline HTML encoder for **AirGrid**. Open it in any modern web browser on a PC or mobile device, pick a file, and scan the screen using the **AirGrid** Android app.

---

## Use Cases

- **Air-Gapped & Offline Computers:** Move files off systems that have no internet or local network access.
- **Zero-Cable Transfers:** Share files when USB ports are unavailable, locked down, or you simply do not have a cable handy.
- **No Pairing or Logins:** Transfer documents, notes, or media from a PC to your phone without signing into email, cloud drives, or messaging apps.
- **Privacy-First Sharing:** Keep transfers strictly between the sender's screen and the receiver's camera, with zero servers involved.
- **Mobile-to-Mobile Offline Sharing:** Open the encoder in a phone browser in full-screen landscape mode to transfer directly to another device.

---

## Most Secure Way to Set Up (Zero-Download Method)

If you want to bring the encoder onto an offline or restricted Windows PC without downloading files or plugging in external drives, the most secure method is to copy the code visually using **Windows Snipping Tool**:

1. View the encoding.html (encode_mini.html has the same logic but with less CSS) code on a trusted screen (or open screenshots of the code).
2. Press **`Win + Shift + S`** to take a screenshot using **Windows Snipping Tool**.
3. Open the captured screenshot in Snipping Tool and click **Text Actions** (OCR mode).
4. Click **Copy all text**.
5. Open **Notepad**, paste the copied text, and save the file as **`airgrid_encoder.html`** (make sure *Save as type* is set to **All Files**).
6. Double-click **`airgrid_encoder.html`** to launch it directly in your browser — no installation or internet connection required.

> **Alternative:** If your device allows direct downloads, you can also download the `.html` file from this repository and open it locally in your browser.

---

## How to Start Encoding

1. **Open the Encoder**  
   Double-click your local `airgrid_encoder.html` file to open it in Chrome, Edge, Firefox, or Safari.

2. **Choose a File**  
   Click the file picker (or drag and drop a file) to load the file you want to transfer. Wait a moment for preparation to finish.

3. **Select Speed (Optional)**  
   Leave the frame rate at the default **15 FPS** for most screens. If you are using an older display or a mobile screen, switch to **12 FPS**.

4. **Start the Stream**  
   Click **Encode Now**. The browser will switch to full screen and begin displaying the transfer stream.

5. **Scan with AirGrid**  
   Open the **AirGrid** app on your Android phone, point the camera at the screen, and hold steady until the transfer reaches **100%**.

---

## Controls While Streaming

| Key / Button | Action |
| :--- | :--- |
| **`+`** / **`-`** | Increase or decrease transfer speed |
| **`Space`** | Pause or resume the stream |
| **`Q`** or **`Esc`** | Stop streaming and return to file selection |

---

## Tips for Best Results

- Set your screen brightness to **80–100%**.
- Turn off **Night Light**, **Blue Light Filter**, or **True Tone** during transfers.
- Tilt the screen slightly if needed to avoid ceiling light glare or reflections.

---

## Usage & Responsibility Notice

All files encoded, transferred, or received using AirGrid are the sole responsibility of the sender and receiver. Only transfer files that you own or have full permission to share, and always comply with applicable laws and workplace policies.
