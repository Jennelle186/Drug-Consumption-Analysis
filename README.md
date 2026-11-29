# 💊 Illegal Drug Consumption: Risk Factor Analysis & Prediction

> Which personality traits and demographic factors predict illegal drug use? A statistical and machine learning study of 1,884 survey respondents.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-006400)
![Statsmodels](https://img.shields.io/badge/Statsmodels-4051B5)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

📄 **Full research paper:** [`Lorenzo, Ceed Jennelle [MIT 209] Research Paper.pdf`](./Lorenzo,%20Ceed%20Jennelle%20%5BMIT%20209%5D%20Research%20Paper.pdf)
📓 **Notebook:** [`MIT 209 FINAL PROJECT.ipynb`](./MIT%20209%20FINAL%20PROJECT.ipynb)

![Correlation between personality traits and illegal drug use](docs/personality-drug-correlation-heatmap.png)

---

## 🎯 Research Objectives

1. **Describe** drug use patterns and how they relate to personality and demographics
2. **Identify** which factors are statistically significant predictors of use for each drug
3. **Predict** whether a person is a drug user with machine learning models

## 📦 Dataset

- **1,884 respondents**, 32 columns, no missing values
- **Demographics:** age, gender, education, country, ethnicity
- **Personality scores:** Big Five (NEO-FFI-R), impulsiveness (BIS-11), sensation seeking (ImpSS)
- **Drugs analyzed:** Ecstasy, Heroin, Ketamine, LSD, Meth, Mushrooms, VSA (volatile substances)
- Source: [UCI Drug Consumption (Quantified) dataset](https://archive.ics.uci.edu/dataset/373/drug+consumption+quantified)

## 🔧 Methodology

| Step | What I Did |
|---|---|
| **Preprocessing** | Converted the 7-level usage scale (`CL0`–`CL6`) into **User / Non-user**, and one-hot encoded the demographics |
| **EDA** | Plotted distributions of drug use, demographics, and personality traits |
| **Correlation** | Heatmap of personality traits against each drug |
| **Statistical modeling** | A separate **logistic regression** (statsmodels) for each drug to find significant predictors (p < 0.05) |
| **Machine learning** | Compared **SVM, Random Forest, and XGBoost** on a 70/30 train-test split |

## 📊 Key Findings

**Lifetime use rates:** Mushrooms **47.9%** · Ecstasy **45.9%** · LSD **43.3%** · Meth 24.2% · VSA 22.8% · Ketamine 21.0% · Heroin 14.9%

**Most frequent significant predictors:**
- **Openness to experience (Oscore)** was significant for **all 7 drugs**
- **Sensation seeking (SS)** was significant for 5 of 7 drugs
- **Being male** was significant for 6 of 7 drugs
- Age group and country (especially the UK) also mattered for several drugs

![How often each factor was a significant predictor across the 7 drugs](docs/significant-predictors-frequency.png)

### 🤖 Model Performance (predicting any illegal drug use)

| Model | Features | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|
| SVM (linear) | Big Five traits | 76% | 0.76 | 0.90 | 0.83 |
| Random Forest | SS, Oscore, Age 45–54, Male | 70% | 0.75 | 0.80 | 0.77 |
| **XGBoost** | SS, Oscore, Age 45–54, Male | **76.5%** | **0.79** | **0.87** | **0.83** |

XGBoost performed best using only **4 features**, all selected from the regression results. Openness (Oscore) was its most important feature, followed by sensation seeking (SS):

<p align="center"><img src="docs/xgboost-feature-importance.png" alt="XGBoost feature importance" width="500"/></p>

## ⚠️ Limitations

- Self-reported survey data, mostly from UK and US respondents
- A 3-class model (Non-user / Occasional / Frequent) could not detect the small "Occasional" group, so I reported the binary model instead
- Some per-drug logistic regressions did not fully converge, so their p-values should be read with caution

## 🛠️ Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · Statsmodels · scikit-learn · XGBoost · Jupyter

## ▶️ How to Run

```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn xgboost jupyter
jupyter notebook "MIT 209 FINAL PROJECT.ipynb"
```

---

Completed for **MIT 209** (Master's in Information Technology).
**Author:** Ceed Jennelle Lorenzo · [LinkedIn](https://www.linkedin.com/in/ceed-jennelle-lorenzo-49729a242/)
