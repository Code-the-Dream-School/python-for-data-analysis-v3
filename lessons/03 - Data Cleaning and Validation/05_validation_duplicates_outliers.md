# 3.5 Validation, Duplicates, and Outliers

**Objective**: By the end of this module, you will be able to:

* Keep an untouched raw copy of your data before cleaning.
* Validate values against allowed ranges and allowed sets.
* Write a function that validates one record at a time and reports every problem it finds.
* Find and remove duplicate rows with `duplicated()` and `drop_duplicates()`.
* Flag outliers with the IQR rule and z-scores, and decide whether they are errors or real.

---

The earlier modules fixed *format* — missing values, wrong types, messy text. Validation asks a different question: **are these values plausible at all?** An age of 150, a department that doesn't exist, a salary a thousand times larger than the rest — these can be correctly typed and perfectly formatted while still being wrong. This module is the final gate before analysis: catch impossible values, remove accidental duplicates, and make a considered call on outliers.

---

## First, Keep a Raw Copy

We mentioned this in Module 3.1; here it becomes its own step. Before you change anything, save an untouched copy of the original data:

```python
raw_df = df.copy()   # never modified — your reference point
# ...do all cleaning on df...
```

Cleaning is a series of judgment calls, and you will sometimes want to undo one, compare "before and after," or prove to a reviewer what you changed. A raw copy makes every cleaning decision reversible and auditable. Note that it must be `.copy()` — a plain `raw_df = df` would be two names for the *same* DataFrame, so edits to `df` would change `raw_df` too.

---

## Validating Ranges

A **range check** confirms numeric values fall within sensible limits. Values outside the range are usually errors, so a common approach is to replace them with `NaN` and then handle them with the missing-data tools from Module 3.1:

```python
import numpy as np

# Ages must be between 18 and 65; anything else becomes NaN
df['Age'] = df['Age'].apply(lambda x: x if 18 <= x <= 65 else np.nan)

# Then fill the flagged values with the median
df['Age'] = df['Age'].fillna(df['Age'].median())
```

The lambda passed to `.apply()` (from Module 3.3) keeps a value when it's in range and returns `NaN` otherwise.

> A vectorized alternative does the same thing without `apply`, using a boolean mask and `.loc`:
> ```python
> df.loc[(df['Age'] < 18) | (df['Age'] > 65), 'Age'] = np.nan
> ```
> Both are correct — the mask version is faster on large data, the `apply` version reads a little more like a sentence. Use whichever is clearer to you.

---

## Validating Allowed Values

For categorical columns, the check is membership in an **allowed set** rather than a numeric range. `.isin()` tests each value against the set, and `~` (not) flips it to find the *invalid* rows:

```python
valid_departments = {'Sales', 'HR', 'Engineering'}

# Rows whose Department is NOT one of the allowed values
df[~df['Department'].isin(valid_departments)]
```

Surfacing the invalid rows lets you decide what to do — correct a typo (`"Salez"` → `"Sales"`), set it to `NaN`, or drop the row. The point of validation is to *find* the problems deliberately, not to let them slip through into your analysis.

---

## Validating Records as They Arrive

The checks above run on a whole column after the data is already in a DataFrame. Sometimes data arrives one **record** at a time instead. For example, an API returns one result per request, a scraper reads one item per page element, and a sign-up form submits one person at a time. In Week 1, you also produced records one at a time, as a list of dictionaries.

In these cases, it is useful to check each record at the **boundary** of your program, which is the point where data enters your code. A record that fails the check never reaches your analysis, and you keep a clear report of what was rejected and why.

Write the rules as a function. Using the habits from Module 1.5, give it type hints and a docstring. This function returns a **list of problems**, so an empty list means the record passed every check:

```python
VALID_DEPARTMENTS = {"Sales", "HR", "Engineering"}


def validate_row(row: dict) -> list[str]:
    """Return a list of problems found in one employee record.

    An empty list means the record passed every check.
    """
    problems = []
    if not 18 <= row["Age"] <= 65:
        problems.append(f"Age out of range: {row['Age']}")
    if row["Department"] not in VALID_DEPARTMENTS:
        problems.append(f"Unknown department: {row['Department']!r}")
    return problems
```

The function returns every problem it finds, not only the first one, so you can fix a bad record in one pass. Use it to separate valid records from rejected ones before you build a DataFrame:

```python
incoming = [
    {"Name": "Ana", "Age": 34, "Department": "Sales"},
    {"Name": "Ben", "Age": 150, "Department": "Engineering"},
    {"Name": "Cy", "Age": 16, "Department": "Salez"},
    {"Name": "Dee", "Age": 41, "Department": "HR"},
]

valid = []
for row in incoming:
    problems = validate_row(row)
    if problems:
        print(f"Rejected {row['Name']}: {'; '.join(problems)}")
    else:
        valid.append(row)

df = pd.DataFrame(valid)
```

```text
Rejected Ben: Age out of range: 150
Rejected Cy: Age out of range: 16; Unknown department: 'Salez'
```

Only Ana and Dee reach the DataFrame. Because `validate_row` is a function, you can also check it with `assert`, as in Module 1.5:

```python
assert validate_row({"Name": "Ana", "Age": 34, "Department": "Sales"}) == []
assert len(validate_row({"Name": "Cy", "Age": 16, "Department": "Salez"})) == 2
```

If your data is already in a DataFrame, `df.to_dict("records")` converts it to a list of dictionaries, one per row, so you can run the same function on it.

> [!Note]
> Checking data at the boundary is a standard practice in professional Python code. If you continue to Code the Dream's Python for Cloud & AI course, you will use a library called **Pydantic**. With Pydantic, you describe the rules for a record once, as a class, and Pydantic checks every record against those rules for you. The idea is the same as `validate_row`: state the rules clearly, check each record as it enters, and report every problem.

---

## Removing Duplicates

Duplicate rows inflate counts and skew averages. `duplicated()` flags them and `drop_duplicates()` removes them:

```python
df.duplicated()          # True for each row that repeats an earlier one
df = df.drop_duplicates()  # keep the first occurrence, drop the rest
```

Sometimes a row is a duplicate only in the columns that matter — the same customer entered twice with different timestamps, say. Use `subset=` to define "duplicate" by specific columns:

```python
df = df.drop_duplicates(subset='Name')   # one row per Name
```

> By default the *first* occurrence is kept. Pass `keep='last'` to keep the last instead, or `keep=False` to drop every row that has a duplicate.

---

## Handling Outliers

An **outlier** is a value far from the rest of the data. Unlike a range violation, an outlier is not automatically wrong, which is the key point of this section.

When you know the limits in advance, a fixed rule works, like the age range check earlier in this module. Often you do not know the limits in advance. What counts as an unusually high salary depends on the dataset. In that case, use a rule based on the data itself. This section covers the two most common rules. Both rules only **flag** values for you to examine. They do not decide what to do with them.

### The IQR Rule

Consider these ten salaries:

```python
salaries = pd.Series([52000, 48000, 61000, 55000, 58000, 50000, 63000, 47000, 59000, 950000])
```

The **IQR rule** flags any value that is far outside the middle half of the data:

```python
q1 = salaries.quantile(0.25)   # 50500.0
q3 = salaries.quantile(0.75)   # 60500.0
iqr = q3 - q1                  # 10000.0

lower = q1 - 1.5 * iqr         # 35500.0
upper = q3 + 1.5 * iqr         # 75500.0

salaries[(salaries < lower) | (salaries > upper)]
# 9    950000
```

The rule flags the salary of 950,000 and nothing else.

> **Math Note: Quartiles and the IQR**
>
> **Quartiles** divide sorted data into four equal parts. The **first quartile (Q1)** is the value below which 25% of the data falls. The **third quartile (Q3)** is the value below which 75% of the data falls. These are the `25%` and `75%` rows in the `describe()` output from Week 2.
>
> The **interquartile range (IQR)** is the distance between them:
>
> IQR = Q3 − Q1
>
> The IQR is the width of the middle half of the data. The IQR rule flags any value more than 1.5 × IQR below Q1 or above Q3. The number 1.5 is a widely used convention, not a law of mathematics. A larger number flags fewer values.
>
> Like the median (Module 3.1), quartiles are not pulled much by extreme values. That makes the IQR rule reliable even when the data contains a very large outlier.

### Z-Scores

A **z-score** measures how far a value is from the mean, counted in standard deviations:

```python
z = (salaries - salaries.mean()) / salaries.std()
```

A common rule flags values whose z-score is greater than 3 or less than −3:

```python
salaries[z.abs() > 3]
# (empty: no values flagged)
```

> **Math Note: The Z-Score**
>
> The formula for a z-score is:
>
> z = (x − μ) / σ
>
> * **x** is one value from the data.
> * **μ** (the Greek letter *mu*) is the mean of the data.
> * **σ** (the Greek letter *sigma*) is the standard deviation. The standard deviation measures how far values typically are from the mean.
>
> A z-score of 0 means the value equals the mean. A z-score of 2 means the value is two standard deviations above the mean, and −2 means two standard deviations below it.
>
> In machine learning, this same calculation is called **standardization**. It is used to put columns with very different ranges, such as age and salary, on the same scale.

Notice that the z-score rule did **not** flag the salary of 950,000. Its z-score is only 2.85. The outlier is so large that it pulls the mean up to 144,300 and makes the standard deviation very large. The outlier makes itself look less unusual. This effect is strongest in small datasets.

Use this guideline to choose a rule:

* Use the **IQR rule** for small datasets, or when you expect very extreme values. It is the safer default.
* Use **z-scores** for large datasets whose values are spread fairly evenly around the mean. In these datasets, the mean and standard deviation are stable.

### Error or Real Extreme?

After a rule flags a value, and before you "fix" it, ask whether it is an **error or a real extreme**:

* A recorded age of `150` is an error — no one is 150. Replace or remove it.
* A customer who spent 100× the average might be a real high-value customer. Deleting them would erase your most important data point.

Use outlier rules to *flag* extreme values, then apply domain judgment before changing anything. Deleting outliers without checking is a common way to produce a clean-looking but misleading analysis, which is one reason to keep the raw copy.

---

### AI Prompt: Retrieval Practice

Whether an outlier is an error or a genuine extreme is a judgment call worth practicing out loud.

1. Open your preferred AI chatbot.
2. Describe two outliers in your own words: one that is almost certainly a data-entry **error**, and one that is likely a **real** extreme value worth keeping.
3. Explain how you'd decide between replacing an outlier and keeping it.
4. Ask the AI whether your reasoning is sound and what questions it would ask about the data before deciding.

> **Example prompt:** "I'm learning to handle outliers in a dataset. I think [example A] is probably a data-entry error I should replace, and [example B] is a real extreme value I should keep, because [your reasoning]. What would you check about the data before deciding whether to remove an outlier?"

---

## Check for Understanding

**1. Why should you make `raw_df = df.copy()` before cleaning, rather than `raw_df = df`?**

* A) `.copy()` is faster
* B) `raw_df = df` makes two names for the same DataFrame, so cleaning `df` would also change `raw_df`
* C) There's no difference
* D) `.copy()` automatically cleans the data

<details>
<summary>Answer</summary>

B) Without `.copy()`, both names point at the same object and you'd lose your untouched reference the moment you edit `df`.

</details>

**2. Which method removes duplicate rows, keeping the first occurrence by default?**

* A) `duplicated()`
* B) `drop_duplicates()`
* C) `unique()`
* D) `remove_duplicates()`

<details>
<summary>Answer</summary>

B) `drop_duplicates()` removes repeats. `duplicated()` only *flags* which rows are duplicates.

</details>

**3. You find a customer whose spending is 100× everyone else's. What's the best first step?**

* A) Delete the row immediately — it's an outlier
* B) Investigate whether it's a data-entry error or a real high-value customer before changing anything
* C) Replace it with the median automatically
* D) Ignore all outliers

<details>
<summary>Answer</summary>

B) Outliers aren't automatically errors. Flag it, then use domain judgment — deleting a real extreme value can badly distort your conclusions.

</details>

**4. A dataset of 10 house prices contains one mansion priced 40 times higher than the others. Which rule is more likely to flag it, and why?**

* A) The z-score rule, because it uses the mean
* B) The IQR rule, because quartiles are not pulled much by one extreme value
* C) Both rules always flag the same values
* D) Neither rule, because 12 values is too few to have outliers

<details>
<summary>Answer</summary>

B) The mansion pulls the mean up and makes the standard deviation large, which shrinks its own z-score. Quartiles depend on the middle of the sorted data, so the IQR rule still flags the mansion.

</details>

**5. `validate_row(record)` returns `[]`. What does this mean?**

* A) The function failed to run
* B) The record passed every check
* C) The record has no fields
* D) The record should be rejected

<details>
<summary>Answer</summary>

B) The function returns a list of problems, so an empty list means it found no problems.

</details>

---

## Further Reading

* [`DataFrame.drop_duplicates` documentation](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop_duplicates.html)
* [`Series.isin` documentation](https://pandas.pydata.org/docs/reference/api/pandas.Series.isin.html)
* [`DataFrame.copy` documentation](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.copy.html)
* [`Series.quantile` documentation](https://pandas.pydata.org/docs/reference/api/pandas.Series.quantile.html)
* [Khan Academy: Interquartile range (IQR)](https://www.khanacademy.org/math/statistics-probability/summarizing-quantitative-data/interquartile-range-iqr/a/interquartile-range-review)
* [Khan Academy: Z-scores review](https://www.khanacademy.org/math/statistics-probability/modeling-distributions-of-data/z-scores/a/z-scores-review)
