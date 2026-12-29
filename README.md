# 🌭 Hot-Dog or Not Hot-Dog? 
A fun and beginner‑friendly machine learning project that uses a **Hugging Face image classification model** to detect whether an image _is_ or _is not_ a hotdog. 

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![API](https://img.shields.io/badge/API-HuggingFace-yellow?logo=huggingface)
![Status](https://img.shields.io/badge/Status-Deprecated-red)

---

## ✨ Overview

This project demonstrates how to build a simple image classifier using a pretrained Hugging Face model.
Inspired by the classic meme (“Not Hotdog”), the app takes an image and predicts whether it contains a hotdog.

The goal is to keep the project:
- 🧠 Beginner‑friendly
- 🐍 Pure Python
- 🤖 Powered by Hugging Face
- 🎉 Fun and easy to extend

---

## 🚀 Features

- 🖼️ Upload or load any image
- 🔍 Classify using a Hugging Face model
- 🌭 Detect whether the image contains a hotdog
- ⚡ Fast inference with pretrained weights
- 🧩 Simple code structure for learning and experimentation

---

## 📁 Project Structure

```
not-hotdog-app/
│
├── web.py              # Flask server codes
├── templates           # Folder for Flask to detect HTML file
|   └── index.html      # HTML file
├── images/             # Sample images
└── README.md           # Project documentation
└── .gitignore          # Ignore secrets file
```
---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/gunforawhile/not-hotdog-app.git

cd nothotdog
```
---
### 2. Create a virtual environment (optional)

Windows:
```bash
python -m venv venv
venv/Scripts/activate
```

macOS/Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```
---

### 4. Add your Hugging Face API Key

Create a file named

```
.env
```

Add your API URL and key:

```env
HUGGING_FACE_API_URL=https://api-inference.huggingface.co/models/julien-c/hotdog-not-hotdog
HUGGING_FACE_API_KEY=
```

---

### 5. Run the project

```bash
python web.py
```
---

## 🧠 How it Works

The project uses a pretrained image classification model from Hugging Face.
The workflow is simple:
1. Load the model

2. Load an image

3. Run inference

4. Check if the predicted label contains “hotdog”

5. Display the result

---

## 🤖 Project Tutorial

This project is from Codedex by **andrew vanbeek** at https://www.codedex.io/projects/detect-hotdog-with-hugging-face

---

## 👨‍💻 Author

Ainaa Arissa

Computer Science Student | Software Engineering | AI | Cloud Computing

GitHub: https://github.com/gunforawhile

---

> *"Small project, big curiosity—keep experimenting."* 🌭
