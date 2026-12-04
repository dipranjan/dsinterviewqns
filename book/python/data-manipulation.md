---
description: "Practice Python and Pandas data manipulation interview problems: bucketization, rolling aggregations, group-by transforms, and DataFrame reshaping."
---

# Data Manipulation

Data manipulation interviews test your fluency with Pandas, NumPy, and Python data structures for cleaning, reshaping, grouping, and aggregating tabular datasets under time constraints.

### Questions

<details>

<summary>[GOOGLE] Score Bucketization</summary>

Let’s say you’re given a list of standardized test scores from high schoolers from grades 9 to 12

Given the dataset, write code in Pandas to return the cumulative percentage of students that received scores within the buckets of <50, <75, <90, <100

Example Input:

```
|  user_id | grade | test score |
| -------- | ----- | ---------- |
| 1        | 10    | 85         |
| 2        | 10    | 60         |
| 3        | 11    | 90         |
| 4        | 10    | 30         |
| 5        | 11    | 99         |
```

Example Output:

```
| grade | test score | percentage |
| ----- | ---------- | ---------- |
| 10    | <50        | 30%        |
| 10    | <75        | 65%        |
| 10    | <90        | 96%        |
| 10    | <100       | 99%        |
| 11    | <50        | 15%        |
| 11    | <75        | 50%        |
```

**Answer**

```python
import pandas as pd
import numpy as np

df = pd.DataFrame([[1,10,85],[2,10,60],[3,11,90],[4,10,30],[5,11,99]], columns = ["user_id","grade","test score"])

df["<50"] = np.where(df["test score"]<50,1,0)
df["<75"] = np.where(df["test score"]<75,1,0)
df["<90"] = np.where(df["test score"]<90,1,0)
df["<100"] = np.where(df["test score"]<100,1,0)

df = df.groupby(["grade"])[["<50","<75","<90","<100"]].sum().reset_index()
df = df.melt(id_vars=["grade"],var_name="test score",value_name="count")

df["grp_ttl"] = df.groupby("grade")["count"].transform('max')
df["percentage"] = 100*df["count"]/df["grp_ttl"]

df = (df[["grade","test score","percentage"]].copy()).sort_values(["grade","percentage"],ascending=True)

df["percentage"] = df.percentage.astype(int).astype(str)
df["percentage"] = df["percentage"] + "%"

df.head(10)
```

</details>

<details>

<summary>[NEXTDOOR] Complete Addresses</summary>

You’re given two dataframes. One contains information about addresses and the other contains relationships between various cities and states:

df\_addresses

address

_4860 Sunset Boulevard, San Francisco, 94105 3055 Paradise Lane, Salt Lake City, 84103 682 Main Street, Detroit, 48204 9001 Cascade Road, Kansas City, 64102 5853 Leon Street, Tampa, 33605_

df\_cities

_city state Salt Lake City Utah Kansas City Missouri Detroit Michigan Tampa Florida San Francisco California_

Write a function complete\_address to create a single dataframe with complete addresses in the format of street, city, state, zipcode.

**Answer**

```python
import pandas as pd

addresses = {"address": ["4860 Sunset Boulevard, San Francisco, 94105", "3055 Paradise Lane, Salt Lake City, 84103", "682 Main Street, Detroit, 48204", "9001 Cascade Road, Kansas City, 64102", "5853 Leon Street, Tampa, 33605"]}

cities = {"city": ["Salt Lake City", "Kansas City", "Detroit", "Tampa", "San Francisco"], "state": ["Utah", "Missouri", "Michigan", "Florida", "California"]}

df_addresses = pd.DataFrame(addresses)
df_cities = pd.DataFrame(cities)


def complete_address(df_addresses,df_cities):
    temp = df_addresses['address'].str.split(", ", n = 4, expand = True)
    temp.columns = ['street','city','zip']
    temp = temp.merge(df_cities, on=["city"], how="inner")
    temp["final"] = temp[["street","city","state","zip"]].apply(lambda x: (", ").join(x), axis = 1)
    temp = temp[["final"]].copy()
    temp.columns = ["address"]
    return temp

complete_address(df_addresses,df_cities)
```

</details>

<details>

<summary>PANDAS vs SQL</summary>

Can you tell me what is approximately Windows function equivalent in Pandas?

**Answer**

Windows function in SQL brings row wise calculation capabilities. An approximate equivalent of it can be `transform` in pandas it brings row wise calculation capabilities in Python.

</details>

<details>

<summary>[Forbes] Most Profitable Companies</summary>

[Check this link to practice​.](https://platform.stratascratch.com/coding/10354-most-profitable-companies?code\_type=2)

Find the 3 most profitable companies in the entire world. Output the result along with the corresponding company name. Sort the result based on profits in descending order.

**Answer**

```python
forbes_global_2010_2014.head()
t = forbes_global_2010_2014.sort_values('profits', ascending = False)
t.head(3)
```

</details>

<details>

<summary>[Amazon] [DoorDash] Workers With The Highest Salaries</summary>

[Check this link to practice​.](https://platform.stratascratch.com/coding/10353-workers-with-the-highest-salaries?code\_type=2)

You have been asked to find the job titles of the highest-paid employees.

Your output should include the highest-paid title or multiple titles with the same salary.

**Answer**

```python
t = pd.merge(worker, title, left_on = 'worker_id', right_on = 'worker_ref_id', how='inner')
t.sort_values('salary', ascending = False, inplace = True)
t['rank'] = t['salary'].rank(method='dense', ascending= False)
t[t['rank']==1]
```

</details>

<details>

<summary>[Meta] Users By Average Session Time</summary>

[Check this link to practice​.](https://platform.stratascratch.com/coding/10352-users-by-avg-session-time?code\_type=2)

Calculate each user's average session time. A session is defined as the time difference between a page\_load and page\_exit. For simplicity, assume a user has only 1 session per day and if there are multiple of the same events on that day, consider only the latest page\_load and earliest page\_exit, with an obvious restriction that load time event should happen before exit time event . Output the user\_id and their average session time.

**Answer**

```
# Import your libraries
import pandas as pd
import numpy as np

# Start writing code
entry = facebook_web_log[facebook_web_log['action'].isin(['page_load'])].copy()
exit = facebook_web_log[facebook_web_log['action'].isin(['page_exit'])].copy()
entry['day'] = entry['timestamp'].dt.date
exit['day'] = exit['timestamp'].dt.date
entry = entry.groupby(['user_id','day'], as_index=False).max()
exit = exit.groupby(['user_id','day'], as_index=False).max()

t =pd.merge(entry, exit, on=['user_id','day'], how='inner')
t['diff'] = t['timestamp_y'] - t['timestamp_x']
t.groupby(['user_id']).apply(np.mean)
```

</details>

<details>

<summary>[Google] Activity Rank</summary>

[Check this link to practice​.](https://platform.stratascratch.com/coding/10351-activity-rank?code\_type=2)

Find the email activity rank for each user. Email activity rank is defined by the total number of emails sent. The user with the highest number of emails sent will have a rank of 1, and so on. Output the user, total emails, and their activity rank. Order records by the total emails in descending order. Sort users with the same number of emails in alphabetical order. In your rankings, return a unique value (i.e., a unique rank) even if multiple users have the same number of emails. For tie breaker use alphabetical order of the user usernames.

**Answer**

```python
import pandas as pd
import numpy as np

result = google_gmail_emails.groupby(
    ['from_user']).count().to_frame('total_emails').reset_index()
result['rank'] = result['total_emails'].rank(method='first', ascending=False)
result = result.sort_values(by=['total_emails', 'from_user'], ascending=[False, True])
```

</details>

<details>

<summary>[Amazon] Finding User Purchases</summary>

[Check this link to practice​.](https://platform.stratascratch.com/coding/10322-finding-user-purchases?code\_type=2)

Write a query that'll identify returning active users. A returning active user is a user that has made a second purchase within 7 days of any other of their purchases. Output a list of user\_ids of these returning active users.

**Answer**

```python
import pandas as pd
import numpy as np
from datetime import datetime

amazon_transactions["created_at"] = pd.to_datetime(amazon_transactions["created_at"]).dt.strftime('%m-%d-%Y')
df = amazon_transactions.sort_values(by=['user_id', 'created_at'], ascending=[True, True])
df['prev_value'] = df.groupby('user_id')['created_at'].shift()
df['days'] = (pd.to_datetime(df['created_at']) - pd.to_datetime(df['prev_value'])).dt.days
result = df[df['days'] <= 7]['user_id'].unique()

```

</details>

<details>

<summary>[Amazon] Monthly Percentage Difference</summary>

[Check this link to practice​.](https://platform.stratascratch.com/coding/10319-monthly-percentage-difference/discussion?code\_type=2)

Given a table of purchases by date, calculate the month-over-month percentage change in revenue. The output should include the year-month date (YYYY-MM) and percentage change, rounded to the 2nd decimal point, and sorted from the beginning of the year to the end of the year. The percentage change column will be populated from the 2nd month forward and can be calculated as ((this month's revenue - last month's revenue) / last month's revenue)\*100.

**Answer**

```python
# Import your libraries
import pandas as pd

# Start writing code
sf_transactions.head()
sf_transactions['created_at'] = pd.to_datetime(sf_transactions['created_at'], format='%b')

sf_transactions['year-m'] = sf_transactions['created_at'].dt.to_period('M').astype(str)

df = sf_transactions.groupby('year-m', as_index=False)['value'].sum().sort_values(by='year-m', ascending = True)
df['LM'] = df['value'].shift()
df['prcnt_change'] = (100*(df['value'] - df['LM'])/df['LM']).round(2)
df.head()
```

</details>

<details>

<summary>[Salesforce][Tesla] New Products</summary>

[Check this link to practice​.](https://platform.stratascratch.com/coding/10318-new-products?code\_type=2)

You are given a table of product launches by company by year. Write a query to count the net difference between the number of products companies launched in 2020 with the number of products companies launched in the previous year. Output the name of the companies and a net difference of net products released for 2020 compared to the previous year.

**Answer**

```
import pandas as pd
import numpy as np
from datetime import datetime

df_2020 = car_launches[car_launches['year'].astype(str) == '2020']
df_2019 = car_launches[car_launches['year'].astype(str) == '2019']
df = pd.merge(df_2020, df_2019, how='outer', on=[
    'company_name'], suffixes=['_2020', '_2019']).fillna(0)
df = df[df['product_name_2020'] != df['product_name_2019']]
df = df.groupby(['company_name']).agg(
    {'product_name_2020': 'nunique', 'product_name_2019': 'nunique'}).reset_index()
df['net_new_products'] = df['product_name_2020'] - df['product_name_2019']
result = df[['company_name', 'net_new_products']]

```

</details>

<details>

<summary>[Google][Netflix] Top Percentile Fraud</summary>

[Check this link to practice​.](https://platform.stratascratch.com/coding/10303-top-percentile-fraud?code\_type=2)

ABC Corp is a mid-sized insurer in the US and in the recent past their fraudulent claims have increased significantly for their personal auto insurance portfolio. They have developed a ML based predictive model to identify propensity of fraudulent claims. Now, they assign highly experienced claim adjusters for top 5 percentile of claims identified by the model. Your objective is to identify the top 5 percentile of claims from each state. Your output should be policy number, state, claim cost, and fraud score.

**Answer**

```python
import pandas as pd
import numpy as np

fraud_score["percentile"] = fraud_score.groupby('state')['fraud_score'].rank(pct=True)
df= fraud_score[fraud_score['percentile']>.95]
result = df[['policy_num','state','claim_cost','fraud_score']]
fraud_score.head()
```

</details>

<details>

<summary>[LinkedIn] Risky Projects</summary>

[Check this link to practice​.](https://platform.stratascratch.com/coding/10304-risky-projects?code\_type=2)

Identify projects that are at risk for going overbudget. A project is considered to be overbudget if the cost of all employees assigned to the project is greater than the budget of the project.

You'll need to prorate the cost of the employees to the duration of the project. For example, if the budget for a project that takes half a year to complete is $10K, then the total half-year salary of all employees assigned to the project should not exceed $10K. Salary is defined on a yearly basis, so be careful how to calculate salaries for the projects that last less or more than one year.

Output a list of projects that are overbudget with their project name, project budget, and prorated total employee expense (rounded to the next dollar amount).

HINT: to make it simpler, consider that all years have 365 days. You don't need to think about the leap years.

**Answer**

```python
import pandas as pd
import numpy as np
from datetime import datetime

df = pd.merge(linkedin_projects, linkedin_emp_projects, how = 'inner',left_on = ['id'], right_on=['project_id'])
df1 = pd.merge(df, linkedin_employees, how = 'inner',left_on = ['emp_id'], right_on=['id'])
df1['project_duration'] = (pd.to_datetime(df1['end_date']) - pd.to_datetime(df1['start_date'])).dt.days
df_expense = df1.groupby('title')['salary'].sum().reset_index(name='expense')
df_budget_expense = pd.merge(df1, df_expense, how = 'left',left_on = ['title'], right_on=['title'])
df_budget_expense['prorated_expense'] = np.ceil(df_budget_expense['expense']*(df_budget_expense['project_duration'])/365)
df_budget_expense['budget_diff'] = df_budget_expense['prorated_expense'] - df_budget_expense['budget']
df_over_budget = df_budget_expense[df_budget_expense["budget_diff"] > 0]
result = df_over_budget[['title','budget','prorated_expense']]
result = result.drop_duplicates().sort_values('title')

```

</details>

<details>

<summary>[Microsoft] Premium vs Freemium</summary>

[Check this link to practice​.](https://platform.stratascratch.com/coding/10300-premium-vs-freemium?code\_type=2)

Find the total number of downloads for paying and non-paying users by date. Include only records where non-paying customers have more downloads than paying customers. The output should contain 3 columns date, non-paying downloads, paying downloads.

**Answer**

```python
# Import your libraries
import pandas as pd
import numpy as np

# Start writing code
ms_acc_dimension.head()
paying_accs = (ms_acc_dimension[ms_acc_dimension['paying_customer']!='no'])['acc_id'].unique()
paying_cust = (ms_user_dimension[ms_user_dimension['acc_id'].isin(paying_accs)])['user_id'].unique()
# paying_cust
ms_download_facts['p_np'] = np.where(ms_download_facts['user_id'].isin(paying_cust), 'paying downloads', 'non-paying downloads')
ms_download_facts['date'] = ms_download_facts['date'].dt.date
ms_download_facts = ms_download_facts.groupby(['date', 'p_np'], as_index= False)['downloads'].sum()
ms_download_facts = ms_download_facts.pivot(index= 'date', columns = 'p_np', values='downloads')
ms_download_facts['date'] = ms_download_facts.index
ms_download_facts.head()

```

</details>

<details>

<summary>[Microsoft][Apple] Most Popular Client_Id</summary>

[Check this link to practice​.](https://platform.stratascratch.com/coding/2029-the-most-popular-client\_id-among-users-using-video-and-voice-calls?code\_type=2)

Select the client\_ids based on a count of the number of users who have at least 50% of their events from the following list: 'video call received', 'video call sent', 'voice call received', 'voice call sent'.

**Answer**

2 versions of the answer are given with slight difference

```python
import pandas as pd
import numpy as np

events_list = ['video call received', 'video call sent', 'voice call received', 'voice call sent']

fact_events['valid_even_count'] = np.where(fact_events['event_type'].isin(events_list), 1,0)

fact_events = fact_events.groupby(['client_id']).apply(lambda x: x['valid_even_count'].sum()/x['event_id'].count()).rename("abc").reset_index()
# rename will set a name to the column else it will be blank and reset_index will
# bring back the client_id as a column
fact_events.head()
```

```python
# Import your libraries
import pandas as pd
import numpy as np

# Start writing code

fact_events['event_cat'] = np.where(fact_events['event_type'].isin(['video call received', 'video call sent', 'voice call received', 'voice call sent']),"valid","others")
fact_events = fact_events.groupby(['user_id','event_cat'], as_index=False)['time_id'].count()
fact_events['prnct'] = fact_events.groupby(['user_id']).transform(lambda x:100*x/x.sum())
fact_events.head()
```

</details>

<details>

<summary>[GOOGLE] loc vs. iloc and Avoiding SettingWithCopyWarning in Pandas</summary>

Compare `.loc` and `.iloc` in Pandas (including slicing endpoints!), and explain why chained indexing (`df[df['a'] > 0]['b'] = 1`) fails or triggers `SettingWithCopyWarning`.

**Answer**

* **`.loc[row_labels, col_labels]` (Label-Based):** Selects by index/column **labels** or boolean masks. **Slice endpoints are inclusive** (`df.loc[0:2]` includes label `2`!).
* **`.iloc[row_pos, col_pos]` (Integer Position-Based):** Selects strictly by `0`-based **integer positions** like Python lists. **Stop index is exclusive** (`df.iloc[0:2]` returns positions `0` and `1` only!).

**Concrete Slice Example:** Suppose `df` has custom index labels `['a', 'b', 'c']` (positions `0, 1, 2`):
* `df.iloc[0:2]` returns rows `0, 1` (`'a', 'b'`).
* `df.loc['a':'b']` returns rows `'a', 'b'` **inclusive**! (If the index is integers `[10, 20, 30]`, `df.loc[10:20]` includes `20`, whereas `df.iloc[0:1]` returns only `10`.)

**Why Chained Indexing Fails (`SettingWithCopyWarning`):**

Writing `df[df['a'] > 0]['b'] = 1` runs **two operations**: `df[df['a'] > 0]` may return a *temporary copy* rather than a view, so `['b'] = 1` modifies the throwaway copy and leaves `df` unchanged (or raises a `ChainedAssignmentError` in Pandas 2.2+ / Copy-on-Write).

**Correct Pattern:** Always use a single `.loc` assignment:

```python
df.loc[df["a"] > 0, "b"] = 1
# When deriving a filtered subset you intend to mutate later, call .copy() explicitly:
sub = df.loc[df["a"] > 0].copy()
```

</details>

<details>

<summary>[AMAZON] map vs. apply vs. applymap in Pandas</summary>

Distinguish between `Series.map`, `DataFrame.apply`, and `applymap` (renamed `DataFrame.map` in Pandas 2.1+), and when should you avoid all three in favor of vectorized NumPy/Pandas ops?

**Answer**

| Method | Operates On | Input Passed to Function | Common Use Case |
| :--- | :--- | :--- | :--- |
| **`Series.map()`** | 1D `Series` only | Element-by-element (or dict/Series lookup) | Dictionary value mapping (`s.map({'M': 1, 'F': 0})`) |
| **`DataFrame.apply()`** | `DataFrame` (or `Series`) | Entire row (`axis=1`) or column (`axis=0`) `Series` | Row/column aggregations or multi-column business logic |
| **`DataFrame.applymap()` / `DataFrame.map()`** | Entire `DataFrame` | Every individual cell element | Element-wise formatting across all cells |

**Performance Rule:** `apply(axis=1)` and `applymap` loop in **Python**, making them 50x–500x slower than vectorized C/NumPy expressions (`np.where`, `np.select`, `.str.*`, or arithmetic `df['a'] + df['b']`). Always prefer vectorized ops on numeric/string columns!

**Concrete Example (1M Rows):** Instead of `df.apply(lambda r: r['price'] * r['qty'] if r['qty'] > 0 else 0, axis=1)`, write `np.where(df['qty'] > 0, df['price'] * df['qty'], 0)`—running in milliseconds in compiled C instead of seconds in Python!

</details>

<details>

<summary>[META] NumPy Broadcasting Rules and Vectorization</summary>

How does NumPy broadcasting work when operating on arrays of different shapes, and why is vectorized NumPy dramatically faster than Python `for` loops?

**Answer**

**Broadcasting Rules:** Given two arrays, NumPy aligns their shapes **from the trailing (rightmost) dimension leftward**:
1. Dimensions match if they are **equal**, OR **one of them is `1`** (which is virtually stretched without copying memory!).
2. Missing leading dimensions are padded with `1`.
3. If any aligned pair differs and neither is `1`, NumPy raises `ValueError: operands could not be broadcast together`.

*Example:* Subtracting a per-feature mean vector `mu` of shape `(5,)` from a matrix `X` of shape `(1000, 5)` pads `mu` to `(1, 5)` and broadcasts across all `1000` rows in **zero extra memory**! *(Whereas subtracting per-row means of shape `(1000,)` requires reshaping to `(1000, 1)` first.)*

**Why Vectorization Beats Python Loops:** Python loops pay per-element dynamic type checking, bytecode dispatch, and object pointer dereferencing; NumPy packs homogeneous C-typed elements contiguously in memory and executes compiled SIMD/C loops directly.

</details>

<details>

<summary>[DATABRICKS] Processing a 10 GB Dataset on a 5 GB RAM Machine</summary>

You have a 10 GB CSV/dataset on a machine with only 5 GB of RAM and need to clean it, compute aggregations, and train a model. How do you handle it without running out of memory?

**Answer**

1. **Reduce Memory Footprint Before Loading Everything:**
   * Load only required columns (`usecols=[...]`) and downcast dtypes (`int64 -> int32/int16`, `float64 -> float32`, repeated low-cardinality strings `object -> category`)—often shrinking RAM by **4x–8x** (e.g., an `8 GB` Pandas table of 100M `int64` + repeated `country` strings drops below `~1.5 GB` with `int32` + `category`)!
   * Convert CSV to **Parquet** so predicate pushdown and column pruning skip unused data on disk.
2. **Chunked / Out-of-Core Streaming:**
   * Process in batches with `pd.read_csv(..., chunksize=200_000)` to clean/aggregate incrementally, or use **DuckDB / Polars (`scan_parquet` / lazy streaming)** which automatically spill and execute vectorized out-of-core queries faster than Pandas.
3. **Out-of-Core ML Training:**
   * Use mini-batch online learners (`SGDClassifier`, `partial_fit`), PyTorch `IterableDataset`, or **XGBoost external memory / QuantileDMatrix** (`DMatrix` chunked iterators) so the entire training matrix never sits in RAM simultaneously.

</details>

---

## Related Chapters

* [Python Basics](basics.md)
* [Python Statistics](statistics.md)
* [Pandas Cheat Sheet](../cheat-sheets/pandas.md)
