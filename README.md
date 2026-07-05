# Customer Marketing Response Prediction

## Overview

A machine learning project that predicts customer response to marketing campaigns by analyzing customer demographics, purchasing behavior, and historical engagement patterns. The model helps businesses optimize marketing spend and improve campaign ROI.

## Quick Start

### Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Usage

1. Open the Jupyter notebook:
   ```bash
   jupyter notebook Marketing_Campaign_Response_Prediction.ipynb
   ```

2. Run cells sequentially to execute the full pipeline

3. Load the trained model:
   ```python
   import pickle
   
   with open("best_model.pkl", "rb") as file:
       model = pickle.load(file)
   
   # Make predictions on new data
   predictions = model.predict(new_customer_data)
   ```

## Dataset

- **Records**: 2,240+ customer records
- **Features**: 28 customer attributes (demographics, spending, purchase channels)
- **Target**: Customer response to marketing campaign (binary: 0 or 1)

Key attributes include customer income, age, family status, spending by product category, purchase frequency by channel, and historical campaign responses.

## Project Structure

```
Marketing_Campaign_Response_Prediction/
├── README.md
├── Marketing_Campaign_Response_Prediction.ipynb
├── Dataset/
│   └── marketing_data.csv
```

## Methodology

1. **Data Cleaning**: Remove duplicates, handle missing values, encode categorical variables
2. **Exploratory Analysis**: Statistical summaries and visualizations (distributions, correlations, spending patterns)
3. **Data Preparation**: Split into 80% training and 20% testing sets
4. **Model Training**: Train three classification models (Logistic Regression, Decision Tree, Random Forest)
5. **Evaluation**: Compare models using Accuracy, Precision, Recall, and F1-Score
6. **Deployment**: Save best-performing model for production use

## Models

| Model | Type | Strength |
|-------|------|----------|
| Logistic Regression | Linear | Simple and interpretable |
| Decision Tree | Tree-based | Non-linear relationships |
| Random Forest | Ensemble | Best overall performance |

The Random Forest model achieves the highest accuracy and is used for predictions.

## Results

Expected performance metrics:
- **Accuracy**: 85-92%
- **Precision**: 80-88%
- **Recall**: 60-75%
- **F1-Score**: 70-85%

## Key Findings

- Wine and meat product spending are strong predictors of campaign response
- Higher income customers show distinct response patterns
- Online purchases indicate stronger engagement likelihood
- Recent customer activity is a significant factor
- Family size influences response probability

## Technologies

- Python 3.7+
- pandas, numpy (data processing)
- matplotlib, seaborn (visualization)
- scikit-learn (machine learning)
- pickle (model serialization)
- Jupyter Notebook (development environment)

## License

This project is provided as-is for educational and commercial use.
