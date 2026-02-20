# 🎵 Musical Instrument Image Classification using CNN and Transfer Learning

## 📌 Overview

This project builds and compares multiple deep learning models for **musical instrument image classification**.

The dataset contains **8 instrument classes** and is trained using:

- Custom CNN (baseline and improved)
- VGG16 (Transfer Learning)
- ResNet152V2 (Transfer Learning)
- EfficientNetV2L (Transfer Learning)

The best performing model achieves **98.83% validation accuracy** using structured fine tuning.

---

## 📊 Dataset Information

- **Number of classes:** 8  
- **Training images:** 2624  
- **Validation images:** 1112  
- **Image size:** 224 × 224  

### Instrument Classes

- Tambourine  
- Xylophone  
- acordian  
- casaba  
- clavichord  
- drums  
- flute  
- sitar  

---

## 🔍 Data Preprocessing

Images are processed as follows:

- Resize to **224 × 224**
- Normalize using `rescale = 1/255` (Custom CNN, VGG16, ResNet)
- EfficientNetV2L uses built-in preprocessing
- On-the-fly data augmentation:
  - Rotation
  - Width shift
  - Height shift
  - Shear
  - Zoom
  - Horizontal flip
  - Brightness variation
  - Channel shift

Data augmentation improves generalization without increasing storage size.

---

## 🧠 Custom CNN Architecture

The improved CNN includes:

- 4 convolutional blocks
- Batch Normalization
- Dropout regularization
- GlobalAveragePooling2D
- Dense layers with ReLU activation
- Softmax output layer

### 📈 Improved CNN Performance

- **Validation Accuracy:** 78.69%
- **Validation Loss:** 0.9897

Improvement over baseline:

- +16.10 percentage point accuracy gain
- 25.7% relative improvement
- Significant reduction in cross-entropy loss

---

## 🚀 Transfer Learning Strategy

Instead of training from scratch, pretrained ImageNet models are used.

### Two-Phase Training

**Phase 1**
- Freeze pretrained backbone
- Train classification head only

**Phase 2**
- Unfreeze last N layers
- Fine tune using smaller learning rate

This prevents catastrophic forgetting and stabilizes training.

---

## 🔬 Transfer Learning Results

| Model            | Validation Accuracy | Validation Loss |
|------------------|--------------------|-----------------|
| VGG16            | 93.62%             | 0.6605          |
| ResNet152V2      | 97.66%             | 0.5241          |
| EfficientNetV2L  | **98.83%**         | **0.5105**      |

---

## 🏆 Best Model

The final selected model:

**EfficientNetV2L**

- 98.83% validation accuracy
- Lowest validation loss
- Strong generalization performance

Saved at:

##./models/transfer_EfficientNetV2L_best.keras


---

## 📊 Model Comparison Summary

| Model Version      | Accuracy |
|--------------------|----------|
| Initial CNN        | 62.59%   |
| Improved CNN       | 78.69%   |
| EfficientNetV2L    | 98.83%   |

Transfer learning improves performance by **more than 20 percentage points** compared to the improved custom CNN.

---

## 📁 Project Structure

<pre>
dataset/
│     
├── train/
│   ├── acordian/
│   ├── casaba/
│   ├── clavichord/
│   ├── drums/
│   ├── flute/
│   ├── sitar/
│   ├── Tambourine/
│   ├── Xylophone/
│    
├── valid/
│   ├── acordian/
│   ├── casaba/
│   ├── clavichord/
│   └── ...
│     
└── test/
    ├── acordian/
    ├── casaba/
    ├── clavichord/
    └── ...

models/
│
├── instrument_cnn_model0_epochs50.keras
├── best_improved2_model.keras
├── transfer_VGG16_best.keras
├── transfer_ResNet152V2_best.keras
├── transfer_EfficientNetV2L_best.keras

images/
│
├── custom1.png
├── custom2.png
├── VGG16.png
├── ResNet.png
├── EffNet.png

notebooks/
│
└── training_notebook.ipynb

</pre>


---

## 🌐 Deployment

This project includes:

- Flask web application
- Image upload functionality
- Base64 image handling
- Model selection dropdown
- Saved `labels.json` for consistent inference

---

## 🧩 Key Learnings

- Data augmentation improves generalization.
- Label smoothing prevents overconfident predictions.
- Class weighting mitigates minor dataset imbalance.
- Structured fine tuning significantly boosts pretrained backbone performance.
- EfficientNetV2L provides superior feature extraction for this dataset.

---

## 📸 Real-World Prediction Results

All four models were tested on challenging real-world images.

Even when the images are difficult to identify visually, the models demonstrate strong classification capability.

Screenshots of predictions are included in the `images/` folder.

---

## 📌 Conclusion

Transfer learning with structured fine tuning dramatically outperforms training from scratch.

EfficientNetV2L is selected as the final deployment model due to:

- Highest validation accuracy
- Lowest validation loss
- Stable convergence
- Strong real-world inference performance

---

## 👤 Author

Developed as a deep learning project focused on practical CNN optimization and transfer learning evaluation.
