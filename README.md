# Driver Drowsiness Detection System (Capstone Project)

This project is a **real-time driver monitoring system** that detects drowsiness using **CNN and TensorFlow Lite**, combined with **IoT integration** for enhanced safety features.

---

## 🚀 Key Features

- **Face & Eye Detection**: Implemented using **MediaPipe Face Mesh**.
- **Model**: CNN trained and converted to **TensorFlow Lite (.tflite)**.
- **Prediction**: Detects **open/closed eyes** to check for drowsiness.
- **IoT Integration**:
  - Arduino sends alerts for **alcohol detection**.
  - Arduino sends alerts for **overspeeding** via serial communication.
- **Alerts**:
  - Voice alerts using **pyttsx3**.
  - Email alerts when **drowsiness/alcohol/overspeeding** detected.

---

## 🛠️ Tools & Technologies

- **Python, OpenCV, MediaPipe, TensorFlow/TFLite, Pyttsx3, PySerial**
- **Arduino Uno + Sensors** (for alcohol & speed detection)

---

## 📊 Results

- CNN Model Accuracy: **~96%** on test data.
- Successfully detects **eye closure** and triggers alerts.
- Works in **real-time on laptop webcam**.

### Sample Screenshots

Below are some example outputs from the system:
![Result 1](results/screenshot_4.png)
![Result 2](results/screenshot_5.png)
![Result 3](results/screenshot_6.png)
![Result 4](results/screenshot_16.png)
![Result 5](results/screenshot_14.png)
![Result 6](results/screenshot_14.png)

---

## 🔧 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/driver-drowsiness-detection.git
   cd driver-drowsiness-detection
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the script:
   ```bash
   python drowsiness_detection.py
   ```

👉 Press **`q`** to close the webcam feed.

---

## 📌 Future Scope

- Optimize for **mobile/embedded deployment**.
- Improve accuracy with **larger datasets**.
- Extend for **aviation, trains, and industrial machines**.
