# 🐍 Python for Complete Beginners — Reading the Health Data Notebook
## Part 1 of 3: Setup, Libraries, and Loading Your Data

> **Who is this for?**
> You. Someone who has never written a line of Python but wants to *genuinely understand* what every line in the notebook does — not just what the output looks like, but *why* it was written that way.
>
> We will go line by line. No shortcuts. No assumed knowledge.

---

## 🧠 Before We Touch Code — What Even Is Python?

Imagine you have a huge filing cabinet with 2,111 folders, one per person. Each folder contains 17 pieces of paper with information — height, weight, eating habits, etc.

**Python is your assistant.** You speak to it in plain-ish English, and it goes into that filing cabinet, does math, sorts things, draws graphs, and reports back.

A **Jupyter Notebook** (the `.ipynb` file) is like a notepad where you write instructions to your assistant in small blocks called **cells**, and the assistant's reply appears right below each block.

---

## 📦 Cell 0: Imports — "Hiring Your Specialist Team"

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches
import seaborn as sns
from scipy import stats
from sklearn.preprocessing import LabelEncoder
from sklearn.decomposition import PCA
from sklearn.manifold import TSNE
import warnings
warnings.filterwarnings('ignore')
```

### What is `import`?

Python alone is like a bare kitchen — just the stove and sink. **Libraries** are like bringing in specialist chefs with their own tools. `import` means "bring this chef into my kitchen."

Each library has a specific job:

| Line | Library | Real-world analogy |
|---|---|---|
| `import numpy as np` | NumPy | A calculator that works on entire lists at once |
| `import pandas as pd` | Pandas | An Excel-like table manager |
| `import matplotlib.pyplot as plt` | Matplotlib | A graph-drawing artist |
| `import matplotlib.patches as mpatches` | Matplotlib (patches) | That same artist's toolkit for drawing colored boxes/shapes |
| `import seaborn as sns` | Seaborn | A fancier graph artist who knows statistics |
| `from scipy import stats` | SciPy | A statistician who runs formal math tests |
| `from sklearn.preprocessing import LabelEncoder` | Scikit-learn | Converts words ("Male"/"Female") into numbers |
| `from sklearn.decomposition import PCA` | Scikit-learn | Compresses many columns into 2 for visualizing |
| `from sklearn.manifold import TSNE` | Scikit-learn | Another compression technique (imported but not used here) |
| `import warnings` | Built-in | The "mute button" for annoying system messages |

### What does `as np` mean?

It's a **nickname**. Instead of writing `numpy.array(...)` every time, you say `np.array(...)`. Shorter, same thing. Just like calling your friend "Mike" instead of "Michael."

- `numpy` → `np`
- `pandas` → `pd`
- `matplotlib.pyplot` → `plt`
- `seaborn` → `sns`

### What is `from X import Y`?

Instead of hiring the whole team, you only hire one specific person from it.

```python
from scipy import stats
```
→ "From the SciPy company, I only need the stats department."

### `warnings.filterwarnings('ignore')`

Python sometimes prints yellow warning messages like "hey, this function will change in a future version." They're not errors — nothing breaks. This line tells Python: **"I know, just be quiet."**

---

## 🎨 Aesthetics Block — "Decorating the Office Before Work Starts"

```python
plt.rcParams.update({
    'figure.dpi': 130,
    'axes.spines.top': False,
    'axes.spines.right': False,
    'axes.titlesize': 13,
    'axes.labelsize': 11,
    'font.family': 'DejaVu Sans',
})
```

`plt.rcParams` is matplotlib's **settings dictionary** — like the preferences panel of a design app.

`rcParams.update({...})` means "update multiple settings at once." The `{...}` is a **dictionary** — a list of `'setting name': value` pairs.

| Setting | What it does |
|---|---|
| `'figure.dpi': 130` | DPI = dots per inch. Higher = sharper image. 130 makes graphs crisper than the default 72. |
| `'axes.spines.top': False` | Removes the top border line from every graph. Cleaner look. |
| `'axes.spines.right': False` | Removes the right border line too. |
| `'axes.titlesize': 13` | Graph title font size = 13 points. |
| `'axes.labelsize': 11` | Axis label font size = 11 points. |
| `'font.family': 'DejaVu Sans'` | Use this specific font on all text in graphs. |

Think of it like setting up a Word document template before writing. You do it once, and all graphs automatically look consistent.

---

## 🎨 Colors — "Assigning Team Jerseys"

```python
PALETTE = ['#264653','#2a9d8f','#e9c46a','#f4a261','#e76f51','#a8dadc','#457b9d']
```

`#264653` is a **hex color code** — a 6-character code that represents a specific color. Like paint codes at a hardware store.

- `#264653` = dark teal (for Insufficient Weight)
- `#2a9d8f` = teal-green (Normal Weight)
- `#e9c46a` = yellow (Overweight Level I)
- `#f4a261` = orange (Overweight Level II)
- `#e76f51` = coral-red (Obesity Type I)
- `#a8dadc` = light blue (Obesity Type II)
- `#457b9d` = steel blue (Obesity Type III)

A **list** in Python uses square brackets `[...]` with items separated by commas. Here, 7 colors for 7 categories.

```python
TARGET_ORDER = ['Insufficient_Weight','Normal_Weight','Overweight_Level_I',
                'Overweight_Level_II','Obesity_Type_I','Obesity_Type_II','Obesity_Type_III']
```

This list defines the **correct order** of obesity categories from lightest to heaviest. Python doesn't automatically know that "Obesity Type III" is worse than "Normal Weight" — you have to tell it.

```python
CAT_COLORS = dict(zip(TARGET_ORDER, PALETTE))
```

This is the most interesting line here. Let's unpack it step by step.

**Step 1 — `zip(TARGET_ORDER, PALETTE)`**

`zip` pairs two lists together like a zipper:

```
TARGET_ORDER[0]  ←→  PALETTE[0]
'Insufficient_Weight'  ←→  '#264653'

TARGET_ORDER[1]  ←→  PALETTE[1]
'Normal_Weight'  ←→  '#2a9d8f'

... and so on for all 7
```

**Step 2 — `dict(...)`**

`dict` converts those pairs into a **dictionary** — a lookup table where you ask "what's the color for X?" and it tells you instantly.

Result:
```python
CAT_COLORS = {
    'Insufficient_Weight': '#264653',
    'Normal_Weight':        '#2a9d8f',
    'Overweight_Level_I':   '#e9c46a',
    'Overweight_Level_II':  '#f4a261',
    'Obesity_Type_I':       '#e76f51',
    'Obesity_Type_II':      '#a8dadc',
    'Obesity_Type_III':     '#457b9d',
}
```

Now whenever the code needs the color for "Normal_Weight", it just asks `CAT_COLORS['Normal_Weight']` and gets `'#2a9d8f'`.

---

## 📂 Loading the Data — "Opening the Filing Cabinet"

```python
df = pd.read_csv('/mnt/user-data/uploads/data.csv')
```

`pd.read_csv(...)` means: "Pandas, please read this CSV file and give me a table."

A **CSV** (Comma-Separated Values) file looks like this in raw form:
```
Gender,Age,Height,Weight,...
Female,21.0,1.62,64.0,...
Male,23.0,1.80,88.0,...
```

Pandas reads it and turns it into a **DataFrame** — a proper table with rows and columns, like a spreadsheet in Python.

`df` is the **variable name** we give that table. We could call it anything (`data`, `table`, `my_data`), but `df` is the standard shorthand in data science because it stands for **DataFrame**.

From this point on, every time you see `df`, remember: **it is the entire 2,111-row dataset.**

---

## 📋 Making the Target Column Ordered

```python
df['NObeyesdad'] = pd.Categorical(df['NObeyesdad'], categories=TARGET_ORDER, ordered=True)
```

Let's break this into pieces.

**`df['NObeyesdad']`**

Square brackets on a DataFrame select a **column** by name. Like saying "give me the 'obesity category' column from the table."

**`pd.Categorical(..., categories=TARGET_ORDER, ordered=True)`**

By default, Python treats text labels as completely equal — it doesn't know "Obesity_Type_III" is "more" than "Normal_Weight." 

`pd.Categorical` with `ordered=True` tells Python: "These are categories that have a specific ranking order — treat them like small → medium → large, not just random labels."

This matters for:
- Sorting (graphs appear in correct order)
- Comparisons (`Obesity_Type_I > Normal_Weight` = True)

**The full line** reads: "Take the 'NObeyesdad' column, convert it to an ordered category using TARGET_ORDER as the rank, and put it back into the DataFrame."

---

## 🔍 First Look at the Data

```python
print(f"Shape: {df.shape}")
df.head()
```

### `df.shape`

`.shape` is a **property** — a built-in fact about the DataFrame, like asking it "what are your dimensions?"

It returns a pair: `(rows, columns)` → `(2111, 17)` means 2,111 people × 17 columns of info per person.

### `print(f"Shape: {df.shape}")`

`print(...)` displays something on screen.

The `f` before the quote marks makes it an **f-string** (formatted string). It lets you mix text and variable values:

```python
f"Shape: {df.shape}"
# → "Shape: (2111, 17)"
```

The `{df.shape}` inside the curly braces gets replaced with the actual value. It's like a fill-in-the-blank sentence: `"Shape: ___"` where `___` = whatever `df.shape` is.

### `df.head()`

`.head()` shows the **first 5 rows** of the table. In a notebook, it displays as a pretty HTML table automatically.

You can also do `df.head(10)` to see the first 10. The default (no number) = 5.

---

## 🗂️ Variable Dictionary — Annotating What Each Column Means

```python
var_info = {
    'Gender':   ('Categorical', 'Biological'),
    'Age':      ('Numerical',   'Biological'),
    ...
}
```

This is a **dictionary** — same structure as `CAT_COLORS`, but here the values are **tuples** (pairs in round brackets).

```python
'Gender': ('Categorical', 'Biological')
#  key       value = a tuple with 2 items
```

A **tuple** `(a, b)` is like a list `[a, b]` but it cannot be changed after creation. Good for storing fixed facts.

```python
vdf = pd.DataFrame(var_info, index=['Type','Dimension']).T.reset_index()
```

This is a chain of 3 operations. Let's read it left to right:

**Step 1 — `pd.DataFrame(var_info, index=['Type','Dimension'])`**

Converts the dictionary into a DataFrame. The `index` gives names to the *rows* of that table. Result:

```
                    Gender    Age    Height  ...
Type            Categorical  Numerical  Numerical  ...
Dimension        Biological  Biological  Biological  ...
```

**Step 2 — `.T`**

`.T` means **transpose** — flip rows and columns. Rows become columns, columns become rows. Now variables are rows instead of columns.

```
           Type        Dimension
Gender     Categorical  Biological
Age        Numerical    Biological
...
```

**Step 3 — `.reset_index()`**

After transposing, the row labels (Gender, Age, etc.) are stuck as the "index" (row numbers), not a real column. `reset_index()` moves them into a proper column.

```python
vdf.columns = ['Variable','Type','Dimension']
```

Renames the columns to meaningful names. `.columns` is a list of column names. Assigning to it replaces all column names at once.

```python
print(vdf.to_string(index=False))
```

`.to_string()` converts the DataFrame to plain text for printing.

`index=False` means "don't print the row numbers (0, 1, 2...) on the left side" — cleaner output.

---

## 📊 Quick Data Overview

```python
summary = pd.DataFrame({
    'dtype':    df.dtypes,
    'n_unique': df.nunique(),
    'missing':  df.isnull().sum(),
    'sample':   df.iloc[0],
})
```

This builds a summary table from 4 different "facts" about the data:

| What | Method | What it returns |
|---|---|---|
| `df.dtypes` | Data types | Is each column text or number? |
| `df.nunique()` | Number of unique values | How many distinct values does each column have? |
| `df.isnull().sum()` | Missing count | How many blank cells per column? |
| `df.iloc[0]` | First row | Sample value from row 0 for each column |

### `df.isnull().sum()` — two methods chained

- `df.isnull()` → returns a table of True/False — True where a cell is empty (null), False where it has data
- `.sum()` → counts the Trues per column (True = 1, False = 0 in math)

So this is "count how many blanks per column."

### `df.iloc[0]`

`iloc` means **integer location** — select by row number. Row 0 = the very first row (Python starts counting at 0, not 1).

### `pd.DataFrame({...})`

When you pass a dictionary to `pd.DataFrame`, where each key is a column name and each value is a series of data, it builds a table. Here each of the 4 methods returns one column's worth of data.

---

## 📌 Summary of Part 1

| Concept | What you learned |
|---|---|
| `import X as y` | Bringing in a library with a nickname |
| `plt.rcParams` | Global graph settings |
| Lists `[...]` | Ordered collection of items |
| Dictionaries `{key: value}` | Lookup table — ask a question, get an answer |
| `zip()` | Pairs two lists together |
| `dict()` | Converts pairs into a lookup table |
| `df = pd.read_csv(...)` | Load a CSV file into a DataFrame |
| `df['column']` | Select one column from a table |
| `pd.Categorical(..., ordered=True)` | Tell Python about ranking order |
| `df.shape` | Dimensions of the table |
| `f"text {variable}"` | Fill-in-the-blank strings |
| `df.head()` | Show first 5 rows |
| `.T` | Flip a table's rows and columns |
| `df.isnull().sum()` | Count missing values per column |
| `df.iloc[0]` | Get row by number (0-indexed) |

---

> ➡️ **Continue to Part 2** — where we learn how to draw boxplots, violin plots, and histograms, and understand what every single line of the plotting code does.
