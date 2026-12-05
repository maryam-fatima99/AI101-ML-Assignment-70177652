# Data for Task A1

Dataset: Breast Cancer Wisconsin (Diagnostic), UCI ML Repository (id 17).
569 samples, 30 numeric features, target malignant (212) / benign (357).

No download is needed. The notebook loads it with:

    from sklearn.datasets import load_breast_cancer
    data = load_breast_cancer(as_frame=True)

Alternative source: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

Reference: W. H. Wolberg, W. N. Street and O. L. Mangasarian, "Breast Cancer Wisconsin (Diagnostic)", UCI Machine Learning Repository, 1995. DOI: 10.24432/C5DW2B
