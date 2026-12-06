# Sarcasm Detection Using Machine Learning

This project explores sarcasm detection using the MUStARD++ dataset. We compare text-only, audio-only, and multimodal machine learning approaches, along with audio augmentation and unsupervised clustering techniques.

## Models
- **Text-only:** BERT embeddings with Logistic Regression
- **Audio-only:** LSTM recurrent neural network
- **Audio augmentation:** Custom noise/volume augmentation and SpecAugment
- **Multimodal:** Combined BERT embeddings and audio features
- **Unsupervised:** Autoencoder with K-Means clustering

## Evaluation
Models were evaluated using 10-fold cross-validation, with accuracy, precision, recall, and F1-score as primary classification metrics.

## Repository Contents
- `Data780_Sarcasm_Detection.ipynb` - Notebook containing all training and evaluation code
- `{PUT PAPER NAME HERE.PDF}` - Final report
- `{PUT POWER POINT SLIDES HERE.PPT}` - Final presentation 

## Dataset
This project uses the MUStARD++ multimodal sarcasm detection dataset. Dataset files are not included in this repository.
