# AI Virtual Mouse Using Hand Gestures

## 📌 Project Overview
AI Virtual Mouse is a computer vision-based application that enables users to control the mouse cursor using hand gestures captured through a webcam. The system uses MediaPipe to detect hand landmarks in real time and Autopy to perform mouse operations without requiring a physical mouse.

## 🚀 Features
- 🖱️ Cursor movement using the index finger
- 👆 Left click using thumb and index finger pinch
- 👉 Right click using index and middle finger pinch
- 🖐️ Double click using an open palm gesture
- 📷 Real-time hand tracking using a webcam

## 🛠️ Technologies Used
- Python
- OpenCV
- MediaPipe
- NumPy
- Autopy

## 📂 Project Structure

```
AI-Virtual-Mouse/
│── app.py
│── requirements.txt
└── README.md
```

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/your-username/AI-Virtual-Mouse.git
```

### Navigate to the project folder

```bash
cd AI-Virtual-Mouse
```

### Install the required packages

```bash
pip install -r requirements.txt
```

### Run the project

```bash
python app.py
```

## 💡 How It Works

1. The webcam captures live video.
2. MediaPipe detects hand landmarks.
3. The index finger controls cursor movement.
4. Different hand gestures perform different mouse actions.
5. Autopy sends mouse commands to the operating system.

## 📌 Future Improvements

- Scroll using hand gestures
- Drag and drop functionality
- Volume and brightness control
- Screenshot capture gesture
- Improved gesture recognition accuracy

## 👩‍💻 Author

**Bhumika**

BCA Student

AI & Machine Learning Enthusiast