# 🐍 Python for Complete Beginners — Reading the Health Data Notebook
## Part 3 of 3: Synthetic Data Detection, PCA, and Subgroup Analysis

> **What you need from Parts 1 & 2:**
> - `df` = the full 2,111-row dataset
> - `CAT_COLORS`, `TARGET_ORDER` = color and order helpers
> - `df['BMI']` = the BMI column we calculated in Part 2
>
> This part covers the most intellectually interesting sections of the notebook.

---

## 🕵️ Section 7 — Detecting Synthetic Data

This section asks: did the creators of this dataset use SMOTE (a synthetic data generation technique) to artificially add fake people? If so, it leaves fingerprints we can detect.

### Test 1 — Integer Clustering

```python
for col in ['FCVC','NCP','CH2O','FAF','TUE']:
    ints = df[col].apply(lambda x: x == round(x)).mean() * 100
    print(f"  {col:<6}  {ints:.1f}% of values are integers")
```

Let's unpack `df[col].apply(lambda x: x == round(x))`:

**What is `lambda`?**

A `lambda` is a tiny, one-line function with no name. Instead of:

```python
def is_integer(x):
    return x == round(x)
```

You write:
```python
lambda x: x == round(x)
```

Same thing, just shorter. Read it as: "a function that takes `x` and returns whether `x` equals `x` rounded to the nearest integer."

- `round(x)` → round a number to the nearest whole number. `round(2.0)` = 2. `round(2.7)` = 3.
- `x == round(x)` → True if x is already an integer (like 2.0), False if not (like 2.7)

**`.apply(function)`** → runs a function on every single value in a column. Like applying a stamp to each row.

Result: a column of True/False — True where the value is an integer.

Then:
- `.mean()` → average of True/False column. Since True=1, False=0, the mean = fraction that are True.
- `* 100` → convert to percentage.

So: "What % of values in this column are exact integers?"

If the answer is 40-60%, that's normal (some real survey answers land on whole numbers).  
If the answer is 80-95%, that's suspicious — SMOTE interpolates between real data points and often lands near round numbers.

---

### Test 2 — Duplicate Rows

```python
dupes = df.duplicated().sum()
print(f"TEST 2 — Exact duplicate rows: {dupes}")
```

- `df.duplicated()` → returns True for every row that is an exact copy of a previous row
- `.sum()` → count the Trues

If `dupes = 0`, there are no exact duplicates. SMOTE doesn't usually create exact copies — it creates *interpolated* points between real ones. So zero duplicates doesn't rule out synthetic data.

---

### Test 3 — Class Size Check

```python
for cat in TARGET_ORDER:
    n = (df['NObeyesdad']==cat).sum()
    print(f"  {cat:<28} n={n}")
```

- `df['NObeyesdad']==cat` → True/False: "is this row equal to the current category?"
- `.sum()` → count Trues = number of people in this category

If SMOTE was used to balance classes, all categories should have roughly equal n. Real-world obesity data would have many more people in the overweight/obese categories (due to global obesity trends) and fewer in the underweight category.

Suspiciously balanced class sizes → strong evidence of synthetic padding.

---

## 📈 Fig 10 — KDE Plots (Kernel Density Estimation)

### What is a KDE?

A histogram divides data into fixed bins and counts. A **KDE** is a *smooth* version — it estimates the continuous probability curve.

Imagine pressing your finger down at each data point and creating a little hill. KDE adds all those hills together into one smooth curve.

```python
fig, axes = plt.subplots(2, 4, figsize=(16, 7))
axes = axes.flat
```

2 rows × 4 columns = 8 subplot slots. We only have 7 categories, so the 8th will be hidden.

Note: `axes = axes.flat` **reassigns** `axes` — from a 2D grid to a flat list. Now `axes[0]` through `axes[7]`.

```python
for ax, cat in zip(axes, TARGET_ORDER):
    sub = df[df['NObeyesdad']==cat]['Weight']
    ax.hist(sub, bins=25, color=CAT_COLORS[cat], alpha=0.5, density=True, edgecolor='white')
    sub.plot.kde(ax=ax, color=CAT_COLORS[cat], linewidth=2)
```

- `sub = df[df['NObeyesdad']==cat]['Weight']` → filter to this category, then grab just the Weight column. One step further than usual — we chain two selections.
- `density=True` in `ax.hist(...)` → **normalize** the histogram so its total area = 1 (converts bar heights from counts to density). This makes the histogram comparable with the KDE curve (which also has area = 1).
- `sub.plot.kde(ax=ax, ...)` → draw the KDE curve for this same data, on the same plot area.

Overlaying histogram + KDE on the same axis lets you see:
1. The actual bar distribution (histogram)
2. A smooth estimate of the underlying distribution (KDE)

If they match cleanly and the KDE is too perfectly bell-shaped → synthetic data signature.

```python
for ax in list(axes)[len(TARGET_ORDER):]:
    ax.set_visible(False)
```

`list(axes)[7:]` → all axes from index 7 onwards (just the 8th one).

`.set_visible(False)` → hide it. The figure still has 8 slots, but the empty one is invisible.

---

## 📊 Fig 11 — Age Distribution with Normal Curve Overlay

```python
mu, std = df['Age'].mean(), df['Age'].std()
```

- `df['Age'].mean()` → arithmetic average of all ages
- `df['Age'].std()` → standard deviation — measures how spread out ages are. Small std = clustered near the mean; large std = spread widely.
- We unpack both into two variables at once: `mu, std = value1, value2`

`mu` is the Greek letter μ — the standard symbol for mean. `std` = standard deviation (σ in math).

```python
x = np.linspace(df['Age'].min(), df['Age'].max(), 200)
```

`np.linspace(start, stop, n)` → generates `n` evenly spaced numbers from `start` to `stop`.

Here: 200 evenly spaced age values from the youngest to the oldest person. These become the x-axis points for drawing a smooth curve.

```python
ax.plot(x, stats.norm.pdf(x, mu, std)*len(df)*2.5, 'r--', lw=2, label=f'Normal(μ={mu:.1f}, σ={std:.1f})')
```

- `stats.norm.pdf(x, mu, std)` → calculate the **normal distribution** (bell curve) at each point in `x`, using our data's mean and standard deviation.
  - `pdf` = Probability Density Function — the y-height of the bell curve at each x value
  - This gives very small numbers (fractions), because a true probability curve has area = 1

- `* len(df) * 2.5` → scale the curve up to match the histogram's y-axis counts. This is a rough visual scaling — the exact factor doesn't matter, we just want the curve to be comparable in height.

- `'r--'` → shorthand for `color='red', linestyle='dashed'`. In matplotlib, you can combine these into one string.
- `lw=2` → line width = 2 pixels
- `label=f'Normal(...)'` → text for the legend entry

```python
stat, p = stats.normaltest(df['Age'])
```

`stats.normaltest()` runs a formal statistical test asking: "Is this data normally distributed (bell-shaped)?"

It returns two numbers:
- `stat` = the test statistic (how far from normal)
- `p` = the p-value

**What is a p-value?**  
The p-value is a probability — how likely are you to see data THIS non-normal by pure random chance if the data were actually normal?

- Small p (< 0.05) → "Very unlikely to be normal. We reject the idea that it's normally distributed."
- Large p (≥ 0.05) → "Could plausibly be normal."

In our dataset, Age has a very small p-value → confirms it's NOT normally distributed.

---

## 🔭 Fig 12 — PCA (Principal Component Analysis)

### What IS PCA?

Imagine our dataset has 16 columns (variables). Humans can only visualize 2 or 3 dimensions at once.

PCA is a mathematical technique that takes all 16 dimensions and *compresses* them into just 2, while preserving as much of the original variation (differences between people) as possible.

Think of it like: if you had a 3D sculpture and needed to make a 2D shadow of it, you'd angle the light to make the most informative shadow — one that preserves shape, not one that collapses everything flat.

### Step 1 — Encoding Categoricals

```python
df_enc = df.copy()
le = LabelEncoder()
for col in df_enc.select_dtypes(include='object'):
    df_enc[col] = le.fit_transform(df_enc[col])
```

**PCA requires numbers.** Text columns (Gender, CAEC, etc.) must be converted to numbers first.

- `df.copy()` → create a **complete copy** of the DataFrame. This is important — we don't want to modify the original `df`. Changes to `df_enc` won't affect `df`.

- `LabelEncoder()` → a tool that assigns a number to each unique text value.
  - E.g., `['Female', 'Male', 'Female']` → `[0, 1, 0]`
  - It remembers the mapping (Female=0, Male=1) internally.

- `df_enc.select_dtypes(include='object')` → returns only the columns whose data type is 'object' (= text/string columns in pandas)

- `le.fit_transform(df_enc[col])`:
  - `fit` → look at the column, learn all unique values and assign numbers
  - `transform` → apply that mapping to convert values
  - `fit_transform` = do both at once

- The `for` loop does this for every text column, replacing it with numbers in `df_enc`.

### Step 2 — Scaling

```python
from sklearn.preprocessing import StandardScaler
X = StandardScaler().fit_transform(df_enc[features])
```

**Why scale?**

Weight is in the range 30–170 kg. Height is in 1.4–2.0 m. Age is 14–61 years.

If you run PCA without scaling, Weight will dominate simply because its numbers are bigger. Scaling converts every column to the same scale:
- **Mean = 0**, **Standard deviation = 1** for every column

This is called **standardization** or **Z-score normalization**.

Formula: `scaled_value = (original_value - mean) / std`

`StandardScaler().fit_transform(...)` does this for all columns at once.

```python
features = [c for c in df_enc.columns if c not in ['NObeyesdad']]
```

Build a list of all column names EXCEPT the target column (we don't use the outcome to compute PCA — that would be cheating; we use it only for coloring the dots).

### Step 3 — Running PCA

```python
pca = PCA(n_components=2, random_state=42)
X_pca = pca.fit_transform(X)
```

- `PCA(n_components=2)` → create a PCA object that will compress to 2 dimensions
- `random_state=42` → sets a random seed for reproducibility. PCA has some random elements; fixing the seed means the same result every run. The number 42 is a convention (from *The Hitchhiker's Guide to the Galaxy*).
- `.fit_transform(X)` → PCA learns the mathematical transformation from `X`, then applies it. Result: a new matrix with the same rows (people) but only 2 columns (the two compressed dimensions).

### Step 4 — Plotting PCA

```python
for cat in TARGET_ORDER:
    mask = df['NObeyesdad'] == cat
    ax.scatter(X_pca[mask, 0], X_pca[mask, 1],
               c=CAT_COLORS[cat], label=cat.replace('_',' '),
               alpha=0.45, s=18, edgecolors='none')
```

- `mask = df['NObeyesdad'] == cat` → True/False array: which rows belong to this category?
- `X_pca[mask, 0]` → select rows where mask=True, then column 0 (first PCA dimension). This is **numpy boolean indexing**.
- `X_pca[mask, 1]` → same but column 1 (second PCA dimension)
- `c=CAT_COLORS[cat]` → color. Note: scatter uses `c` (not `color`) for this purpose.
- `edgecolors='none'` → no border around each dot (cleaner look with many overlapping points)

```python
ax.set_xlabel(f'PC1 ({pca.explained_variance_ratio_[0]*100:.1f}% var)')
```

`pca.explained_variance_ratio_` → a list with 2 values: how much of the total variation is captured by each component.

- `[0]` = PC1's fraction (e.g., 0.32 = 32%)
- `* 100` = convert to percentage
- `.1f` = 1 decimal place

This number tells you how "informative" each axis is. If PC1 captures 32% and PC2 captures 15%, together they represent 47% of the total dataset variation — in just 2 dimensions out of 16.

---

## 📊 Fig 13 — PCA Loadings

```python
loadings = pd.Series(pca.components_[0], index=features).abs().sort_values(ascending=False)
```

`pca.components_[0]` → the mathematical "recipe" for PC1. A list of 16 numbers (one per feature) that says how much each original variable contributed to PC1.

- Positive loading → this variable pulls PC1 in one direction
- Negative loading → pulls in the opposite direction
- Large absolute value → this variable strongly influences PC1

**Step by step:**
- `pd.Series(pca.components_[0], index=features)` → put the 16 loading numbers into a labeled Series (like a column, with variable names as labels)
- `.abs()` → take the absolute value of each loading (we care about SIZE of contribution, not direction)
- `.sort_values(ascending=False)` → sort from largest to smallest loading

Then we plot this as a bar chart to see which variables drive the PCA axis most.

---

## 👫 Fig 14 — Subgroup Analysis (FAF by Gender)

```python
for ax, gender in zip(axes, ['Male', 'Female']):
    sub = df[df['Gender'] == gender]
    means = sub.groupby('NObeyesdad')['FAF'].mean().reindex(TARGET_ORDER)
    stds  = sub.groupby('NObeyesdad')['FAF'].std().reindex(TARGET_ORDER)
```

For each gender, we:
1. Filter the data to just that gender: `sub = df[df['Gender'] == gender]`
2. Group by obesity category: `sub.groupby('NObeyesdad')`
3. Calculate mean FAF per category: `['FAF'].mean()`
4. Calculate standard deviation per category: `['FAF'].std()`
5. Reorder to match TARGET_ORDER: `.reindex(TARGET_ORDER)`

Standard deviation here tells us how spread out the FAF values are within each group — it becomes the **error bar** size.

```python
    ax.bar(range(len(TARGET_ORDER)), means.values,
           yerr=stds.values, capsize=4,
           color=[CAT_COLORS[c] for c in TARGET_ORDER], edgecolor='white', alpha=0.85)
```

- `range(len(TARGET_ORDER))` = `range(7)` = 0, 1, 2, 3, 4, 5, 6 — bar positions on x-axis
- `means.values` → the bar heights
- `yerr=stds.values` → error bars (vertical lines on top of each bar showing spread)
- `capsize=4` → the little horizontal caps on the error bars (4 pixels wide)

```python
    ax.set_xticks(range(len(TARGET_ORDER)))
    ax.set_xticklabels([c.replace('_',' ') for c in TARGET_ORDER], rotation=30, ha='right', fontsize=8)
```

Standard pattern we've seen before:
1. Set tick positions at 0–6
2. Set tick labels to cleaned category names (spaces instead of underscores, rotated, small font)

---

## 🧩 Grand Concept Reference — Everything in One Place

| Python Concept | Symbol/Syntax | What it means |
|---|---|---|
| Variable | `x = 5` | Store a value with a name |
| String | `"hello"` | Text in quotes |
| Integer | `42` | Whole number |
| Float | `3.14` | Decimal number |
| Boolean | `True` / `False` | Yes or No |
| List | `[1, 2, 3]` | Ordered collection, changeable |
| Tuple | `(1, 2)` | Ordered collection, fixed |
| Dictionary | `{'a': 1}` | Lookup table (key → value) |
| Function call | `foo(x, y)` | Ask `foo` to do its job with inputs x and y |
| Method call | `df.mean()` | Ask the object `df` to use its built-in `mean` skill |
| Import | `import pandas as pd` | Bring in a library with a nickname |
| For loop | `for x in items:` | Repeat the block for each item |
| List comprehension | `[f(x) for x in items]` | Build a list by looping, in one line |
| Boolean indexing | `df[df['col'] > 5]` | Filter rows where condition is True |
| Chaining | `df['col'].mean().round(2)` | Call methods one after another |
| Lambda | `lambda x: x * 2` | Tiny one-line function |
| f-string | `f"value is {x}"` | String with variable filled in |
| Unpacking | `a, b = (1, 2)` | Assign multiple values at once |
| `enumerate` | `for i, v in enumerate(list)` | Loop with index AND value |
| `zip` | `for a, b in zip(list1, list2)` | Loop over two lists in parallel |

---

## 📚 The Data Journey — What Actually Happened to Your Data

Here is the full story of your data, from file to insight:

```
data.csv (raw file on disk)
    │
    ▼ pd.read_csv()
DataFrame df (2111 rows × 17 columns, in RAM)
    │
    ├─ df['column']           → select one column (Series)
    ├─ df[mask]               → select rows matching condition
    ├─ df.groupby(col).mean() → aggregate by group
    ├─ df.copy()              → safe duplicate for modification
    │
    ▼ plotting
matplotlib/seaborn renders visual from the numbers
    │
    ▼ plt.savefig()
PNG file on disk
```

The DataFrame never changes on disk — it only lives in memory (RAM) while Python is running. Every transformation creates a new view or copy. Your CSV file is always intact.

---

## 🎓 What You Can Now Read

After all three parts, you can now understand:

- Why we `import` libraries and what each one does
- How a DataFrame works (rows = people, columns = variables)
- How to select, filter, and aggregate data
- What every matplotlib argument means in a plot call
- Why we use color palettes and how they're built with `zip` + `dict`
- What boxplots, violin plots, histograms, scatter plots, heatmaps, and bar charts actually represent
- How PCA compresses many dimensions to 2
- What standard scaling is and why it matters
- How lambda functions and list comprehensions work
- How to detect synthetic data fingerprints

---

## 🚀 What to Try Next

If you want to keep learning Python, here is a suggested path:

1. **Python basics** — variables, loops, functions: [python.org/about/gettingstarted](https://www.python.org/about/gettingstarted/)
2. **Pandas** — the library that manages our data table: [pandas.pydata.org/docs/getting_started](https://pandas.pydata.org/docs/getting_started/)
3. **Matplotlib** — graphing: [matplotlib.org/stable/tutorials](https://matplotlib.org/stable/tutorials/)
4. **Kaggle Learn** — free interactive courses with actual datasets: [kaggle.com/learn](https://www.kaggle.com/learn)
5. **This exact notebook** — try changing one thing at a time. Change `bins=40` to `bins=10`. Change a color. Add a new column. Breaking things and fixing them is the fastest way to learn.

---

*End of the three-part guide.*  
*Every line of the notebook is now explained. Nothing was skipped.*
