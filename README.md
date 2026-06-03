# Heart CT Scan Segmentation

A deep learning based medical image segmentation system for automatic heart extraction from CT scan images. This project compares multiple state-of-the-art architectures including Custom UNet, SMP-UNet (EfficientNet-B7), and SegFormer.

## 🚀 Live Demo

**Hugging Face Deployment:**  
https://huggingface.co/spaces/neerajkaushik439/Heart_Segmentation

---

## 📌 Overview

The goal of this project is to accurately segment the heart region from CT scan images using deep learning techniques. Multiple architectures were trained and evaluated to compare their performance on the segmentation task.

### Models Implemented

- Custom UNet
- SMP-UNet (EfficientNet-B7 Backbone)
- SegFormer (Transformer-based Architecture)

---

## 📊 Results

| Model | Accuracy | IoU Score |
|---------|---------|---------|
| Custom UNet | 99.09% | 0.7421 |
| SegFormer | 99.35% | - |
| SMP-UNet (EfficientNet-B7) | **99.62%** | **0.8858** |

### Best Performing Model

**SMP-UNet (EfficientNet-B7)**

- Accuracy: 99.62%
- IoU Score: 0.8858
- Outperformed project benchmark by approximately 8%

---

## ✨ Features

- Heart segmentation from CT scan images
- Real-time inference using FastAPI
- Multiple model architectures for comparison
- Interactive web interface
- Public deployment on Hugging Face Spaces

---

## 🛠️ Tech Stack

- Python
- PyTorch
- Segmentation Models PyTorch (SMP)
- Hugging Face Transformers
- FastAPI
- OpenCV
- Albumentations
- Jinja2
- Docker
- Hugging Face Spaces

---

## 📁 Project Structure

```text
├── app.py
├── model.py
├── Dockerfile
├── requirements.txt
├── templates/
├── sample_test_images/
└── model_weights/
```

## ⚙️ Running Locally

### Clone Repository

```bash
git clone https://github.com/Neerajkaushik439/Heart-CT-Scan-Segmentation.git
cd Heart-CT-Scan-Segmentation
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
uvicorn app:app --host 0.0.0.0 --port 7860
```

Open:

```text
http://localhost:7860
```

---

## 🚢 Deployment

The application is containerized using Docker and deployed on Hugging Face Spaces for public access.

### Live Application

👉 https://huggingface.co/spaces/neerajkaushik439/Heart_Segmentation


---

## ⭐ Project Highlights

- Developed and trained multiple deep learning segmentation models.
- Achieved **99.62% accuracy** and **0.8858 IoU** using SMP-UNet.
- Built a FastAPI-based inference service.
- Deployed the solution publicly using Hugging Face Spaces.
- Supports real-time heart segmentation from CT scan images.