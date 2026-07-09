# 🦺 Intelligent Safety Compliance Assessment

An AI-powered computer vision system that automatically monitors workplace safety compliance using YOLO object detection. The application detects whether workers are wearing the required Personal Protective Equipment (PPE) such as helmets and safety vests and highlights safety violations in real time.

---

## 📌 Features

- Real-time PPE detection using YOLO
- Detects safety helmets and safety vests
- Identifies workers without required PPE
- Displays compliance status on live video
- Supports webcam, images, and video files
- Dockerized for easy deployment

## 🛠️ Tech Stack

- Python 3.11
- OpenCV
- Ultralytics YOLO
- Flask
- NumPy
- Docker

## 📂 Project Structure

```text
intelligent-safety-compliance-assessment/
├── app.py
├── requirements.txt
├── Dockerfile
├── README.md
├── models/
├── uploads/
├── static/
├── templates/
└── utils/
```

## 📦 Installation

```bash
git clone https://github.com/<YOUR_GITHUB_USERNAME>/intelligent-safety-compliance-assessment.git
cd intelligent-safety-compliance-assessment
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

## ▶️ Run

```bash
python app.py
```

Open: http://127.0.0.1:5000

## 🐳 Docker

```bash
docker build -t <DOCKERHUB_USERNAME>/intelligent-safety-compliance-assessment:v1 .
docker login
docker push <DOCKERHUB_USERNAME>/intelligent-safety-compliance-assessment:v1
docker run -p 5000:5000 <DOCKERHUB_USERNAME>/intelligent-safety-compliance-assessment:v1
```

## 👨‍💻 Author

**Navnit Srivastava**

## 📄 License

Developed for educational and academic purposes.
