# AI-Powered Waste Classification for Smart Recycling

### Computer Vision Mini Project | 6FTC2085 Advanced Artificial Intelligence

A deep learning project that uses Convolutional Neural Networks (CNNs) and Transfer Learning to classify waste images into nine categories, supporting smarter and more efficient recycling processes.

## Project Overview

This project explores the use of Computer Vision and Deep Learning to automate waste classification.

The system takes an image of a waste item and predicts its category along with a confidence score. Three model configurations were developed and compared, with fine-tuned MobileNetV2 achieving the best performance.

## Objectives

- Build an image classification system for waste categorisation.
- Explore and preprocess a real-world image dataset.
- Develop a custom CNN baseline.
- Apply transfer learning using MobileNetV2.
- Compare frozen and fine-tuned pretrained models.
- Evaluate performance using accuracy, precision, recall, and F1-score.
- Build an image prediction pipeline for new images.

## Dataset

The project uses the Waste Classification dataset from Kaggle:

- **Dataset:** `adithyachalla/waste-classification`
- **Total Images:** 4,752
- **Image Format:** JPEG
- **Original Image Size:** 524 × 524 pixels
- **Number of Classes:** 9

### Waste Categories

1. Cardboard
2. Food Organics
3. Glass
4. Metal
5. Miscellaneous Trash
6. Paper
7. Plastic
8. Textile Trash
9. Vegetation

## Methodology

### 1. Data Preprocessing
- Image integrity and quality checks.
- RGB conversion.
- Image resizing to 224 × 224 pixels.
- Model-specific pixel normalisation.
- Stratified Train/Validation/Test split (70% / 15% / 15%).

### 2. Data Augmentation

Training images were augmented using:

- Random horizontal flipping.
- Rotation.
- Zoom.
- Contrast adjustment.

Augmentation was applied during training only.

### 3. Model Development

Three model configurations were implemented:

| Model | Description |
|---|---|
| Custom CNN | Baseline CNN trained from scratch |
| MobileNetV2 (Frozen) | Transfer learning with a frozen pretrained backbone |
| MobileNetV2 (Fine-tuned) | Fine-tuning the last 30 backbone layers |

### 4. Model Evaluation

Models were compared using validation performance. The best model was then evaluated on a separate internal test split that was not used during training or model selection.

## Results

### Validation Performance

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1 |
|---|---:|---:|---:|---:|
| Custom CNN | 51.2% | - | - | - |
| MobileNetV2 (Frozen) | 72.8% | 73.8% | 71.2% | 71.6% |
| MobileNetV2 (Fine-tuned) | **78.5%** | **78.8%** | **77.4%** | **77.5%** |

### Final Test Performance

The fine-tuned MobileNetV2 achieved the following results on 713 unseen test images:

| Metric | Score |
|---|---:|
| Accuracy | 79.38% |
| Macro Precision | 80.3% |
| Macro Recall | 77.9% |
| Macro F1-score | 78.5% |
| Test Loss | 0.608 |

The model correctly classified 566 out of 713 test images.

## Prediction Pipeline

A prediction function named `predict_image` was developed to:

- Load a new JPG or PNG image.
- Convert it to RGB.
- Resize it to 224 × 224.
- Generate the predicted waste category.
- Return a confidence score.
- Display the top three predictions.

## Technologies Used

- Python
- TensorFlow / Keras
- MobileNetV2
- Convolutional Neural Networks (CNNs)
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Google Colab

## Limitations and Future Improvements

- The dataset contains images collected under relatively consistent conditions.
- Miscellaneous Trash was the most challenging category.
- Class imbalance may affect classification performance.
- Real-world recycling environments may introduce lighting and background variations.

Potential improvements include class weighting, additional training data, stronger pretrained architectures, cross-validation, confidence calibration, and Grad-CAM explainability.

## Author

**Youssef Mohamed Mahmoud**

Computer Science Student – Artificial Intelligence

GitHub: [Joo-Sebaii](https://github.com/Joo-Sebaii)