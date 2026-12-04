# BNAN 420: Healthcare Claims Fraud Analysis

**Bryce Hatch** · Business Analytics, Eller College of Management, University of Arizona · Fall 2026

Python project that finds what separates fraudulent healthcare claims from legitimate ones, builds a predictive model, and ships a fraud-screening tool an auditor can use.

📓 **[Open the notebook](BNAN_420_Healthcare_Fraud_Analysis.ipynb)** (outputs included) · 📄 **[Resume](https://github.com/Bhatch7326/Bnan_430/blob/main/Resume/Bryce_Hatch_Resume.pdf)**

## Results

- **Data:** 43,000+ simulated healthcare claims (2017-2019)
- **Segmentation:** K-means clustering to find groups of claims with similar risk profiles
- **Models compared:** logistic regression vs random forest vs gradient boosting
- **Best model:** gradient boosting, **AUC 0.899**
- **Business impact:** auditing the top 10% of flagged claims catches about **60% of fraud**, roughly **6x** better than random audits
- **Tool:** a Gradio app that scores a claim and flags it for review

## Tools

Python · pandas · NumPy · seaborn · matplotlib · scikit-learn · Gradio · Google Colab

## More of my work

- [BNAN 430 data visualization portfolio](https://github.com/Bhatch7326/Bnan_430)
- [Hatch's Picks (NFL model)](https://github.com/brycemhatch-eng/Hatch-s-Picks) · [Hatch's Hoops (college basketball model)](https://github.com/brycemhatch-eng/Hoops)
