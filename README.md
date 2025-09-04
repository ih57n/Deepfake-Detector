# 🕵️ Deepfake Detector

A deep learning–based CLI project for detecting and analyzing deepfake videos.
This repository contains training and testing of a deep-learning model. If you want to use it right away, there is also a pretrained model hosted on Hugging Face to be downloaded and used right away.

Note: This application uses Conda as its interpeter. Be sure to have Conda installed before running the application. 


---

## 📦 Features
- Detects deepfake videos with high accuracy.
- Supports two detection mechanisms, Plain Frames or MRI using GAN(Generative Adverserial Networks)
- Accuracy metric shown to display model accuracy.  
- Modular codebase for easy extension.  
- Supports pretrained weights (downloadable from Hugging Face).  

---

## 🚀 Installation

1. Clone the repository:
```bash
  git clone https://github.com/ih57n/Deepfake-Detector.git
  cd Deepfake-Detector
```

2. Create conda enviornment:
  ```bash
  conda env create -f environment.yml
conda activate deepfake-detector
```

3. Either train the model from scratch or download it right away from:

https://huggingface.co/Vada69/Deepfake-model/tree/main

4. Store the trained/downloaded file in the directory:
 ```bash
  \assets\weights
 ```
5. Now test a sample video using the application in Command-Line-Interface:
 ```bash
  python detect_deepfake_app.py --input_videofile <path to video file> --method <detection method> 
```
  Arguments:
  - --input_videofile => path to your sample video file
  - --method => Detection method can be plain_frames or MRI

---

## 🤝 Support
If you like this project, please ⭐ the repository to show your support!
