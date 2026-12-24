# AI Engineering Assignment 4: Machine Learning and Deep Learning

Two Google Colab notebooks from my PSEB AI Engineering course.

## Notebooks

- **ZainabJaved_ML_Assignment.ipynb**: Customer churn prediction. Compares Logistic Regression and Random Forest using precision, recall and F1, and tests Random Forest `max_depth` values with cross-validation.
- **ZainabJaved_DL_Assignment.ipynb**: A PyTorch neural network (MLP) on the `make_moons` dataset. Compares learning rates 0.001 and 0.01 and reports test accuracy.

## Key results

- **ML:** Logistic Regression was selected (recall 0.784, F1 0.337). Random Forest had higher accuracy (0.854) but caught only 31% of churners.
- **DL:** Learning rate 0.01 reached lower validation loss. Test accuracy was 96.7% vs 95.0% for learning rate 0.001.

## Tools

Python, pandas, scikit-learn, PyTorch, matplotlib, Google Colab

## Note

The churn dataset is synthetic and comes from the course, so these results are a learning exercise rather than production performance. To run the ML notebook, upload `online_store_customer_churn.csv` when Colab asks for it.
