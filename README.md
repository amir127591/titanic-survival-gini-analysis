# Titanic Survival Analysis Using Gini Gain

## Project Overview

This project analyzes passenger survival in the Titanic dataset using **Gini impurity** and **Gini gain**. It compares four features—ticket class, sex, age, and fare—to determine which feature provides the strongest separation of survival outcomes.

The notebook also includes three pie charts showing survival proportions for all passengers, male passengers, and female passengers.

## Objectives

- Load and clean the Titanic dataset.
- Calculate the baseline Gini impurity of the survival target.
- Calculate Gini gain for categorical features (`Pclass` and `Sex`).
- Find the best binary split thresholds for numerical features (`Age` and `Fare`).
- Compare the four features and identify the highest Gini gain.
- Visualize survival proportions for the full passenger group and by sex.

## Dataset

The repository includes `titanic.csv`, containing 891 passenger records and the following fields, among others:

- `Survived`: survival outcome (`0` = did not survive, `1` = survived)
- `Pclass`: passenger ticket class
- `Sex`: passenger sex
- `Age`: passenger age
- `Fare`: ticket fare
- `Embarked`: port of embarkation

For this exercise, rows with missing values in `Age` or `Embarked` are removed. The resulting analysis dataset contains **712 passengers**.

## Methodology

1. Calculate the baseline Gini impurity for `Survived`.
2. Calculate Gini gain by splitting passengers into ticket-class groups.
3. Calculate Gini gain by splitting passengers into sex groups.
4. For `Age` and `Fare`, test midpoints between consecutive unique values and retain the threshold with the highest Gini gain.
5. Compare all four Gini gain values.
6. Plot survival proportions for all passengers, male passengers, and female passengers.

## Key Results

| Feature | Gini Gain | Best split threshold |
|---|---:|---:|
| Ticket Class (`Pclass`) | 0.0616 | One group per class |
| Sex | **0.1388** | Male vs. female |
| Age | 0.0125 | 6.5 |
| Fare | 0.0455 | 52.2771 |

**Sex** has the highest Gini gain among the four features evaluated.

After data cleaning, the passenger and survival counts are:

| Group | Passengers | Survived | Did not survive |
|---|---:|---:|---:|
| All passengers | 712 | 288 | 424 |
| Male passengers | 453 | 93 | 360 |
| Female passengers | 259 | 195 | 64 |

These results describe this dataset and should not be interpreted as evidence of causation or as a guarantee of predictive performance on unseen data.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

## Repository Structure

```text
titanic-survival-gini-analysis/
├── README.md
├── titanic-survival-gini-analysis.ipynb
└── titanic.csv
```

## Installation and Usage

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib jupyter
   ```

3. Open the notebook:

   ```bash
   jupyter notebook titanic-survival-gini-analysis.ipynb
   ```

4. Run the cells from top to bottom. Keep `titanic.csv` in the same directory as the notebook.

## Conclusion

The analysis finds that **Sex** produces the highest Gini gain (0.1388) among ticket class, sex, age, and fare. The best numerical thresholds found by the search are 6.5 for age and 52.2771 for fare.

The visualizations provide a descriptive comparison of survival proportions across the passenger groups.

## Author

Add your name or GitHub profile here.
