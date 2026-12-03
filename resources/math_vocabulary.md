# Math Vocabulary

This page collects the mathematical words and symbols from the **Math Notes** in Python for Data Analysis. Each entry gives a short definition and the module where it is taught. Return to that module for an example.

You do not need to memorize these terms. Use this page as a reference when you read documentation, write up findings, or continue to machine learning in Python for Cloud & AI.

---

## Symbols

| Symbol | Read as | Meaning | Module |
|---|---|---|---|
| **n** | "n" | The number of values (the count) | 2.3 |
| **Σ** | "sigma" (capital) | Add up all of these | 2.3 |
| **x̄** | "x bar" | The mean of a sample | 2.3 |
| **μ** | "mu" | The mean, in the z-score formula | 3.5 |
| **σ** | "sigma" (lowercase) | The standard deviation | 3.5 |
| **r** | "r" | The correlation coefficient | 5.3 |
| **m** | "m" | The slope of a line | 5.3 |
| **b** | "b" | The intercept of a line | 5.3 |

---

## The Shape of Data

| Term | Meaning | Module |
|---|---|---|
| **Vector** | A list of numbers in a fixed order, such as a Series of numbers. | 2.1 |
| **Matrix** | A rectangular grid of numbers, described as rows × columns. | 2.1 |
| **Observation** | One row of a table: one record, such as one person or one sale. | 2.1 |
| **Feature (variable)** | One column of a table: a property measured for every observation. In machine learning, the columns a model uses to make a prediction. | 2.1, 4.4 |
| **Target** | In machine learning, the column a model predicts. | 4.4 |

---

## Summary Statistics

| Term | Meaning | Module |
|---|---|---|
| **Mean** | The average: the sum of the values divided by how many there are. x̄ = Σx / n | 2.3 |
| **Median** | The middle value when the data is sorted. It is not pulled much by extreme values. | 2.3, 3.1 |
| **Standard deviation** | How far the values typically are from the mean. | 2.3 |
| **Percentile** | The value below which a given percentage of the data falls. | 2.3 |
| **Quartiles (Q1, Q3)** | The 25th percentile (Q1) and the 75th percentile (Q3). | 2.3, 3.5 |
| **Interquartile range (IQR)** | The width of the middle half of the data. IQR = Q3 − Q1 | 3.5 |

---

## Outliers and Scaling

| Term | Meaning | Module |
|---|---|---|
| **Outlier** | A value far from the rest of the data. It may be an error or a real extreme. | 3.5 |
| **IQR rule** | Flags values more than 1.5 × IQR below Q1 or above Q3. | 3.5 |
| **Z-score** | How many standard deviations a value is from the mean. z = (x − μ) / σ | 3.5 |
| **Standardization** | Converting a whole column to z-scores, so it has a mean of 0 and a standard deviation of 1. | 3.5, 4.4 |
| **Min-max scaling** | Converting a column to values between 0 and 1. x_scaled = (x − min) / (max − min) | 4.4 |
| **One-hot encoding** | Representing a category as a separate yes/no column for each possible value. | 4.4 |
| **Feature engineering** | Creating and preparing columns so that patterns are easier to see or for a model to learn. | 4.4 |

---

## Relationships

| Term | Meaning | Module |
|---|---|---|
| **Correlation** | How strongly two columns move together along a straight line, from −1 to 1. | 5.3 |
| **Causation** | One thing directly causing another. Correlation alone does not show causation. | 5.3 |
| **Line of best fit** | The straight line that comes closest to all the points in a scatter plot. y = mx + b | 5.3 |
| **Slope** | How much y changes when x increases by 1. | 5.3 |
| **Intercept** | The value of y when x is 0. | 5.3 |
| **Linear regression** | Finding the line of best fit from data, and using it to make predictions. | 5.3 |

---

## Samples and Bias

| Term | Meaning | Module |
|---|---|---|
| **Population** | The whole group you want to learn about. | 5.4 |
| **Sample** | The part of the population that your data actually contains. | 5.4 |
| **Sampling bias** | When a sample differs from its population in a systematic way. | 5.4 |
