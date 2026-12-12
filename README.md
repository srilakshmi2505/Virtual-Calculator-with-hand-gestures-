# 🧮 Virtual Hand Gesture Calculator

A touchless, real-time **Virtual Calculator** controlled using hand gestures captured via a webcam. Built with **OpenCV**, **cvzone**, and **MediaPipe**, this project tracks hand landmarks to let users hover over and "click" on-screen calculator buttons using a simple finger pinch gesture.

### 🎓 Presented at University Expo

<img width="1600" height="900" alt="WhatsApp Image 2026-12-12 at 12 59 22 PM" src="https://github.com/user-attachments/assets/f902acc8-f6af-42e6-8bc3-af0c36fbbfdb" />

### 💻 Working Demo

<img width="1080" height="741" alt="WhatsApp Image 2026-12-12 at 1 04 47 PM" src="https://github.com/user-attachments/assets/7ec1b993-f0c3-44f5-8e12-ce9031750efe" />

---
## ✨ Features

* **Touchless Control:** Operate the calculator entirely with hand movements—no keyboard or mouse required.
* **Pinch-to-Click Detection:** Measures the distance between the index fingertip and thumb tip to trigger button presses accurately.
* **Full Arithmetic Support:** Perform standard calculations including addition (`+`), subtraction (`-`), multiplication (`*`), and division (`/`).
* **Expression Controls:**
  * `C` : Clear the entire screen
  * `del` : Delete the last entered character
  * `(` and `)` : Support for grouped expressions
  * `=` : Evaluate the mathematical expression
* **Audio Feedback (Optional):** Announces button inputs and calculated results using `pyttsx3` text-to-speech.
* **Real-Time Webcam Overlay:** Displays the live mirrored video feed alongside a responsive virtual keypad.

---

## 🛠️ Technologies Used

| Library / Tool | Purpose |
| :--- | :--- |
| **Python** | Core programming language |
| **OpenCV (`opencv-python`)** | Webcam capture, UI rendering, and image processing |
| **cvzone** | Simplified hand tracking and distance calculation utilities |
| **MediaPipe** | Real-time 21-point hand landmark detection |
| **pyttsx3** | Offline text-to-speech voice output (optional) |

---


## 📦 Install Dependencies

Run the following commands:

```bash
pip install opencv-python
pip install cvzone
pip install mediapipe
pip install pyttsx3
```

## 🚀 Usage

1. Run the main Python script (update the filename if yours is different):
   ```bash
   python calculator.py
   ```
2. Point your **index finger** at any on-screen button and pinch your **index finger and thumb** together to click.
3. Press `q` on your keyboard to exit.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repository and submit a pull request.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
