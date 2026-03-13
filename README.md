# 🐱 Cat Breed Classification using Deep Learning

Deep learning project for **image classification of cat breeds** using several Convolutional Neural Network (CNN) architectures through **transfer learning**.

The objective of this project is to **compare the performance of multiple pretrained models** in classifying cat breeds from images.

Models evaluated in this project:

- VGG16
- DenseNet121
- MobileNet
- NASNetMobile

This project demonstrates a **complete deep learning workflow**, including data loading, preprocessing, model training, evaluation, and visualization.

---

# 📌 Project Highlights

- Transfer Learning using pretrained CNN models
- Comparison of multiple deep learning architectures
- Image preprocessing pipeline
- Model performance visualization
- Optimized training using TensorFlow features

---

## 🧠 Model Architectures & Performance

This project evaluates several pretrained CNN architectures using transfer learning.  
We used **Validation Accuracy** and **Validation Loss** as evaluation metrics.  
The results shown below represent the **best validation performance achieved during training**.

| Model | Description | Best Validation Accuracy | Validation Loss |
|------|-------------|--------------------------|----------------|
| VGG16 | Classic CNN architecture with strong feature extraction | 67.19% | 0.8962 |
| DenseNet121 | Dense connectivity improves gradient flow and feature reuse | 83.59% | 0.4245 |
| MobileNet | Lightweight model optimized for efficiency | **90.62%** | 0.3328 |
| NASNetMobile | Architecture designed using Neural Architecture Search | 85.94% | 0.4698 |

### 🏆 Best Performing Model

The best performing model in this experiment is **MobileNet**, achieving:

- **Validation Accuracy:** 90.62%
- **Validation Loss:** 0.3328

This result indicates that MobileNet provides the most effective balance between accuracy and efficiency for the cat breed classification task.

