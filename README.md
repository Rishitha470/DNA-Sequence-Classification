# DNA Sequence Classification — Promoter vs Non-Promoter

A machine learning project to classify **E. coli DNA sequences** as promoter or non-promoter regions.

Promoters are specific regions in DNA where RNA polymerase binds to begin transcription — essentially the "start" signal for a gene. Identifying them computationally helps in genomics research and drug target discovery. This project treats it as a binary classification problem and compares 6 supervised learning algorithms.

---

## Results

| Algorithm | Mean Accuracy | Std Dev |
|---|---|---|
| KNN | **98.09%** | 3.82% |
| Random Forest | **98.09%** | 3.82% |
| SVM | **98.09%** | 3.82% |
| Naive Bayes | **98.09%** | 3.82% |
| Logistic Regression | **98.09%** | 3.82% |
| Decision Tree | 90.55% | 10.93% |

KNN, Random Forest, SVM, Naive Bayes, and Logistic Regression all achieve **98.09%** accuracy on 10-fold cross-validation. Decision Tree underperforms at 90.55% with much higher variance — this is expected on small datasets (106 samples) where individual trees tend to overfit some folds.

**Box plot comparing all algorithms:**

![Algorithm Comparison](algorithm_comparison.png)

---

## Dataset

**UCI Molecular Biology (Promoter Gene Sequences)**
- 106 E. coli DNA sequences, each exactly 57 nucleotides long
- Perfectly balanced: 53 promoter (`+`) and 53 non-promoter (`-`) sequences
- The dataset was originally collected by Towell et al. (1990) to evaluate hybrid learning algorithms
- Source: https://archive.ics.uci.edu/ml/datasets/Molecular+Biology+(Promoter+Gene+Sequences)

Each raw data row looks like this:
```
+,S10,\tacagtatttcattgaagttttttggggtcgccgaaagtttgagttttataatcttttta
-,B12,\tttggcactcaaaataaacatataatttcatttatatttttaaatttcaaataatttttttttg
```
The three fields are: class label (`+`/`-`), sequence name, and the DNA sequence.

---

## What I Did

### Preprocessing

The raw sequences are strings of characters (a, t, g, c). ML algorithms need numbers. The preprocessing pipeline converts them:

**Step 1 — Clean the sequence column**  
The raw file has tab characters embedded in the sequence field. These are stripped and the last 57 characters of each row are taken as the sequence.

**Step 2 — Split into 57 individual feature columns**  
Each position in the sequence becomes its own column (`pos_1` through `pos_57`). This converts one string into 57 categorical features.

**Step 3 — Encode nucleotides as numbers**  
Each nucleotide is label-encoded: `a=0, c=1, g=2, t=3`. This gives a 106×57 numeric feature matrix.

**Step 4 — Encode class labels**  
`+` (promoter) and `-` (non-promoter) are encoded as integers. The final feature matrix is `X: (106, 57)` and the label vector is `y: (106,)`.

### Feature Extraction

The encoding approach treats each nucleotide position as an independent categorical feature. This is a simple but effective representation — it captures what nucleotide is at each of the 57 positions without making assumptions about interactions between positions.

### Models Trained

Six algorithms were trained and compared:

- **K-Nearest Neighbors (KNN)** — classifies each sample by looking at its k nearest neighbours in the 57-dimensional feature space and voting on the class
- **Decision Tree** — learns a tree of if-else rules directly from the data (e.g., "if position 12 is 'g' and position 28 is 't', then promoter")
- **Random Forest** — builds 100 decision trees, each on a random subset of data and features, then votes — this reduces the overfitting problem that single trees have
- **SVM (RBF kernel)** — finds a hyperplane in high-dimensional space that maximally separates promoter from non-promoter sequences; the RBF kernel handles non-linear boundaries
- **Naive Bayes** — probabilistic model that computes the likelihood of each class given the nucleotide at each position, assuming positions are independent
- **Logistic Regression** — learns a linear decision boundary in the 57-feature space

### Evaluation

Used **10-fold cross-validation** throughout. With only 106 samples, a single 80/20 train-test split would give unreliable results — the accuracy could vary significantly just from which 21 samples land in the test set. Cross-validation splits the data 10 different ways, trains and tests 10 times, and averages the results, giving a much more honest estimate.

### Box Plot Analysis

The box plot shows accuracy distributions across all 10 folds per model. Key observations:

- **KNN, RF, SVM, NB, LR** all show tight boxes near 1.0 — they are accurate AND consistent
- **Decision Tree** shows a wide box — sometimes it does well, sometimes poorly, depending on the specific fold. This is the classic overfitting problem with single trees on small datasets
- The box plot is more informative than just reporting mean accuracy, because it reveals which models are stable and which are sensitive to which samples they see

---

## How to Run

**Requirements:**
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

**Steps:**
1. Clone this repo or download the files
2. Make sure `promoters.data` is in the same folder as the notebook
3. Open `DNA_Classification.ipynb` in Jupyter or VS Code
4. Run all cells from top to bottom

The notebook loads data, preprocesses it, trains all 6 models, prints accuracy scores, and generates the box plot.

---

## File Structure

```
.
├── DNA_Classification.ipynb    complete notebook — all code, output, and analysis
├── promoters.data              raw UCI dataset (106 sequences, included in repo)
├── algorithm_comparison.png    box plot comparing all 6 algorithms
├── requirements.txt            Python dependencies
├── .gitignore
└── README.md
```

---

## Resume Points Covered

| Resume point | Where it is shown |
|---|---|
| Classify DNA sequences as promoter/non-promoter using sequence encoding | Steps 2–3 in notebook: nucleotide encoding + classification |
| Supervised learning techniques | 6 algorithms: KNN, Decision Tree, RF, SVM, Naive Bayes, Logistic Regression |
| Preprocessing and feature extraction | Steps 1–4: cleaning, splitting into 57 columns, label encoding |
| Model evaluation for genomic sequence prediction | 10-fold cross-validation, accuracy scores per fold |
| Box plots to compare algorithms and identify best model | Section 6 of notebook, `algorithm_comparison.png` |

---

## Reference

Towell, G., Shavlik, J., and Noordewier, M. (1990). *Refinement of Approximate Domain Theories by Knowledge-Based Neural Networks.* Proceedings of the Eighth National Conference on Artificial Intelligence (AAAI-90).  
UCI ML Repository: https://archive.ics.uci.edu/ml/datasets/Molecular+Biology+(Promoter+Gene+Sequences)

## Tech Stack

Python 3 · pandas · numpy · scikit-learn · matplotlib · Jupyter Notebook
