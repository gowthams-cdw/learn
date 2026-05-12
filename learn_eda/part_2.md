# 🐍 Python for Complete Beginners — Reading the Health Data Notebook
## Part 2 of 3: Graphs, Plots, and Making Data Visual

> **What you need from Part 1:**
> - `df` = the full dataset (2,111 rows, 17 columns)
> - `TARGET_ORDER` = the 7 obesity categories in ranked order
> - `CAT_COLORS` = a dictionary mapping each category to a color code
>
> Everything in this part builds graphs. We will go through every single line.

---

## 🧱 Before Any Graph — Understanding `fig` and `ax`

Every graph in matplotlib is built on two objects. You MUST understand these before reading any plot code:

```
fig  =  the entire canvas / the paper you're drawing on
ax   =  one individual plot area on that canvas
```

Think of it like a poster board (`fig`) with one or more framed pictures on it (`ax`). You can have 1 frame or 12 frames — they all live on the same board.

```python
fig, ax = plt.subplots()           # 1 plot
fig, axes = plt.subplots(1, 2)     # 1 row, 2 side-by-side plots
fig, axes = plt.subplots(2, 2)     # 2×2 grid = 4 plots
```

When there are multiple axes, they come back as a **2D array** (grid). `.flat` or `.flatten()` turns that grid into a simple flat list so you can loop through them easily.

---

## 📊 Fig 1 — Class Distribution (Bar Chart + Pie Chart)

```python
fig, axes = plt.subplots(1, 2, figsize=(14, 4))
```

- `plt.subplots(1, 2, ...)` → 1 row, 2 columns = two side-by-side plots
- `figsize=(14, 4)` → the whole canvas is 14 inches wide, 4 inches tall
- `fig` = the canvas; `axes` = a list of 2 plot areas: `axes[0]` (left), `axes[1]` (right)

---

### Left plot — Horizontal Bar Chart

```python
counts = df['NObeyesdad'].value_counts().reindex(TARGET_ORDER)
```

Let's read this **left to right** (always do this with chained methods):

1. `df['NObeyesdad']` → grab just the obesity category column
2. `.value_counts()` → count how many people are in each category. Result:
   ```
   Obesity_Type_I        351
   Obesity_Type_III      324
   ...
   ```
   But it sorts by count (highest first) — not in our ORDER.
3. `.reindex(TARGET_ORDER)` → reorder the result to match `TARGET_ORDER` (lightest to heaviest). Now the rows are in the right sequence.

```python
axes[0].barh(TARGET_ORDER, counts.values,
             color=[CAT_COLORS[c] for c in TARGET_ORDER], edgecolor='white')
```

- `axes[0]` → draw on the left plot
- `.barh(...)` → horizontal bar chart (`barh` = bar horizontal)
- First argument `TARGET_ORDER` → the labels on the Y axis (category names)
- Second argument `counts.values` → the lengths of the bars (the numbers)
- `color=[CAT_COLORS[c] for c in TARGET_ORDER]` → one color per bar

### 🔑 List Comprehension — the most important Python shortcut

```python
[CAT_COLORS[c] for c in TARGET_ORDER]
```

This is a **list comprehension** — a compact way to build a list by looping. It reads like English:

> "Give me `CAT_COLORS[c]` for every `c` in `TARGET_ORDER`"

Which means: go through each category name, look up its color in the dictionary, collect all 7 colors into a list.

The long version of the same thing:
```python
color_list = []
for c in TARGET_ORDER:
    color_list.append(CAT_COLORS[c])
```

List comprehensions do this in one line. You'll see them constantly.

```python
axes[0].set_xlabel('Count')
axes[0].set_title('Class Distribution (absolute)')
```

- `.set_xlabel(...)` → label the X axis (the horizontal one)
- `.set_title(...)` → title at the top of this specific plot

```python
for i, v in enumerate(counts.values):
    axes[0].text(v + 3, i, str(v), va='center', fontsize=9)
```

This adds **number labels** at the end of each bar.

**`enumerate(counts.values)`** — when you loop through a list with `enumerate`, you get both the **index** (position number) AND the **value** at the same time:

```python
# counts.values = [272, 287, 290, ...]
# enumerate gives:
i=0, v=272
i=1, v=287
i=2, v=290
...
```

**`axes[0].text(x, y, text, ...)`** — draws text at position (x, y):
- `x = v + 3` → 3 units to the right of the bar's end
- `y = i` → at the height of bar number `i`
- `str(v)` → the number as text (e.g., `272`)
- `va='center'` → vertical alignment = centered on the bar

---

### Right plot — Pie Chart

```python
pct = counts / counts.sum() * 100
```

- `counts.sum()` → add up all the counts (total = 2111)
- `counts / counts.sum()` → divide each count by total → gives fractions (0.0 to 1.0)
- `* 100` → multiply by 100 → gives percentages (0 to 100)

Python does this **on the entire column at once** — you don't need a loop. This is called **vectorized math** and is one of pandas' superpowers.

```python
axes[1].pie(pct, labels=TARGET_ORDER, autopct='%1.1f%%',
            colors=[CAT_COLORS[c] for c in TARGET_ORDER],
            startangle=140, pctdistance=0.82)
```

- `pct` → the slice sizes (as percentages)
- `labels=TARGET_ORDER` → text label for each slice
- `autopct='%1.1f%%'` → format for the percentage text ON each slice: 1 decimal place, e.g. "13.3%"
  - `%1.1f` = a number with 1 decimal → `13.3`
  - `%%` = a literal `%` sign (you have to double it to escape it)
- `startangle=140` → rotate the whole pie 140° so it starts in a nice position
- `pctdistance=0.82` → push the % labels to 82% of the radius (closer to edge)

---

### Finishing a figure

```python
plt.suptitle('Fig 1 — ...', fontsize=12, y=1.01)
plt.tight_layout()
plt.savefig('/mnt/user-data/outputs/fig1_class_dist.png', bbox_inches='tight')
plt.show()
```

- `plt.suptitle(...)` → "super title" — a title for the WHOLE figure (above both subplots). `y=1.01` pushes it slightly above the plots so it doesn't overlap.
- `plt.tight_layout()` → automatically adjusts spacing so things don't overlap each other
- `plt.savefig(...)` → saves the figure to a file. `bbox_inches='tight'` means "don't cut off any labels at the edges"
- `plt.show()` → renders/displays the figure in the notebook

---

## 📦 Fig 2 — Boxplots of Physical Attributes

### What IS a boxplot?

Before reading the code, you need to understand what a boxplot shows:

```
         ┌──────────┐
    ─────┤  middle  ├─────
    min  │   50%    │  max
         └──────────┘
          Q1      Q3
```

- The **box** covers the middle 50% of values (from Q1 to Q3)
- The **line inside the box** = the median (middle value)
- The **whiskers** extend to the min and max (excluding outliers)
- **Dots** beyond the whiskers = outliers

A notched boxplot adds a squeeze around the median to show confidence.

```python
df['BMI'] = df['Weight'] / (df['Height'] ** 2)
```

Creates a **new column** in the DataFrame called 'BMI'.

- `df['Weight']` → all 2,111 weight values
- `df['Height'] ** 2` → all heights squared (`**` = "to the power of")
- Division is done row by row: person 1's weight ÷ person 1's height², person 2's weight ÷ person 2's height², etc.

BMI formula: `weight(kg) / height(m)²`

```python
fig, axes = plt.subplots(2, 2, figsize=(14, 9))
```

Creates a 2×2 grid of 4 plots. `axes` is now a 2D array:
```
axes[0][0]  axes[0][1]
axes[1][0]  axes[1][1]
```

```python
for ax, col, title in zip(
    axes.flat,
    ['Weight', 'BMI', 'Height', 'Age'],
    ['Weight (kg)', 'BMI', 'Height (m)', 'Age (years)']
):
```

`axes.flat` flattens the 2×2 grid into `[ax1, ax2, ax3, ax4]`.

`zip(axes.flat, ['Weight','BMI',...], ['Weight (kg)',...])` pairs THREE things at once:
- `ax` = which plot area to draw on
- `col` = which data column to use
- `title` = what to label it

So on loop iteration 1: `ax=axes[0][0]`, `col='Weight'`, `title='Weight (kg)'`

```python
    data = [df.loc[df['NObeyesdad']==cat, col].values for cat in TARGET_ORDER]
```

This is a list comprehension again. For each obesity category, it pulls out all the values in the current column. Result is a **list of 7 lists** — one per category.

Breaking it down:
- `df['NObeyesdad']==cat` → True/False mask: "which rows are this category?"
- `df.loc[mask, col]` → select rows where mask=True, from column `col`
- `.values` → convert from pandas Series to a plain numpy array

```python
    bp = ax.boxplot(data, patch_artist=True, notch=True,
                    medianprops=dict(color='black', linewidth=2))
```

- `ax.boxplot(data)` → draw boxplots. `data` = the 7 lists (one boxplot per list)
- `patch_artist=True` → fill the boxes with color (without this, they're just outlines)
- `notch=True` → add the notch around the median
- `medianprops=dict(color='black', linewidth=2)` → style the median line: black, 2px thick

`dict(color='black', linewidth=2)` is another way to write `{'color': 'black', 'linewidth': 2}`. Same thing.

```python
    for patch, cat in zip(bp['boxes'], TARGET_ORDER):
        patch.set_facecolor(CAT_COLORS[cat])
        patch.set_alpha(0.85)
```

`bp['boxes']` = the list of box drawing objects returned by `.boxplot()`.

We zip them with category names, then for each box:
- `.set_facecolor(...)` → fill with the category's color
- `.set_alpha(0.85)` → make it 85% opaque (15% transparent — slightly see-through)

```python
    ax.set_xticklabels([c.replace('_',' ') for c in TARGET_ORDER], rotation=30, ha='right', fontsize=8)
```

- `.set_xticklabels(...)` → set the text labels on the X axis (one per box)
- `c.replace('_',' ')` → replace underscores with spaces: `Obesity_Type_I` → `Obesity Type I`
- `rotation=30` → tilt the labels 30° so they don't overlap
- `ha='right'` → horizontal alignment = right (so tilted text aligns nicely to the tick mark)
- `fontsize=8` → make them small so they fit

---

## 🎻 Fig 3 — Violin Plot of BMI

### What IS a violin plot?

A boxplot shows a few summary numbers. A **violin plot** shows the full *shape* of the distribution — where values are dense and where they're sparse.

```
Wide part = many people have BMI values here
Narrow part = fewer people have BMI values here
```

```python
fig, ax = plt.subplots(figsize=(13, 5))
```

Single plot this time — one `ax`, not a list.

```python
parts = ax.violinplot(
    [df.loc[df['NObeyesdad']==cat, 'BMI'].values for cat in TARGET_ORDER],
    positions=range(len(TARGET_ORDER)), showmedians=True, showextrema=True
)
```

- First argument = list of 7 arrays (BMI values per category) — same pattern as boxplot
- `positions=range(len(TARGET_ORDER))` → place violins at positions 0, 1, 2, 3, 4, 5, 6
- `range(7)` = a sequence: 0, 1, 2, 3, 4, 5, 6
- `showmedians=True` → draw a line at the median inside each violin
- `showextrema=True` → draw lines at the min and max

```python
for i, (pc, cat) in enumerate(zip(parts['bodies'], TARGET_ORDER)):
    pc.set_facecolor(CAT_COLORS[cat])
    pc.set_alpha(0.8)
```

`parts['bodies']` = the actual violin shapes (polygon objects).

`(pc, cat)` with parentheses in the `for` loop = **tuple unpacking**. Each item from `zip(...)` is a pair `(violin, category_name)`, and we unpack that pair into two variables at once.

```python
parts['cmedians'].set_color('black')
```

`parts['cmedians']` = the median line drawn across all violins. Setting its color to black makes it visible against any colored violin.

```python
ax.set_xticks(range(len(TARGET_ORDER)))
ax.set_xticklabels([c.replace('_',' ') for c in TARGET_ORDER], rotation=25, ha='right')
```

- `ax.set_xticks(range(7))` → tell matplotlib where tick marks should be: at 0, 1, 2, ... 6
- `ax.set_xticklabels(...)` → assign a text label to each tick position

You always set tick POSITIONS before tick LABELS.

---

### IQR Analysis Code

```python
for cat in TARGET_ORDER:
    vals = df.loc[df['NObeyesdad']==cat, 'BMI']
    q1, med, q3 = vals.quantile([0.25, 0.5, 0.75])
    print(f"  {cat:<25} median={med:.1f}  IQR=[{q1:.1f}, {q3:.1f}]")
```

- `vals.quantile([0.25, 0.5, 0.75])` → calculate the 25th, 50th, and 75th percentile of BMI for this category
  - 25th percentile (Q1) = 25% of people are below this BMI
  - 50th percentile (median) = the middle BMI
  - 75th percentile (Q3) = 75% of people are below this BMI
- `q1, med, q3 = ...` → **unpack** the 3 results into 3 variables at once

**f-string formatting codes:**
- `{cat:<25}` → print `cat` left-aligned `<`, padded to 25 characters wide (so all lines line up neatly in columns)
- `{med:.1f}` → print `med` as a float with 1 decimal place. `.1f` = "1 decimal, fixed-point format"

---

## 📈 Fig 4 — Histograms of Behavioural Variables

```python
behav_num = ['FCVC', 'NCP', 'CH2O', 'FAF', 'TUE']
fig, axes = plt.subplots(1, 5, figsize=(16, 4))
```

5 plots side by side — one per behavioural variable.

```python
for ax, col in zip(axes, behav_num):
    ax.hist(df[col], bins=40, color='#2a9d8f', edgecolor='white', alpha=0.85)
```

- `ax.hist(df[col], ...)` → histogram of one column's values
- `bins=40` → divide the value range into 40 buckets. More bins = more detail but can look noisy
- `edgecolor='white'` → white line between bars (so they're visually separated)
- `alpha=0.85` → 85% opaque

```python
    for iv in np.arange(0, df[col].max()+1):
        ax.axvline(iv, color='crimson', alpha=0.3, lw=0.8, ls='--')
```

`np.arange(0, max+1)` generates a sequence of integers: 0, 1, 2, 3... up to the column's maximum value.

`ax.axvline(iv, ...)` draws a **vertical line** at position `iv` across the full height of the plot.

- `color='crimson'` → red
- `alpha=0.3` → 30% opaque (very faint)
- `lw=0.8` → line width = 0.8 pixels (thin)
- `ls='--'` → line style = dashed

The purpose: mark where integer values ARE. If the histogram bars align perfectly with these dashed lines, it means values cluster at exact integers — a sign of synthetic data.

---

## 🔥 Fig 5 — Correlation Heatmap

### What is correlation?

Correlation measures how two variables move together:
- `+1.0` = when one goes up, the other always goes up (perfect positive)
- `-1.0` = when one goes up, the other always goes down (perfect negative)
- `0.0` = no relationship at all

**Spearman correlation** is a variant that works on rankings (not raw values), which handles skewed data better.

```python
corr_cols = ['Age','Height','Weight','BMI','FCVC','NCP','CH2O','FAF','TUE']
corr = df[corr_cols].corr(method='spearman')
```

- `df[corr_cols]` → select only those 9 columns from the DataFrame (using a list of names)
- `.corr(method='spearman')` → compute all pairwise correlations. Result is a 9×9 matrix.

```python
mask = np.triu(np.ones_like(corr, dtype=bool))
```

This creates a **triangle mask** — a grid of True/False that hides the top-right half of the heatmap.

Why? A correlation matrix is always symmetric: correlation(A, B) = correlation(B, A). Showing both halves is redundant. We only show the bottom-left triangle.

- `np.ones_like(corr, dtype=bool)` → create a 9×9 grid of True values, same shape as `corr`
- `np.triu(...)` → keep True only in the **upper triangle** (and diagonal), set the rest to False

```python
sns.heatmap(corr, mask=mask, annot=True, fmt='.2f', cmap='coolwarm',
            center=0, linewidths=0.4, ax=ax, cbar_kws={'shrink':0.7})
```

- `corr` → the correlation matrix to display
- `mask=mask` → hide the upper triangle
- `annot=True` → print the correlation number inside each cell
- `fmt='.2f'` → format those numbers with 2 decimal places
- `cmap='coolwarm'` → color map: blue for negative, red for positive, white for near-zero
- `center=0` → set the neutral white color at correlation = 0
- `linewidths=0.4` → thin grid lines between cells
- `cbar_kws={'shrink':0.7}` → make the color bar legend 70% of its normal height

---

## 📊 Fig 6 — Categorical Variables (Stacked Bar Charts)

```python
for ax, col in zip(axes, cat_vars):
    ct = pd.crosstab(df[col], df['NObeyesdad'], normalize='index') * 100
```

### `pd.crosstab` — the cross-tabulation table

Crosstab counts how many times each combination of two categories appears.

Example for `FAVC` (yes/no high-calorie food) vs obesity:
```
NObeyesdad   Insuff.  Normal  Overweight_I  ...  Obesity_III
FAVC
no              45      80         60       ...       20
yes             10      90        130       ...      250
```

With `normalize='index'`: divide each row by its row total → convert to proportions.  
Then `* 100` → convert to percentages.

Now each row sums to 100%: "Of all people who said FAVC=yes, what % are in each obesity category?"

```python
    ct = ct.reindex(columns=TARGET_ORDER, fill_value=0)
```

Reorders the columns to match `TARGET_ORDER`. `fill_value=0` means if a category is missing from this crosstab (no one in that combination), fill it with 0 instead of NaN.

```python
    ct.plot(kind='bar', stacked=True, ax=ax,
            color=[CAT_COLORS[c] for c in TARGET_ORDER],
            edgecolor='white', linewidth=0.3)
```

- `ct.plot(kind='bar', stacked=True, ...)` → stacked bar chart directly from the DataFrame
- `stacked=True` → bars stack on top of each other instead of side by side. Each color segment = one obesity category's percentage.

```python
    ax.get_legend().remove()
```

Removes the auto-generated legend from each individual subplot (we create one shared legend for the whole figure instead).

```python
patches = [mpatches.Patch(color=CAT_COLORS[c], label=c.replace('_',' ')) for c in TARGET_ORDER]
fig.legend(handles=patches, loc='lower right', ncol=1, fontsize=8, frameon=False)
```

- `mpatches.Patch(color=..., label=...)` → a colored rectangle with a label. Used to manually create legend entries.
- List comprehension builds 7 patches, one per category.
- `fig.legend(...)` → place legend on the FIGURE level (not one individual ax), so it appears once for all subplots.
- `loc='lower right'` → position it in the lower-right corner
- `ncol=1` → stack legend items in 1 column
- `frameon=False` → no box/border around the legend

```python
plt.tight_layout(rect=[0, 0, 0.83, 1])
```

`rect=[left, bottom, right, top]` constrains all subplots to fit within 83% of the figure width (leaving room for the legend on the right).

---

## 🔵 Fig 7 — Scatter Plots (Habits vs BMI)

```python
for ax, (col, label) in zip(axes, pairs):
```

`pairs` is a list of tuples: `[('FAF', 'Physical Activity Freq'), ...]`

Each item from `zip(axes, pairs)` gives one ax AND one tuple. We unpack the tuple directly in the `for` statement: `(col, label)`.

```python
    for cat in TARGET_ORDER:
        sub = df[df['NObeyesdad'] == cat]
        ax.scatter(sub[col] + np.random.uniform(-0.05, 0.05, len(sub)),
                   sub['BMI'], alpha=0.25, s=12,
                   color=CAT_COLORS[cat], label=cat.replace('_',' '))
```

- `sub = df[df['NObeyesdad'] == cat]` → filter the DataFrame to only rows belonging to this category

**The jitter:** `sub[col] + np.random.uniform(-0.05, 0.05, len(sub))`

Because behavioural values cluster at integers (1, 2, 3...), dots would pile exactly on top of each other if plotted raw. So we add a tiny random nudge (`uniform(-0.05, 0.05)`) to each dot's x-position. This "jitter" spreads the dots slightly so you can see the density.

- `np.random.uniform(low, high, n)` → generate `n` random numbers between `low` and `high`
- `len(sub)` → how many rows are in this category's subset

**Scatter plot arguments:**
- First argument = x positions (with jitter)
- Second argument = y positions (BMI)
- `alpha=0.25` → 25% opaque = very transparent. Overlapping dots look darker = you see density
- `s=12` → dot size = 12 (small)
- `color=CAT_COLORS[cat]` → one color per category

---

## 📊 Fig 8 — Grouped Bar Chart (Mean Behavioural Profile)

```python
profiles = df.groupby('NObeyesdad')[profile_cols].mean().reindex(TARGET_ORDER)
```

Three chained operations:

1. `df.groupby('NObeyesdad')` → split the DataFrame into 7 groups (one per obesity category)
2. `[profile_cols]` → for each group, keep only the behavioural columns
3. `.mean()` → calculate the average of each column in each group
4. `.reindex(TARGET_ORDER)` → ensure rows are in the right category order

Result: a 7×5 table — 7 categories, 5 behavioural columns, values are averages.

```python
x = np.arange(len(profile_cols))   # = [0, 1, 2, 3, 4]
width = 0.11
```

`x` = the base positions on the x-axis for each behavioural variable (0 through 4).

`width = 0.11` = how wide each individual bar will be. With 7 categories and 5 groups of bars, we need them thin.

```python
for i, (cat, row) in enumerate(profiles.iterrows()):
    offset = (i - len(TARGET_ORDER)/2) * width
    ax.bar(x + offset, row.values, width=width*0.9, ...)
```

`profiles.iterrows()` → loops through each row of the table, giving `(row_label, row_data)`.

`(cat, row)` unpacks that. `cat` = category name; `row` = the 5 mean values for that category.

**The offset math:**
We have 7 groups of bars to place around each x position. To center them symmetrically:
- `len(TARGET_ORDER)/2` = 3.5 (center index)
- `i - 3.5` → shifts bars left or right of center
- `* width` → scales the shift by bar width

So bars are placed at: `x + offset` = slightly left or right of each base position, ensuring all 7 bars fit neatly side by side.

---

## 📌 Summary of Part 2

| Concept | What you learned |
|---|---|
| `fig, ax = plt.subplots()` | Create a canvas and plot area |
| `.flat` | Flatten a 2D grid of axes into a list |
| `[... for x in list]` | List comprehension — build a list by looping |
| `.value_counts()` | Count occurrences of each unique value |
| `.reindex(order)` | Reorder rows/columns to a specific sequence |
| `.barh()` | Horizontal bar chart |
| `enumerate(...)` | Loop with both index AND value |
| `.text(x, y, str)` | Add text at a specific position on a graph |
| `ax.hist(...)` | Histogram — count how many values fall in each range |
| `ax.axvline(...)` | Vertical reference line on a plot |
| `pd.crosstab(...)` | Count combinations of two categorical columns |
| `normalize='index'` | Convert counts to row percentages |
| `ax.scatter(...)` | Scatter plot — x vs y for each point |
| `np.random.uniform(...)` | Generate random numbers (used for jitter) |
| `df.groupby(...).mean()` | Calculate average per group |
| `profiles.iterrows()` | Loop through rows of a table |

---

> ➡️ **Continue to Part 3** — where we tackle the most advanced sections: synthetic data detection, PCA, and subgroup analysis.
