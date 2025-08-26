# Patient Treatment Classification

**Machine Learning Using Electronic Health Records (EHR)**

***

## 🚀 Project Overview

This project implements machine learning models to classify the **treatment requirement (in-care/out-care)** for hospital patients based on laboratory results recorded in their **electronic health records (EHR)**. The dataset, collected from a private hospital in Indonesia, consists of various numerical lab test results along with demographic details.

***

## 🏥 Problem Statement

Classify whether a patient requires further medical treatment (*in-care*) or can be safely discharged (*out-care*) using historical EHR data. Correct classification helps avoid both missed treatments and unnecessary hospital admissions, directly influencing healthcare costs and patient outcomes.

***

## 📊 Dataset

- **File:** `data-ori.csv`
- **Features (columns):** Lab test results (e.g., HAEMATOCRIT, HAEMOGLOBINS, ERYTHROCYTE, LEUCOCYTE, etc.), Age, Sex, and Treatment Source.
- **Target:** `SOURCE` (“in” = patient needs in-care; “out” = patient can be discharged).
- **Size:** 1,324 records

***

## 🛠️ Solution Approach

1. **Preprocessing:**
    - Cleaned data, converted categorical variables to numeric (SEX: M=1, F=0; SOURCE: out=0, in=1)
    - Visualized data distribution with heatmaps, boxplots, and histograms
    - Applied MinMax scaling
2. **Model Training and Evaluation:**
    - Implemented three supervised ML classifiers:
        - **Extra Trees Classifier** (ensemble decision trees)
        - **Gradient Boosting Classifier** (boosted ensemble)
        - **Multi-Layer Perceptron (MLP)** (deep learning neural network)
    - Performed extensive hyperparameter tuning with GridSearchCV
    - Used **recall** as the principal performance metric (minimizing false negatives is critical in medical settings)
    - Visualized results with confusion matrices and bar charts of model recall
3. **Cost-Benefit Analysis:**
    - Evaluated the financial impact of deploying the best-performing model (Gradient Boosting, Recall ≈ 0.63)
    - Calculated net savings for the hospital by reducing unnecessary and missed treatments

***

## 📈 Results

| Model | Recall Score |
| :-- | :-- |
| Extra Trees Classifier | ~ |
| Gradient Boosting | 0.63 |
| Multi-Layer Perceptron | ~ |

- **Gradient Boosting** delivered the highest recall (0.63), identifying 63% of patients requiring treatment.
- Deploying the classifier led to estimated **annual savings of €538,000** compared to treating everyone by default, as per business assumptions.
- **Primary metric:** Recall, prioritizing reducing false negatives (missed treatments).

***

## 📂 Repository Structure

```
├── ca1_data_mining.py                             # Main code (Python, Colab export)
├── data-ori.csv                                   # Patient EHR data
├── COST-BENEFITS-ANALYSIS.docx                    # Business cost-benefit calculations
├── CA1_DataMining.pptx                            # Project presentation
```


***

## ▶️ How to Run

1. Install requirements:

```bash
pip install -r requirements.txt
```

*(Or use Google Colab with all packages pre-installed.)*
2. Place `data-ori.csv` in the same directory as the notebook or script.
3. Run the main Python file:

```bash
python ca1_data_mining.py
```

*(Or run the notebook in Colab / Jupyter)*

***

## 📑 Key Files

- **ca1_data_mining.py**
End-to-end implementation with data loading, preprocessing, model training, hyperparameter tuning, evaluation, and visualization.
- **COST-BENEFITS-ANALYSIS.docx**
Financial analysis quantifying net savings by comparing the modeled approach with the default “treat all” strategy.
- **CA1_DataMining.pptx**
Slideshow overview of EHR data, methodology, and results.

***

## 🔑 Key Takeaways

- **EHR-based predictive ML** can dramatically improve operational and financial outcomes for hospitals.
- **High recall** is crucial: better to slightly over-treat than risk missed treatments in clinical contexts.
- **Cost/benefit analysis** is vital for translating ML results into actionable health system policy.

***

## 📬 Contact

For questions, suggestions, or collaboration opportunities, please open an issue or create a pull request.

***

