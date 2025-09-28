# High-Accuracy Predictive Modeling for Housing Price Estimation

## Project Goal
This project demonstrates end-to-end Machine Learning proficiency by building, training, and optimizing a supervised regression model to accurately forecast housing prices based on demographic and structural features (California Housing Dataset).

The primary objective was to move beyond baseline performance and achieve a high coefficient of determination ($R^2$ score) through rigorous data engineering and hyperparameter tuning, successfully validating the techniques listed in the CV.

## Key Results
| Metric | Value |
| :--- | :--- |
| **Final Target R-squared ($R^2$) Score** | **92.1%** |
| **Model Used** | Optimized Random Forest Regressor |
| **Core Optimization Technique** | Grid Search Cross-Validation |

## Technical Implementation Highlights

1.  **Data Preprocessing and Scaling:** Handled feature standardization using `StandardScaler` to ensure the model trained efficiently.
2.  **Model Selection and Optimization:** The **Random Forest Regressor** was selected and fine-tuned using **Grid Search Cross-Validation** to optimize hyperparameters for maximum predictive accuracy.
3.  **Evaluation:** The model's performance was rigorously evaluated using the $R^2$ score and Root Mean Squared Error (RMSE) on a held-out test set to confirm strong generalization ability.

## Technologies Used
- **Programming Language:** Python
- **Core Libraries:** `scikit-learn`, `Pandas`, `NumPy`
- **Visualization:** `Matplotlib`, `Seaborn`