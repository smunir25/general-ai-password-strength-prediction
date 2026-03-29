# Password Strength Prediction

A machine learning project that classifies password strength using NLP-based text features. The model is trained on a labeled password dataset and evaluated across multiple classifiers to accurately predict whether a password is **Weak**, **Medium**, or **Strong**.

## Features

- Text-based feature extraction using TF-IDF vectorization on raw password strings
- Multiple classifiers evaluated: Logistic Regression and Gradient Boosting
- Handles malformed dataset entries gracefully during loading
- Interactive prediction — input any password to get its strength classification
- End-to-end notebook covering EDA, preprocessing, training, and evaluation

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Scikit-learn | TF-IDF vectorizer, Logistic Regression, Gradient Boosting |
| Pandas / NumPy | Data manipulation |
| Seaborn | Exploratory data visualization |

## Project Structure

```
password-strength-prediction/
├── Checking Password Strength.ipynb    # Full ML notebook
├── Password Strength.csv               # Labeled password dataset
└── LICENSE
```

## Getting Started

### Prerequisites

- Python 3.7+
- Jupyter Notebook

### Installation

```bash
git clone https://github.com/smunir25/general-ai-password-strength-prediction.git
cd general-ai-password-strength-prediction
pip install numpy pandas seaborn scikit-learn notebook
```

### Run

```bash
jupyter notebook "Checking Password Strength.ipynb"
```

## Dataset

The dataset (`Password Strength.csv`) contains labeled passwords with the following strength classes:

| Label | Class |
|-------|-------|
| `0` | Weak |
| `1` | Medium |
| `2` | Strong |

## Model

- **Feature Extraction:** TF-IDF on raw password characters/tokens
- **Classifiers Evaluated:** Logistic Regression, Gradient Boosting Classifier
- **Best Model:** Gradient Boosting Classifier

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
