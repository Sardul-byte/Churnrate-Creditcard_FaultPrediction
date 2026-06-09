# Churn Rate, Credit Card Fault Prediction, and Analysis

This repository contains a data science project focused on credit card churn and fault prediction analysis. It includes a Jupyter notebook with exploratory data analysis, model building, and predictive evaluation, as well as supplementary dashboard and presentation files.

## Project Contents

- `Credit_risk_prediction_model.ipynb` - Main Jupyter notebook for data cleaning, analysis, model training, and evaluation.
- `Customer-Churn-Records.csv` - Dataset used for churn and fault prediction modeling.
- `submission.csv` - Example submission format or model output.
- `DataAnalysis_dashboard.pbix` - Power BI dashboard for visual analysis.
- `Insights_ppt.pptx` - Presentation summarizing findings and results.
- `Round1_ps.png` / `Round2_ps.pdf` - Additional result or review artifacts.

## Overview

The notebook explores credit card customer behavior to identify churn risk and potential faults. It is designed to:

- analyze customer churn patterns
- preprocess and clean the dataset
- build predictive models for churn/fault detection
- evaluate performance using standard metrics
- deliver insights through visual analysis

## Getting Started

1. Clone the repository:

```bash
git clone https://github.com/Sardul-byte/Churnrate-Creditcard_FaultPrediction.git
cd Churnrate-Creditcard_FaultPrediction
```

2. Install dependencies. Create a Python virtual environment:

```bash
python -m venv .venv
.\.venv\Scripts\Activate.ps1  # PowerShell
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

3. Open the notebook:

```bash
jupyter notebook Credit_risk_prediction_model.ipynb
```

4. Run each notebook cell in order to reproduce the analysis.

## Notes

- The dataset file is included in the repository.
- If you want to add scripts or convert the notebook into modular Python code, create a `src/` folder and move reusable code there.

## Recommended Improvements

- add a `requirements.txt` file for reproducible dependencies
- include a `LICENSE` file if you want to open-source the work
- optionally add a `src/` folder for reusable Python modules

## License

This repository does not currently include a license. Add one if you want to share the project publicly.
