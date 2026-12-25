# Airline Passenger Satisfaction Prediction

Which parts of a flight separate satisfied passengers from the rest? This project compares three classification models on about 130,000 airline survey responses and looks at which services matter most.

Course project, Introduction to Machine Learning (EEN 352), Pamukkale University, Fall 2026. The notebooks are written in Turkish.

## Results

Hyperparameters were chosen with 5-fold cross-validation on the training data. The scores below come from 25,976 passengers the models had not seen. Always guessing "not satisfied" would be right about 56% of the time.

| Model | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| kNN (k = 9) | 0.930 | 0.954 | 0.883 | 0.917 |
| Decision tree (depth 15) | 0.955 | 0.960 | 0.937 | 0.948 |
| **Random forest (200 trees)** | **0.964** | **0.973** | **0.944** | **0.958** |

![Feature importance](figures/feature_importance.png)

*Variable importance in the random forest, with labels in Turkish. The first four are online boarding, inflight wifi, cabin class and type of travel.*

- Online boarding and inflight wifi are the two most important variables in the random forest. They are also services an airline can improve.
- Business travellers in business class are the most satisfied group (72%). Among people on personal trips the rate is about 10%, even in business class (12%).
- Reaching 80% of total importance takes 12 of the 22 variables, so there is no single fix.

Feature importance shows what helps the prediction. It does not prove that improving a service causes higher satisfaction.

## Files

| File | Content |
|---|---|
| `01_exploratory_analysis.ipynb` | Data checks, charts, missing values, encoding |
| `02_modelling.ipynb` | Model selection, comparison, feature importance |

## How to run

1. Download `train.csv` and `test.csv` from [Airline Passenger Satisfaction on Kaggle](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction) and put them in a folder named `data`. They are not included here because Kaggle lists no open licence for them.
2. Install the packages: `pip install -r requirements.txt`
3. Run notebook 1, then notebook 2. Notebook 1 creates the cleaned files that notebook 2 reads.

## Limitations

The Kaggle page does not name the airline or say when the survey was done, so the results describe this dataset and not a specific carrier.
