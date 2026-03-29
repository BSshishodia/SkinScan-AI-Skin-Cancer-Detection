# 🧠 SkinScan AI – Skin Cancer Detection using YOLOv8

🚀 AI-powered early skin cancer detection system using computer vision and deep learning.

---

## 📌 Overview

SkinScan AI is a deep learning-based skin cancer detection system built using **YOLOv8** and **Roboflow**.  
The model is trained on the **HAM10000** and **ISIC** datasets with over **10,000 annotated images**.

It performs **binary classification**:
- ✅ Cancer Detected  
- ❌ No Cancer  

The system enables **fast, automated, and accessible preliminary screening** using image-based analysis.

---

## 🎯 Key Features

- 🔍 Detects presence of skin cancer from images  
- 🧠 Trained using YOLOv8 object detection model  
- 📊 10,000+ annotated images  
- ⚡ High performance:
  - Accuracy: **90%**
  - Precision: **92.5%**
  - Recall: **85%**
- 🔗 Integrated with Roboflow for dataset management & deployment  
- 🌐 Ready for real-world API-based inference  

---

## 🧱 Project Pipeline (Vertical Flow)

```mermaid
graph TD

A[Raw Dataset (HAM10000 + ISIC)]
--> B[Data Annotation (Roboflow)]

B --> C[Preprocessing]
C --> C1[Resize Images]
C --> C2[Normalization]

C --> D[Data Augmentation]
D --> D1[Flip]
D --> D2[Rotate]
D --> D3[Brightness Adjustment]

D --> E[Dataset Split]
E --> E1[Train - 70%]
E --> E2[Validation - 20%]
E --> E3[Test - 10%]

E --> F[Model Training (YOLOv8)]

F --> G[Model Evaluation]
G --> G1[Accuracy]
G --> G2[Precision]
G --> G3[Recall]

G --> H[Deployment (Roboflow API)]

H --> I[Prediction Output]
I --> I1[Cancer]
I --> I2[No Cancer]
```

---

## 🧠 System Workflow

```mermaid
graph TD

A[Input Image]
--> B[Preprocessing]
--> C[YOLOv8 Model]
--> D[Feature Extraction]
--> E[Classification]

E --> F{Prediction}

F -->|Positive| G[Cancer Detected 🚨]
F -->|Negative| H[No Cancer ✅]
```

---

## 🔗 Roboflow Integration

Explore dataset, annotations, and trained model:

👉 https://universe.roboflow.com/bhavs-workspace-9khfc/skin-cancer-detection-project

---

## 🚀 Model Inference (API)

### Python Example

```python
from roboflow import Roboflow

rf = Roboflow(api_key="YOUR_API_KEY")
project = rf.workspace().project("your-project-name")
model = project.version(1).model

prediction = model.predict("test.jpg").json()
print(prediction)
```


---

## 📊 Model Performance

| Metric     | Value  |
|------------|--------|
| Accuracy   | 90%    |
| Precision  | 92.5%  |
| Recall     | 85%    |

---

## 🛠️ Tech Stack

- 🐍 Python  
- 🤖 YOLOv8 (Ultralytics)  
- 🌐 Roboflow  
- 📊 OpenCV  
- 🔬 NumPy / Pandas  

---

## 📁 Dataset Details

- HAM10000 Dataset  
- ISIC Dataset  
- 10,000 annotated images  
- Binary classification (Cancer / Non-Cancer)  

---

## ⚠️ Disclaimer

This project is intended for **educational and research purposes only**.  
It is **not a substitute for professional medical diagnosis**.

---

## 💡 Future Improvements

- 🌐 Deploy web app (Flask / React)  
- 📱 Mobile application integration  
- 🔊 Voice-based detection assistance  
- 🧠 Multi-class skin disease classification  

---

## 👨‍💻 Author

**BHAV SHISHODIA**  
M.Tech CSE (AI & ML)

---

## ⭐ Show Your Support

If you like this project, give it a ⭐ on GitHub!
