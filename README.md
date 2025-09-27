
---

## 🧠 Models Implemented
### 1. **ResNet50 (Pretrained on ImageNet)**
- Parameters: ~23M  
- Training: Adam optimizer, LR=1e-4, Batch Size=32, Epochs=10  
- Heads:
  - Expression classification (8 classes, softmax)
  - Valence regression (tanh)
  - Arousal regression (tanh)

### 2. **EfficientNet-B0 (Pretrained on ImageNet)**
- Parameters: ~5.3M  
- Same training settings as ResNet50  
- Lighter, efficient model for comparison

---

## 📊 Results

### **Final Test Results – ResNet50**
- Accuracy: **0.3983**
- F1 Score: **0.3972**
- Cohen’s Kappa: **0.3129**
- Valence RMSE: **0.4177** | Corr: **0.5726**
- Arousal RMSE: **0.3804** | Corr: **0.3934**

### **Final Test Results – EfficientNet-B0**
- Accuracy: **0.4350**
- F1 Score: **0.4336**
- Cohen’s Kappa: **0.3546**
- Valence RMSE: **0.3960** | Corr: **0.5546**
- Arousal RMSE: **0.3706** | Corr: **0.3678**

📌 **Observation:** EfficientNet-B0 performed slightly better overall on classification, while ResNet50 had stronger correlation for valence.

---



---
## ⚙️ Techniques Used
- **Transfer Learning**: Pretrained weights (ImageNet)  
- **Data Augmentation**:
  - Random horizontal flip
  - Random rotation
  - Color jitter  
- **Evaluation Metrics**:
  - Accuracy, F1 Score, Cohen’s Kappa
  - RMSE, Pearson Correlation
  - Discussion on SAGR & CCC for affective computing in the wild

---

## 📄 Report
The full report (with detailed analysis, metrics discussion, and results) is available in file 22I-2019_ShahidUllaj_A1-CS452.pdf

---

## 👨‍💻 Author
**Shahid Ullah**  
Roll No: 22I-2019  
Section: DS-A  
FAST NUCES, Islamabad
