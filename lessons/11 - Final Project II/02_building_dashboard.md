# Building the Dashboard

**Objective**: Build your planned dashboard in Streamlit, reading your cleaned data and wiring filters to metrics and charts.

---

With the layout planned (Module 11.1), this module builds it. You are applying Week 9 to your own data, so the tools are familiar: `st` display functions, widgets, layout, and `st.plotly_chart`. The one new element is reading your real data.

## Set Up the Project and Read the Data

Your project repository started from Code the Dream's starter, so it already contains the files you need:

* `streamlit_app.py` draws the dashboard page.
* `data.py` holds the functions that load and filter your data.
* `data/cleaned_data.csv` is the cleaned dataset you committed in Week 10.

This is the structure from Module 9.4. The code that prepares data lives in `data.py`, and `streamlit_app.py` only draws the page. The starter's `data.py` already includes a function that reads your cleaned data:

```python
from pathlib import Path

import pandas as pd

DATA_PATH = Path(__file__).parent / "data" / "cleaned_data.csv"


def load_data() -> pd.DataFrame:
    """Read the cleaned dataset committed in Week 10."""
    return pd.read_csv(DATA_PATH)
```

`DATA_PATH` uses `pathlib` from Week 1. `Path(__file__).parent` is the folder that contains `data.py`, so the app finds the CSV file no matter which folder you start it from. This prevents a common "file not found" error after you deploy. Because the CSV file is in your repository, it will also be available when you deploy (Module 11.3).

Reading the already-cleaned data keeps the dashboard focused on presentation, not cleaning. Do not repeat your Week 10 cleaning here.

Add a function to `data.py` for each way your dashboard filters the data. Give each one type hints and a docstring (Module 1.5):

```python
def filter_by_region(df: pd.DataFrame, region: str) -> pd.DataFrame:
    """Return only the rows for one region."""
    return df[df["region"] == region]
```

Then import your functions at the top of `streamlit_app.py`:

```python
import streamlit as st

from data import filter_by_region, load_data

df = load_data()
```

Change the column name and function name to match your own dataset.

**Optional: test your data functions.** Because `data.py` does not import Streamlit, you can check its functions with pytest, as in Module 6.5. Install pytest locally with `pip install pytest`. You do not need to add it to `requirements.txt`, because the deployed app does not run tests.

```python
# test_data.py
from data import filter_by_region, load_data


def test_filter_by_region_keeps_only_that_region():
    df = load_data()
    east = filter_by_region(df, "East")
    assert set(east["region"]) == {"East"}
```

## Wire Filters to Output

Build the page in the order you sketched: title, sidebar filters, metrics, then charts. The core pattern is the one from Week 9.3 — a filter value selects rows, and everything below recomputes from the filtered data:

```python
st.title("...")

# Sidebar filter
choice = st.sidebar.selectbox("Region", df["region"].unique())
filtered = filter_by_region(df, choice)

# Metrics for the current selection
col1, col2 = st.columns(2)
col1.metric("Total sales", f"${filtered['sales'].sum():,}")
col2.metric("Average rating", round(filtered["rating"].mean(), 2))

# A chart of the filtered data
import plotly.express as px
fig = px.bar(filtered, x="category", y="sales")
st.plotly_chart(fig)
```

Remember the rerun model from Week 9: when the user changes the filter, the whole script reruns, `filtered` recomputes, and the metrics and chart update on their own. You do not write update logic.

## Label and Guide

A dashboard is used by someone who did not write it, so make it self-explanatory: a clear title, a sentence describing what the dashboard shows, and labeled charts. Run it locally with `streamlit run streamlit_app.py` and check that every filter changes the output as you expect.

---

## Stage Checklist

- [ ] Confirm `data/cleaned_data.csv` is in your project repository, and that `load_data()` reads it.
- [ ] Add a filter function to `data.py` for each filter your dashboard uses, with type hints and a docstring.
- [ ] Add the title and a one-sentence description.
- [ ] Add the sidebar filter(s) and compute the filtered DataFrame.
- [ ] Add the metrics and at least one chart, all driven by the filtered data.
- [ ] Run it locally and confirm the filters update the output.

---

## Self-Check

This module supports the **Dashboard and Interactivity** and **Dashboard Visualizations** categories of the [Phase 2 rubric](https://github.com/Code-the-Dream-School/python-for-data-analysis-v3/blob/main/resources/final_project_overview.md). Before moving on, confirm:

- [ ] The app reads my committed cleaned data.
- [ ] At least one filter drives the metrics and charts.
- [ ] There are at least three relevant, labeled visualizations across the dashboard.
- [ ] The app runs locally and the filters update the output.
