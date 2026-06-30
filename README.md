# Real-Time Motion Gesture Recognition using Edge AI 🚀

A browser-based motion gesture recognition system that runs an Edge Impulse machine learning model directly in the browser using WebAssembly (WASM). The application captures live accelerometer data from a mobile device, performs real-time inference locally, and classifies motion gestures without requiring a backend server.
The model was trained using **Edge Impulse** and deployed as a standalone WebAssembly application hosted on **Firebase Hosting**.

---

## 🌐 Live Demo

🔗 **[Launch Live Application](https://angith-gesture-app.web.app)**

> 📱 **Note:** Open the application link directly on a mobile device and grant motion sensor permissions when prompted to stream the live telemetry.

---

## 📸 Application Screenshots

### Desktop Telemetry Environment
<img src="images/desktop-view.png" width="100%" alt="Desktop Dashboard View">

### Real-Time Mobile Gesture Classification
| IDLE State | CIRCLE Detected | WAVE Detected |
| :---: | :---: | :---: |
| <img src="images/state-idle.png" width="250" alt="Idle State"> | <img src="images/state-circle.png" width="250" alt="Circle Gesture"> | <img src="images/state-wave.png" width="250" alt="Wave Gesture"> |
## ✨ Features

- **True Edge AI Inference:** Runs entirely inside the local browser thread with zero backend server dependencies.
- **Low-Latency Architecture:** Uses pre-compiled WebAssembly to process tri-axial streams at high execution speeds.
- **Real-Time Data Streams:** Renders live metric tracking windows and a hardware-accelerated canvas visualizer.
- **Cloud-Ready Infrastructure:** Scaled and hosted securely using Firebase Hosting.
- **Responsive HUD:** Minimalist glassmorphic layout rules optimized specifically for mobile screens.

---

## 🛠️ Technologies Used

- **Front-End Layer:** HTML5, CSS3 (Glassmorphic Rules), Vanilla JavaScript (ES6+)
- **Machine Learning Core:** Edge Impulse Studio (DSP Feature Extraction, Neural Network Classifiers)
- **Compilation Toolchain:** WebAssembly (WASM Assembly Engine)
- **Deployment Platform:** Google Firebase Hosting Tools
- **Hardware Interface:** W3C Device Motion Browser Web API

---

## ⚙️ How It Works & Data Pipeline

1. **Telemetry Stream:** The browser securely connects to the device’s movement API to capture raw linear acceleration data across the **X, Y, and Z** axes.
2. **Data Windowing:** The raw streaming matrix is grouped into **2-second sliding windows** sampled at a stable **62.5 Hz** frequency.
3. **WASM Inference Processing:** The runtime loop passes the flattened data array directly into the pre-compiled Edge Impulse memory layer.
4. **Dynamic Output:** The UI instantly parses the prediction scores, dynamically shifting theme colors and text overlays depending on the active classification.

---

## 📊 Model Information & Metrics

The neural network model was trained iteratively within the Edge Impulse Studio suite using real-world gesture tracking blocks.

### Dataset Parameters
- **Sampling Frequency:** 62.5 Hz
- **Sliding Window Size:** 2000 ms (125 discrete samples per window)
- **Feature Layer Footprint:** 375 extraction features (125 samples × 3 axes)
- **Target Gesture Classes:** `Circle`, `Wave`, `Idle`

### Model Performance
- **Validation Accuracy:** `100%` 🎯 *(Achieved clear cluster separation)*
- **Validation Loss:** `0.00`

---

## 📂 Project Structure

```text
motion-gesture-classifier/
│
├── public/
│   ├── index.html
│   ├── edge-impulse-standalone.js
│   └── edge-impulse-standalone.wasm
│
├── images/
│   ├── desktop-view.png
│   ├── state-idle.png
│   ├── state-circle.png
│   └── state-wave.png
│
├── firebase.json          # Firebase Hosting configuration
├── .firebaserc            # Firebase project configuration
├── .gitignore             # Git ignore rules
└── README.md              # Project documentation
```
