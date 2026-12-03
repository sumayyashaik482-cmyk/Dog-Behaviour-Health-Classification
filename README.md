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

## Note
This project was developed as part of an academic major project.
