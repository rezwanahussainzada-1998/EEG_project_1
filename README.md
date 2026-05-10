# EEG Focus Classification: From Raw Signals to Neural Networks
This repository explores the classification of human attention levels using EEG (Electroencephalogram) data. The project documents the journey from processing raw, noisy brainwave data to building and evaluating deep learning models.

📋 Project Overview
The goal is to classify brain states into two categories: Rest (0) and Intense Focus (1) based on attention scores derived from Mindwave sensors.

🛠️ Technical Workflow
1. Data Cleaning & Preprocessing
Noise Removal: Filtered out invalid readings where the sensor lost contact (attention score = 0).

Class Refinement: Narrowed the dataset to extreme states (Attention < 40 for Rest, Attention > 70 for Focus) to create clear boundaries for the model.

Balancing: Addressed a significant class imbalance using Under-sampling to ensure the model doesn't favor the majority class.

2. Feature Engineering (The Hybrid Approach)
Instead of relying solely on raw data, I extracted two types of features to help the model:

Statistical Features: Mean, Standard Deviation, Skewness, and Kurtosis to capture the signal's shape.

Frequency Domain (FFT): Applied Fast Fourier Transform to analyze the power of brain rhythms, which is crucial for EEG analysis.

3. Model Architecture Evolution
I experimented with three different approaches to find the best fit for brainwave data:

CNN (1D Convolutional Neural Network): Designed to automatically detect temporal patterns in the raw 512-point signal.

Random Forest: A classical machine learning approach used to establish a baseline using extracted features.

MLP (Multi-Layer Perceptron): A PyTorch-based neural network trained on normalized statistical and FFT features.

📊 Key Results
Balanced Accuracy: Achieved a stable 64% accuracy across all models.

Insight: The consistency across different architectures (CNN vs. MLP) suggests that the "bottleneck" lies in feature complexity rather than model power. This highlights the importance of Domain-Specific Feature Extraction in neuro-technology.

🚀 Future Improvements
Implement specific brainwave band extraction (Alpha, Beta, Gamma ratios).

Test non-linear features like Entropy and Fractal Dimensions.

Experiment with LSTM/RNN architectures to capture long-term temporal dependencies.
