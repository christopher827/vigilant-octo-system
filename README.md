# linkedin - https://www.linkedin.com/in/chrisoche
# Portfolio -https://christopheroche.vercel.app

A computer vision–powered application that detects signs of fatigue or drowsiness in real time.
The app uses a webcam to monitor eye movement and facial landmarks. If it detects prolonged eye closure or sleepy behavior, it triggers an alert (such as a sound alarm) to wake the user.

This project can be applied in driver safety systems, workplace monitoring, or personal health tracking.

✨ Features

Real-time face and eye tracking

Drowsiness detection using Eye Aspect Ratio (EAR)

Alerts (sound/visual) when sleepiness is detected

Lightweight and easy to run with just a webcam

🛠️ Tech Stack

Python

OpenCV – image & video processing

dlib / mediapipe – facial landmark detection

Numpy – calculations

🚀 How It Works

The webcam streams video input.

Facial landmarks are detected (eyes, face shape).

The Eye Aspect Ratio (EAR) is calculated.

If EAR stays below a threshold for a set time → drowsiness is flagged.

An alert (alarm or message) is triggered.

⚡ Getting Started
Prerequisites

Python 3.8+

A working webcam

Installation
git clone https://github.com/christopher827/vigilant-octo-system.git
cd vigilant-octo-system
pip install -r reqs.txt

Run the App
python app.py

📸 Demo

<!-- (You can add a screenshot or GIF here to show the app in action) -->

🤝 Contributing

Contributions, issues, and feature requests are welcome!
Feel free to fork this repo and submit a pull request.

📜 License

This project is licensed under the MIT License.