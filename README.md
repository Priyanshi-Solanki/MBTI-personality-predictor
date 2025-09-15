
# MBTI Personality Predictor

Welcome to the MBTI Personality Predictor! This project explores how machine learning can classify personality types from text, using both classic and deep learning approaches. Dive into the notebook to see every step, from data exploration to model evaluation.

## 🚀 Project Highlights
- Predicts MBTI personality type from user-generated text
- Compares two models:
  - **SVM (Support Vector Machine)**: 86% accuracy
  - **GRU (Gated Recurrent Unit, deep learning)**: 77% accuracy
- Interactive data analysis and visualization
- All code and results are reproducible in the notebook

## 📊 Dataset: MBTI-500
- Sourced from Kaggle, the MBTI-500 dataset contains 500 samples of text labeled with MBTI types
- Each sample includes a user's posts and their MBTI label (e.g., INFP, ESTJ)
- The notebook visualizes the distribution of types and explores sample posts

## 🧠 Workflow & Methodology
1. **Data Exploration:**
   - Loads and inspects the MBTI-500 dataset
   - Visualizes the number of posts per MBTI type
2. **Text Preprocessing:**
   - Cleans text, removes stop words, applies stemming and lemmatization
   - Converts text to numerical features (TF-IDF for SVM, tokenized sequences for GRU)
3. **Modeling:**
   - **SVM:**
     - Uses scikit-learn's pipeline with TF-IDF and LinearSVC
     - Trains and saves the model for fast reuse
   - **GRU:**
     - Builds a Keras Sequential model with Embedding and GRU layers
     - Trains on padded sequences, saves the trained model
4. **Evaluation:**
   - Prints classification reports and accuracy for both models
   - SVM achieves higher accuracy, likely due to dataset size and feature representation

## 🏆 Results
- **SVM Model:** 86% accuracy (best for this dataset)
- **GRU Model:** 77% accuracy (deep learning approach)

---
Curious about personality prediction? Open the notebook and follow along with the code, visualizations, and model comparisons. Tweak parameters, try new models, and see how machine learning interprets personality from text!
