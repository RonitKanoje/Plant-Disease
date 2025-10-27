# 🌿 Plant Disease Classification using VGG16 (Transfer Learning)

This project focuses on classifying plant leaf diseases using a **pre-trained VGG16 model** with transfer learning.  
The dataset used is the **PlantVillage dataset** from Kaggle, containing healthy and diseased leaf images of multiple plant species.

---

## 📁 Dataset

**Dataset:** [PlantVillage Dataset on Kaggle](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset)  
**License:** CC-BY-NC-SA 4.0  

After downloading, the dataset contains three folders:
- `color/`
- `grayscale/`
- `segmented/`

This project uses the **color** version with **38 classes**, including:
- Tomato___healthy  
- Apple___Cedar_apple_rust  
- Potato___Late_blight  
- Grape___Black_rot  
- and many more...

---

## ⚙️ Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/<your-username>/plant-disease-classification.git
cd plant-disease-classification
