# 😊 Facial Expression Predictor

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)](https://tensorflow.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)](https://opencv.org)

A lightweight, real-time Facial Expression Predictor built with **TensorFlow/Keras** and **OpenCV**. Currently, the model is trained to accurately distinguish between a *Smiling* and *Not Smiling* face using a live webcam feed. 

## 📸 Demo
*(Consider adding a GIF or screenshot of the webcam app running here!)*

## 🌟 Features
- **Real-Time Inference:** Uses OpenCV to capture live webcam feed and perform predictions on the fly.
- **Custom CNN Architecture:** A lightweight Convolutional Neural Network built from scratch, ensuring fast inference on standard CPUs.
- **End-to-End Pipeline:** Includes everything from data preprocessing scripts, to model training, and the final inference application.

## 🛠️ Tech Stack
- **Python** for the core logic
- **TensorFlow & Keras** for building and training the CNN
- **OpenCV** for facial detection and webcam integration
- **NumPy** for matrix math and array manipulation

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/Facial-Expression-Predictor.git
cd Facial-Expression-Predictor
```

### 2. Set Up a Virtual Environment (Recommended)
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Prepare the Data & Train the Model
*Note: Due to file size limits, the training data and trained model `.h5` file are not included in the repository. You will need to provide your own `train/` and `test/` image folders.*
```bash
python data_prep.py
python train_model.py
```

### 5. Run the Real-Time Detector
```bash
python Smile_detection.py
```
Press **`q`** to exit the webcam window.

## 🔮 Future Enhancements
- [ ] Upgrade face detection from Haar Cascades to MediaPipe.
- [ ] Expand the dataset to recognize more emotions (Angry, Sad, Surprised, Neutral).
- [ ] Add a graphical user interface (GUI) using Tkinter or PyQt.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page.
