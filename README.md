# Comparative Study: End-to-End Deep Learning vs. DL-Based Feature Learning

## Project Overview

This project presents a comparative analysis between two deep learning approaches for image classification using the CIFAR-10 dataset and Brain MRI tumor detection dataset.

The study evaluates:

1. **DL-Based Feature Learning + SVM**
2. **End-to-End Deep Learning CNN**

The goal is to determine which approach provides better accuracy, efficiency, and generalization performance.

---

## Datasets Used

### 1. CIFAR-10 Dataset

* 60,000 images
* 10 object classes
* Image size: 32 × 32
* Classes include:

  * airplane
  * automobile
  * bird
  * cat
  * deer
  * dog
  * frog
  * horse
  * ship
  * truck

### 2. Brain MRI Tumor Dataset

* Brain MRI images for tumor detection
* Used for additional CNN evaluation

---

## Approaches Implemented

### Approach 1: Feature Learning + SVM

* Pre-trained MobileNetV2 used as feature extractor
* Extracted features passed to SVM classifier
* Transfer learning applied

### Approach 2: End-to-End Deep Learning

* MobileNetV2 CNN trained directly on images
* Softmax output layer used for classification
* Full CNN pipeline implemented

---

## Additional CNN Architecture

### EfficientNetB0

An additional CNN model was implemented for comparison.

---

## Technologies Used

* Python
* TensorFlow
* Keras
* Scikit-learn
* NumPy
* Matplotlib
* Google Colab

---

## Model Performance

| Model               | Accuracy |
| ------------------- | -------- |
| MobileNetV2 + SVM   | 74%      |
| MobileNetV2 CNN     | 72%      |
| EfficientNetB0      | 87%      |
| Brain MRI Detection | 86%      |

---

## Key Findings

* EfficientNetB0 achieved the highest overall performance.
* Transfer learning significantly improved feature extraction.
* DL-based feature learning with SVM provided competitive results with lower computational cost.
* End-to-end CNN models required more training but offered strong generalization.

---

## Conclusion

This project demonstrates the effectiveness of transfer learning and modern CNN architectures in image classification and medical image analysis tasks. EfficientNetB0 achieved the best accuracy and overall performance among all tested models.
