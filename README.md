# Pandas Data Wrangling - Cheat Sheet Notebook

A complete, runnable Jupyter notebook that covers every command from the **Pandas Data Wrangling Cheat Sheet**, with explanations, dummy data, and output tables for each operation.

---

## Files

| File | Description |
|---|---|
| `pandas_cheatsheet_explained.ipynb` | Main notebook - all pandas commands explained |
| `Pandas_Cheat_Sheet.pdf` | Original cheat sheet (source reference) |
| `Panda_Ex.ipynb` | Additional pandas exercises |

---

## What's Covered

### 1. Creating DataFrames
- From a dictionary of columns
- From a list of rows
- With a MultiIndex (hierarchical index)

### 2. Reshaping Data
| Command | Description |
|---|---|
| `pd.melt(df)` | Gather columns into rows (wide → long) |
| `df.pivot(columns=, values=)` | Spread rows into columns (long → wide) |
| `pd.concat([df1, df2])` | Append rows vertically |
| `pd.concat([df1, df2], axis=1)` | Append columns horizontally |
| `df.sort_values('col')` | Sort rows by column value |
| `df.rename(columns={old: new})` | Rename columns |
| `df.sort_index()` | Sort by row index |
| `df.reset_index()` | Reset index to 0, 1, 2... |
| `df.drop(columns=[...])` | Drop columns |

### 3. Subsetting Rows
| Command | Description |
|---|---|
| `df[df.col > val]` | Filter by condition |
| `df.drop_duplicates()` | Remove duplicate rows |
| `df.sample(frac=0.5)` | Random fraction of rows |
| `df.sample(n=10)` | Random n rows |
| `df.nlargest(n, 'col')` | Top n rows by column |
| `df.nsmallest(n, 'col')` | Bottom n rows by column |
| `df.head(n)` | First n rows |
| `df.tail(n)` | Last n rows |

### 4. Subsetting Columns
| Command | Description |
|---|---|
| `df[['col1', 'col2']]` | Select multiple columns |
| `df['col']` or `df.col` | Select single column |
| `df.filter(regex='regex')` | Columns matching a regex pattern |

### 5. Indexing (Rows and Columns)
| Command | Description |
|---|---|
| `df.iloc[10:20]` | Rows by integer position |
| `df.iloc[:, [1, 2, 5]]` | Columns by integer position |
| `df.loc[:, 'x2':'x4']` | Columns by label range |
| `df.loc[df.a > 10, ['a', 'c']]` | Rows + columns by label & condition |
| `df.iat[1, 2]` | Single value by integer position |
| `df.at[4, 'A']` | Single value by label |

### 6. Query
```python
df.query('Length > 7')
df.query('Length > 7 and Width < 8')
df.query('Name.str.startswith("abc")', engine="python")
```

### 7. Logic Operators
| Operator | Meaning |
|---|---|
| `<`, `>`, `==`, `!=` | Comparison |
| `<=`, `>=` | Less/greater or equal |
| `df.col.isin(values)` | Group membership |
| `pd.isnull(obj)` | Is NaN |
| `pd.notnull(obj)` | Is not NaN |
| `&`, `\|`, `~` | And, Or, Not |
| `df.any()`, `df.all()` | Any/all True |

### 8. Regex Patterns
| Pattern | Matches |
|---|---|
| `'\.'` | Strings containing a literal period |
| `'Length$'` | Strings ending with "Length" |
| `'^Sepal'` | Strings beginning with "Sepal" |
| `'^x[1-5]$'` | Starts with "x", ends with 1–5 |
| `'^(?!Species$).*'` | Everything except "Species" |

### 9. Summarize Data
| Command | Description |
|---|---|
| `df['col'].value_counts()` | Count rows per unique value |
| `len(df)` | Number of rows |
| `df.shape` | (rows, columns) tuple |
| `df['col'].nunique()` | Number of distinct values |
| `df.describe()` | Descriptive statistics |
| `.sum()` `.count()` `.mean()` `.median()` | Aggregates |
| `.min()` `.max()` `.var()` `.std()` | More aggregates |
| `.quantile([0.25, 0.75])` | Percentiles |
| `.apply(function)` | Apply any function |

### 10. Making New Columns
| Command | Description |
|---|---|
| `df.assign(col=lambda df: ...)` | Add column (chainable) |
| `df['col'] = ...` | Add column in-place |
| `pd.qcut(df.col, n)` | Bin into n equal-frequency buckets |

### 11. Vector Functions
| Command | Description |
|---|---|
| `shift(1)` / `shift(-1)` | Lag / lead values |
| `rank(method='dense')` | Ranks with no gaps |
| `rank(method='min')` | Ties get minimum rank |
| `rank(pct=True)` | Ranks rescaled to [0, 1] |
| `rank(method='first')` | Ties go to first value |
| `cumsum()` | Cumulative sum |
| `cummax()` / `cummin()` | Cumulative max / min |
| `cumprod()` | Cumulative product |
| `clip(lower, upper)` | Trim values to range |
| `abs()` | Absolute value |

### 12. Group Data
```python
df.groupby(by='col')           # group by column value
df.groupby(level='ind')        # group by index level
grouped.size()                 # rows per group
grouped.agg(function)          # aggregate each group
```

### 13. Combine Data Sets (Joins)
| Command | Description |
|---|---|
| `pd.merge(a, b, how='left', on='col')` | Left join |
| `pd.merge(a, b, how='right', on='col')` | Right join |
| `pd.merge(a, b, how='inner', on='col')` | Inner join |
| `pd.merge(a, b, how='outer', on='col')` | Outer join |
| `a[a.col.isin(b.col)]` | Semi-join (keep matches) |
| `a[~a.col.isin(b.col)]` | Anti-join (keep non-matches) |
| `pd.merge(a, b)` | Intersection |
| `pd.merge(a, b, how='outer')` | Union |

### 14. Handling Missing Data
```python
df.dropna()          # drop rows with any NaN
df.fillna(value)     # replace all NaN with value
```

### 15. Windows
```python
df.expanding()       # cumulative (ever-growing) window
df.rolling(n)        # fixed-size sliding window of n rows
```

### 16. Method Chaining
```python
result = (
    df
    .query('Price > 30000')
    .sort_values('mpg', ascending=False)
    .rename(columns={'mpg': 'FuelEfficiency'})
    .reset_index(drop=True)
)
```

### 17. Plotting
```python
df.plot.hist()                      # histogram for each column
df.plot.scatter(x='col1', y='col2') # scatter plot
```

---

## Dummy Dataset Used

The notebook uses a **Car dataset** with 10 rows and 9 columns:

| Column | Type | Description |
|---|---|---|
| Name | str | Car brand (Toyota, Honda, Ford...) |
| Type | str | Category (Sedan, SUV, Truck, EV) |
| mpg | int | Miles per gallon (fuel efficiency) |
| Length | float | Car length in meters |
| Width | float | Car width in meters |
| Height | float | Car height in meters |
| Depth | float | Car depth in meters |
| Price | int | Price in USD |
| Year | int | Model year |

---

## Requirements

```
pip install pandas numpy matplotlib jupyter
```

## Run

```
jupyter notebook pandas_cheatsheet_explained.ipynb
```

---

> **Source:** [Pandas Data Wrangling Cheat Sheet](http://pandas.pydata.org) - originally written by Irv Lustig, Princeton Consultants.
