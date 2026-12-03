# Dog Behaviour and Health Abnormality Classification

## Project Overview
This project aims to classify canine behaviour and respiratory health abnormalities using audio signal processing and machine learning techniques.

The system identifies eight categories:
- Normal Barking
- Normal Breathing
- Normal Howling
- Normal Playing
- Normal Whining
- Kennel Cough
- Reverse Sneeze
- Tracheal Collapse

## Methodology
1. Audio preprocessing using Butterworth bandpass filtering.
2. Noise reduction using Dual-Tree Complex Wavelet Transform.
3. Feature extraction using Wavelet Scattering Transform.
4. Signed logarithmic compression and standardisation.
5. Dimensionality reduction using Principal Component Analysis (PCA).
6. Hierarchical classification using two XGBoost models.

## Results
- Independent test samples: 456
- Number of classes: 8
- Test accuracy: 90.57%

## Technologies Used
Python, NumPy, Scikit-learn, XGBoost, PCA, Audio Signal Processing and Google Colab.

## Project Objective
To support the identification of canine behavioural patterns and potential respiratory abnormalities through automated audio classification.


## EXPERIMENTAL CONFIGURATIONS

The Wavelet Scattering Transform (WST) was evaluated using different scale configurations while keeping the quality factor fixed at Q = 8.

| Experiment | J | Q |
|---|---:|---:|
| J6_Q8 | 6 | 8 |
| J7_Q8 | 7 | 8 |
| J8_Q8 | 8 | 8 |
| J9_Q8 | 9 | 8 |
| J10_Q8 | 10 | 8 |
| J11_Q8 | 11 | 8 |
| J12_Q8 | 12 | 8 |
| J13_Q8 | 13 | 8 |
| J14_Q8 | 14 | 8 |
| J15_Q8 | 15 | 8 |

## HIERARCHICAL CLASSIFICATION

A two-stage XGBoost classification approach is implemented.

### Stage 1: Normal vs Abnormal Classification

The eight original classes are grouped into two categories:

- **Normal:** Normal Barking, Normal Breathing, Normal Howling, Normal Playing and Normal Whining.
- **Abnormal:** Kennel Cough, Reverse Sneeze and Tracheal Collapse.

A binary XGBoost classifier identifies whether an input belongs to the normal or abnormal category.

### Stage 2: Abnormality Classification

Samples belonging to the abnormal category are further classified into:

- Kennel Cough
- Reverse Sneeze
- Tracheal Collapse

A three-class XGBoost classifier performs this classification.

## FEATURE PROCESSING AND CLASSIFICATION

The experimental pipeline consists of:

1. Wavelet Scattering Transform feature extraction.
2. Signed logarithmic compression.
3. Feature standardization using StandardScaler.
4. Principal Component Analysis (PCA) retaining 99% variance.
5. XGBoost classification.
6. Five-fold Stratified Cross-Validation.
7. Independent test evaluation.

Separate preprocessing and classification models are used for Stage 1 and Stage 2.

## EXPERIMENTAL RESULTS

### J6_Q8 – Hierarchical Classification

The following results were obtained using the independent test dataset.

| Evaluation | Accuracy |
|---|---:|
| Stage 1 – Normal vs Abnormal | 95.18% |
| Complete Hierarchical System | **90.57%** |

### Cross-Validation Performance – J6_Q8

| Stage | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Stage 1 – Binary Classification | 99.83% | 99.73% | 99.80% | 99.77% |
| Stage 2 – Abnormality Classification | 97.12% | 97.17% | 97.12% | 97.12% |

### Complete Hierarchical Test Performance – J6_Q8

| Metric | Result |
|---|---:|
| Accuracy | 90.57% |
| Weighted Precision | 91.32% |
| Weighted Recall | 90.57% |
| Weighted F1-Score | 90.87% |

The complete hierarchical system evaluates four final outcomes: NORMAL, Kennel Cough, Reverse Sneeze and Tracheal Collapse.

## MODEL EVALUATION

Each classification stage is evaluated separately using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The complete hierarchical system is also evaluated using the independent test dataset.

## EXPERIMENTAL RESULT ORGANIZATION

Results are maintained separately for each WST configuration, including:

- Stage 1 cross-validation results.
- Stage 2 cross-validation results.
- Stage-wise confusion matrices.
- Complete hierarchical classification results.
- Trained XGBoost models.
- StandardScaler and PCA objects.
- Experiment configuration and evaluation metrics.

Large datasets, extracted WST features and trained model files are maintained separately in Google Drive.
