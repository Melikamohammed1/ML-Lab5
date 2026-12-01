# ML Lab 5: Decision tree vs random forest vs gradient boosting

Predicts whether a support ticket gets escalated. Three tree-based classifiers are compared with stratified 5-fold CV (F1 and ROC-AUC), tuned on training data only, and the selected model is scored once on a held-out test set.

## Files
- `Lab_5.ipynb` - code, outputs, reflection answers and recommendation
- `data/_classification_escalation.csv` - 1,000 synthetic tickets, target `escalated`

## Results (tuned, 5-fold CV)
| Model | CV F1 | CV ROC-AUC |
|---|---|---|
| Decision tree | 0.508 +/- 0.052 | 0.680 |
| Random forest | 0.520 +/- 0.060 | 0.710 |
| Gradient boosting (selected) | 0.522 +/- 0.027 | 0.719 |

Test set (200 tickets): F1 0.515, ROC-AUC 0.704.

## How to run
    pip install numpy pandas matplotlib scikit-learn jupyter
Open `Lab_5.ipynb` and Run All. Needs scikit-learn 1.4 or newer. Keep the `data/` folder next to the notebook.
