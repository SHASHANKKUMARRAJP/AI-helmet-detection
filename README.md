# AI Helmet Detection Hub

A simple, basic, and extremely lightweight real-time AI helmet detection application that runs **directly in your web browser** using your webcam.

---

> [!WARNING]
> **Important Browser Security Rule:** Modern web browsers block webcam access when pages are opened directly as local files (`file://` URLs). To use the camera, you **must serve the directory over localhost** (a secure context).

---

## How to Run the Application (Webcam Access Enabled)

Because browsers restrict camera access on standard file paths, you must launch a lightweight local server. Choose **one** of the methods below:

### Method A: Using Node.js (Recommended if you have npm)
1. Open your terminal inside this folder (`AI-helmet detection`).
2. Run the following command:
   ```bash
   npx serve
   ```
3. Open your browser and navigate to the address shown in the terminal (usually `http://localhost:3000`).

### Method B: Using Python
1. Open your command prompt or terminal in this folder.
2. Run the following command:
   ```bash
   python -m http.server 8000
   ```
3. Open your browser and navigate to: `http://localhost:8000`.

### Method C: Using VS Code "Live Server"
If you use VS Code, right-click on `index.html` and select **"Open with Live Server"**.

---

## Features
- **Zero Local Install Dependencies:** Loads the lightweight **COCO-SSD (MobileNet V2)** neural network via CDN and executes object detection locally in your browser.
- **Color-Based Head Region Heuristics:** Automatically crops the top portion of detected persons (their head area) and analyzes the pixel color/saturation profiles to distinguish hair/skin from protective helmets.
- **Futuristic HUD UI:** Sleek glassmorphism controls, real-time log terminal, lens switcher, telemetry metrics, visual alerts, and synth audio warnings.
- **Frame Capture:** Easily export snapshots of detections directly to your local computer.
