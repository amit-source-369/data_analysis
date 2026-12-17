# Pandas Cheat Sheet by Task

Your original list, corrected and expanded, grouped in the order you usually work: load, inspect, select, clean, transform, combine, analyze, export. Convention: `df` is a DataFrame, `df['col']` is a Series (one column).

**Attribute vs method:** attributes have no parentheses (`df.shape`), methods do (`df.head()`).

## 1. Load Data

| Code | What it does |
| --- | --- |
| `pd.read_csv('file.csv')` | Read a CSV file |
| `pd.read_excel('file.xlsx', sheet_name='Sheet1')` | Read an Excel sheet |
| `pd.read_json('file.json')` | Read JSON |
| `pd.read_sql(query, conn)` | Read from a database |
| `pd.DataFrame({'a': [1, 2], 'b': [3, 4]})` | Build a DataFrame from a dict |

## 2. Inspect Data

| Code | What it does |
| --- | --- |
| `df.head(n)` / `df.tail(n)` | First / last n rows (default 5) |
| `df.sample(n)` | Random n rows |
| `df.info()` | Columns, dtypes, non-null counts, memory |
| `df.shape` | (rows, columns), an attribute |
| `df.columns` | Column names, an attribute |
| `df.index` | Row index, an attribute |
| `df.dtypes` | Data type of every column, an attribute |
| `df.describe()` | Count, mean, std, min, quartiles, max |
| `df.nunique()` | Number of unique values per column |
| `df['col'].unique()` | The unique values themselves |
| `df['col'].value_counts()` | Frequency of each value |
| `df.select_dtypes(include='number')` | Pick only numeric (or `'object'` for text) columns |

## 3. Select and Filter

| Code | What it does |
| --- | --- |
| `df['col']` / `df[['a', 'b']]` | One column (Series) / several columns (DataFrame) |
| `df.loc[rows, cols]` | Select by label |
| `df.iloc[rows, cols]` | Select by integer position |
| `df.at[row, col]` | Fast single value by label |
| `df.iat[i, j]` | Fast single value by position |
| `df[df['age'] > 30]` | Boolean filter |
| `df.query('age > 30 and city == "Delhi"')` | Filter using a string expression |
| `df['col'].isin([1, 2, 3])` | True where value is in the list |
| `df['col'].between(a, b)` | True where value is within the range (Series method) |
| `df['col'].clip(lower, upper)` | Cap values to a range |
| `df.nlargest(n, 'col')` / `df.nsmallest(n, 'col')` | Top-N / bottom-N rows |

Combine conditions with `&` (and), `|` (or), `~` (not), and wrap each condition in parentheses: `df[(df['a'] > 1) & (df['b'] < 5)]`.

## 4. Clean: Missing Values and Duplicates

| Code | What it does |
| --- | --- |
| `df.isna()` | True where a value is missing (`isnull()` is identical) |
| `df.isna().sum()` | Count of missing values per column |
| `df.dropna()` | Drop rows with missing values (`subset=['col']`, `how='all'`) |
| `df.fillna(value)` | Fill missing values with a constant, mean, median, etc. |
| `df.ffill()` / `df.bfill()` | Fill from the previous / next value |
| `df.duplicated().sum()` | Count duplicate rows |
| `df.drop_duplicates()` | Remove duplicate rows (`subset=[...]`, `keep='first'`) |

## 5. Clean: Types, Text, and Values

| Code | What it does |
| --- | --- |
| `df['col'].astype(int)` | Convert dtype |
| `pd.to_numeric(df['col'], errors='coerce')` | Convert messy text to numbers; bad values become NaN |
| `pd.to_datetime(df['col'])` | Convert to datetime |
| `df['col'].str.lower()` / `.upper()` / `.capitalize()` | Change case |
| `df['col'].str.strip()` | Remove leading and trailing spaces |
| `df['col'].str.split(',')` | Split text (`expand=True` makes new columns) |
| `df['col'].str.contains('abc')` | True where text contains the pattern |
| `df['col'].str.replace('a', 'b')` | Replace text |
| `df['col'].str.extract(r'(\d+)')` | Pull out a regex match |
| `df['col'].str.len()` / `.startswith()` / `.endswith()` | Length and prefix/suffix checks |
| `df.replace(old, new)` | Replace values anywhere in the DataFrame |
| `df.copy()` | Make an independent copy (avoids SettingWithCopy warnings) |

## 6. Transform: Columns, Rows, and Shape

| Code | What it does |
| --- | --- |
| `df.rename(columns={'old': 'new'})` | Rename columns |
| `df.drop(columns=['a', 'b'])` / `df.drop(index=[0, 1])` | Remove columns / rows |
| `df.assign(new=df['a'] * 2)` | Add a column, returning a new DataFrame |
| `df['col'].apply(func)` | Apply a function to each value (or `df.apply(func, axis=1)` per row) |
| `df['col'].map({'a': 1, 'b': 2})` | Map values using a dict or function |
| `pd.cut(df['age'], bins=[0, 18, 60, 100], labels=[...])` | Bin into fixed ranges |
| `pd.qcut(df['price'], q=4)` | Bin into equal-sized groups (quartiles) |
| `df.sort_values('col', ascending=False)` | Sort by values |
| `df.sort_index()` | Sort by index |
| `df.reset_index(drop=True)` | Reset the index to 0, 1, 2... |
| `df.rank()` | Rank values |
| `df[['c', 'a', 'b']]` or `df.reindex(columns=[...])` | Reorder columns |

## 7. Combine Data

| Code | What it does |
| --- | --- |
| `pd.merge(df1, df2, on='key', how='left')` | SQL-style join (`inner`, `left`, `right`, `outer`) |
| `pd.concat([df1, df2])` | Stack rows (`axis=1` for side by side) |

## 8. Group and Summarize

| Code | What it does |
| --- | --- |
| `df.groupby('col')['val'].sum()` | Aggregate per group |
| `df.groupby('col').agg({'a': 'sum', 'b': 'mean'})` | Different aggregations per column |
| `df.groupby('col')['val'].transform('mean')` | Group stat added back to every row |
| `df.pivot_table(index='a', columns='b', values='c', aggfunc='sum')` | Excel-style pivot table |
| `pd.crosstab(df['a'], df['b'])` | Frequency table of two columns |
| `df.corr(numeric_only=True)` | Correlation matrix |

## 9. Reshape

| Code | What it does |
| --- | --- |
| `df.melt(id_vars=['id'], var_name='k', value_name='v')` | Wide to long |
| `df.pivot(index='id', columns='k', values='v')` | Long to wide |
| `df.stack()` / `df.unstack()` | Move columns into the index and back |

## 10. Dates and Time Series

| Code | What it does |
| --- | --- |
| `df['date'].dt.year` / `.dt.month` / `.dt.day` | Extract date parts |
| `df['date'].dt.day_name()` | Weekday name |
| `pd.date_range('2026-01-01', periods=30)` | Generate a range of dates |
| `df.set_index('date').resample('M').sum()` | Aggregate by month (or `'W'`, `'D'`) |
| `df['col'].shift(1)` | Previous row's value (lag) |
| `df['col'].diff()` | Difference from the previous row |
| `df['col'].cumsum()` | Running total |
| `df['col'].rolling(7).mean()` | 7-row moving average |

## 11. Export

| Code | What it does |
| --- | --- |
| `df.to_csv('out.csv', index=False)` | Save to CSV |
| `df.to_excel('out.xlsx', index=False)` | Save to Excel |
| `df.to_json('out.json')` | Save to JSON |


## A Typical Workflow

1. Load with `read_csv`.
2. Inspect with `head`, `info`, `describe`, `isna().sum()`.
3. Clean: fix types, strip text, handle missing values, drop duplicates.
4. Transform: add columns, bin, rename.
5. Combine with `merge` or `concat` if you have more than one table.
6. Analyze with `groupby`, `pivot_table`, `corr`.
7. Export with `to_csv`.