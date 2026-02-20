
# 🛡️ Game-Theoretic SVM with Genetic Feature Selection for Malware Detection

This project implements a robust malware detection framework inspired by:

Zolotukhin & Hämäläinen (2013)
"Support Vector Machine Integrated with Game-Theoretic Approach and Genetic Algorithm for Malware Detection"

The methodology combines:

• Genetic Algorithm (GA) for feature selection  
• Support Vector Machines (SVM) for classification  
• Zero-Sum Game theory for classifier fusion  
• Evaluation via ROC-AUC and Accuracy  

---

# 📂 Dataset

## Microsoft Malware Prediction Dataset (Kaggle)

Source:
https://www.kaggle.com/c/microsoft-malware-prediction

Dataset Characteristics:

• ~8.9 million training rows  
• 80+ system telemetry features  
• Binary label: HasDetections  
    - 1 → Malware detected  
    - 0 → Clean system  

For experimentation, we:

• Created a balanced subset of 1,000 samples  
• 500 malware  
• 500 benign  
• Stratified train/validation/test split  

---

# 🧠 Methodology

The pipeline follows four stages:

1️⃣ Data Preprocessing  
• Missing value imputation  
• One-hot encoding of categorical variables  
• Sparse feature representation  
• Chi-square prefiltering for dimensionality reduction  

2️⃣ Genetic Algorithm (Feature Selection)  
• Binary mask representation  
• Tournament selection  
• Two-point crossover  
• Bit-flip mutation  
• Elitism  
• Fitness = Cross-validated ROC-AUC using Linear SVM  

3️⃣ SVM Expert Training  
• Train multiple LinearSVC classifiers on GA-selected subsets  
• Extract decision scores  
• Store as independent experts  

4️⃣ Zero-Sum Game Fusion (Game-Theoretic Ensemble)  
We solve:

    maximize_w  min_x  Σ w_i * y_x * f_i(x)

Where:
• w = mixture weights (mixed strategy)  
• f_i(x) = SVM decision score  
• y_x = true label  

This produces a robust minimax ensemble.

---

# 📊 Evaluation Metrics

• ROC-AUC  
• Accuracy  
• Optional: TPR / FPR  

We compare:

• Best single GA-SVM expert  
• Game-theoretic fused ensemble  

---

# 🚀 How to Run

1. Install dependencies:

    pip install numpy pandas scikit-learn scipy lightgbm

2. Download dataset from Kaggle and place:

    /kaggle/input/microsoft-malware-prediction/train.csv

3. Run the notebook/script.

---

# 📁 Project Structure

project/
│
├── data/
├── output/
├── malware_ga_svm_game.ipynb
├── README.md

---

# 🏗️ Experimental Configuration (1,000 samples)

GA population: 25  
GA generations: 12  
Selected features: 1200  
CV folds: 3  
SVM: LinearSVC  

Runtime: ~30–90 minutes depending on hardware.

---

# 🎯 Why Game-Theoretic Fusion?

Unlike majority voting, minimax fusion:

• Maximizes worst-case margin  
• Produces robust ensemble weights  
• Reduces overfitting risk  
• Is theoretically grounded in zero-sum optimization  

---

# 👨‍💻 Author

Abhishek Prithvi Teja Angadala  
MS Applied Artificial Intelligence  
Stevens Institute of Technology  

---

# ⚖️ License

Academic and research use only.
