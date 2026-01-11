# naive-bayes-hyperparameter-analysis


## 🚀 How to Run

### Prerequisites:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### Run Notebooks:
```bash
# Open in Jupyter
jupyter notebook NaiveBayes.ipynb


# Or use Jupyter Lab
jupyter lab
```

### Execute:
1. Open notebook
2. Click **"Restart & Run All"**
3. Datasets download automatically from UCI
4. All outputs generate in ~2-3 minutes



---

## What's in Each Notebook

### Naive Bayes Notebook Structure:

**Part 1: Dataset Preparation**
- Creating Train-Test Split

**Part 2: Data Visualization**

**Part 3: Implementing Gaussian Naive Bayes**
- Helper Functions for Evaluation

**Part 4: Finding the Best Smoothing Parameter**
- Visualizing Performance Across Different Alpha Values
- Understanding the Results
- Final Model

**Part 5: Testing the Independence Assumption**
- Creating Datasets with Duplicate Features
- Training Models on Each Dataset
- Visualizing the Impact of Duplicate Features
- Understanding Why This Happens

---


## Results Summary

### Naive Bayes (Spambase Dataset)
| Metric | Train | Test |
|--------|-------|------|
| Accuracy | 82.09% | **83.39%** |
| Precision | 82.01% | 83.96% |
| Recall | 82.01% | 85.47% |
| F1 Score | 82.01% | 83.27% |

**Best Configuration:** α = 0.001 (variance smoothing)



---




