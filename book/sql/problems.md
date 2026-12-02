# Problems

{% hint style="info" %}
If you want to have some hands on practice without the hassle of installing and setting up the required softwares in your local machine 🔫DB Fiddle provides free SQL sandbox. In a lot of problems below prebuilt sandbox links are already provided to refer but it is always recommended that you setup your personal sandbox to play around.
{% endhint %}

<details>

<summary>[Leetcode] Second highest salary</summary>

_For a similar problem with different approach check Nth highest salary problem_

Write a SQL query to get the second highest salary from the Employee table.

```
| Id | Salary |
|----|--------|
| 1  | 100    |
| 2  | 200    |
| 3  | 300    |
```

For example, given the above Employee table, the query should return 200 as the second highest salary. If there is no second highest salary, then the query should return null.

**Answer**

Multiple solutions are possible two approaches are given below for reference

```sql
SELECT
(SELECT DISTINCT(Salary)
FROM Employee
ORDER BY Salary DESC
LIMIT 1 OFFSET 1) 
AS SecondHighestSalary
```

I feel the below solution is more complete as it gives you the ability to handle edge cases if id is also needed and there are multiple employees with same salary:

```sql
with cte(
select 
salary,
dense_rank() over(order by salary desc) as rank
from Employee)

select salary as SecondHighestSalary
from cte where rank = 2
```

</details>

<details>

<summary>[Leetcode] Rank Scores</summary>

**Reference -** [**Leetcode**](https://leetcode.com/problems/rank-scores/)

Write a SQL query to rank scores. If there is a tie between two scores, both should have the same ranking. Note that after a tie, the next ranking number should be the next consecutive integer value. In other words, there should be no "holes" between ranks.

```
| Id | Score |
|----|-------|
| 1  | 3.40  |
| 2  | 3.65  |
| 3  | 4.00  |
| 4  | 3.50  |
| 5  | 4.00  |
| 6  | 3.65  |
```

For example, given the above Scores table, your query should generate the following report (order by highest score):

```
| score | Rank    |
|-------|---------|
| 4.00  | 1       |
| 4.00  | 1       |
| 3.95  | 2       |
| 3.65  | 3       |
| 3.65  | 3       |
| 3.40  | 4       |
```

**Answer**

The tie resolving method which is being asked in the question is called Dense Rank, if we use Rank it will have "holes"

```sql
select 
Score, dense_rank() over(order by score desc) as Rank
from Scores
```

</details>

<details>

<summary>[CHEWY] 2nd Highest score</summary>

```
| Id | subject | marks |
|---:|---------|------:|
|  1 | Maths   |    30 |
|  1 | Phy     |    50 |
|  1 | Chem    |    85 |
|  2 | Maths   |    90 |
|  2 | Phy     |    50 |
|  2 | Chem    |    85 |
```

Select the second highest mark for each student.

**Answer**

{% code overflow="wrap" %}
```sql
with CTE as(
	select *, rank() over(partition by Id order by marks desc) as Rank from tablename
)
select Id, subject, marks from CTE where Rank = 1
```
{% endcode %}

</details>

<details>

<summary>[Leetcode] Consecutive Numbers</summary>

**Reference -** [**Leetcode**](https://leetcode.com/problems/consecutive-numbers/)

Write an SQL query to find all numbers that appear at least three times consecutively.

Return the result table in any order.

Input:

Logs table:

```
| Id | Num |
|----|-----|
| 1  | 1   |
| 2  | 1   |
| 3  | 1   |
| 4  | 2   |
| 5  | 1   |
| 6  | 2   |
| 7  | 2   |
```

Result table:

```
| ConsecutiveNums |
|-----------------|
| 1               |
```

1 is the only number that appears consecutively for at least three times.

**Answer**

Multiple solutions are possible, one of them is given below

{% code overflow="wrap" %}
```sql
with a(Num,NextNum,SecondNextNum ) as(

	SELECT   Num
	         , LEAD(Num, 1) OVER (ORDER BY Id) AS NextNum
	         , LEAD(Num, 2) OVER (ORDER BY Id) AS SecondNextNum
	      FROM Logs
	      
	)

	select distinct(Num) as ConsecutiveNums from a
	where
	Num = NextNum
	and Num = SecondNextNum
```
{% endcode %}

</details>

<details>

<summary>[SALESFORCE] User Growth</summary>

[**🔫Playground**](https://dbfiddle.uk/?rdbms=sqlserver_2017\&fiddle=ce4ded37fa37bf552365c18cb7840c3b)

Given you have user data for 2 accounts for 2 months. Calculate the growth rate of users in each account where growth rate is defined as unique users in month 2 divided by unique users in month 1.

```
| date_details | account_id | user_id |
|--------------|------------|---------|
| 2021-01-01   | U1         | A1      |
| 2021-01-01   | U1         | A2      |
| 2021-01-01   | U1         | A3      |
| 2021-01-01   | U1         | A4      |
| 2021-02-01   | U1         | A1      |
| 2021-02-01   | U1         | A2      |
| 2021-02-01   | U1         | A3      |
| 2021-02-01   | U1         | A4      |
| 2021-02-01   | U1         | A5      |
| 2021-01-01   | U2         | A1      |
| 2021-01-01   | U2         | A2      |
| 2021-01-01   | U2         | A3      |
| 2021-02-01   | U2         | A1      |
| 2021-02-01   | U2         | A2      |
```

**Answer**

{% code overflow="wrap" %}
```sql
with cte as (
	select account_id, count(distinct(user_id)) as unique_user, MONTH(date_details) as user_month from tablename
	group by account_id, MONTH(date_details)
	)

select a.account_id,month_2,month_1,
cast((month_2/month_1)as float) as growth  from 
(select account_id, unique_user as month_1
from cte where user_month = 1)a
left join
(select account_id, unique_user as month_2
from cte where user_month = 2)b
on (a.account_id = b.account_id)
```
{% endcode %}

</details>

<details>

<summary>[SALESFORCE] Month over Month Revenue</summary>

[**🔫Playground**](https://dbfiddle.uk/?rdbms=sqlserver_2017\&fiddle=72569e574e670b477d2f62fdfc4276ca)

You have 2 tables:

* transactions: date, prod\_id, quantity
* products: prod\_id, price

Calculate the month over month revenue, example month over month revenue for month2 is month2\_Revenue- month1\_Revenue

**Answer**

```sql
with cte as(
	select MONTH(a.date_details) as month, sum(b.price*a.qty) as Rev
	from transactions a
	inner join products b
	on a.prod_id = b.prod_id
	group by MONTH(a.date_details)
	),

	cte2 as(
	select month, Rev, lag(Rev,1) over(order by month) as prev_month
	from cte
	)

select month, (Rev-Prev_month) as extra_rev  from cte2
where 
prev_month is not null
```

</details>

<details>

<summary>[SALESFORCE] Retention Rate</summary>

([Source](https://platform.stratascratch.com/coding/2053-retention-rate?code_type=5\&utm_source=blog\&utm_medium=click\&utm_campaign=YT+description+link))

Find the monthly retention rate of users for each account separately for Dec 2020 and Jan 2021. Retention rate is the percentage of active users an account retains over a given period of time. In this case, assume the user is retained if he/she stays with the app in any future months. For example, if a user was active in Dec 2020 and has activity in any future month, consider them retained for Dec. You can assume all accounts are present in Dec 2020 and Jan 2021. Your output should have the account ID and the Jan 2021 retention rate divided by Dec 2020 retention rate.

_Note: I believe the official solution provided on the website is not correct as of 25-10-2023_

**Answer**

```sql
-- ret rate for jan and dec = active in future/ active in dec
-- ret rate of jan 21 ret rate/ dec 20 ret rate at acc_id level

with cte as(
select a.account_id, a.user_id,dec_active,jan_active,last_actv    from 
(select account_id, user_id
, case when date between '2020-12-01' and '2020-12-31' then 1 else 0 end as dec_active
, case when date between '2021-01-01' and '2021-01-31' then 1 else 0 end as jan_active
from sf_events)a

inner join
(
select user_id, max(date) as last_actv
from sf_events group by user_id) b
on a.user_id = b.user_id),

cte2 as(
select 
account_id
, sum(case when dec_active = 1 and last_actv > '2020-12-31' then 1 else 0 end)/sum(dec_active) *1.0 as dec_retn
, sum(case when jan_active = 1 and last_actv > '2021-01-01' then 1 else 0 end)/sum(jan_active) *1.0 as jan_retn
 from cte
 
group by account_id)

select account_id, jan_retn/nullif(dec_retn,0) * 1.0 as retention from cte2

```

</details>

<details>

<summary>[SALESFORCE] Employee earning more than their manager</summary>

**Reference -** [**Leetcode**](https://leetcode.com/problems/employees-earning-more-than-their-managers/)

Write an SQL query to find the employees who earn more than their managers.

```
| Id | Name  | Salary | ManagerId |
|---:|-------|-------:|----------:|
|  1 | Joe   |  70000 |         3 |
|  2 | Henry |  80000 |         4 |
|  3 | Sam   |  60000 |           |
|  4 | Max   |  90000 |           |
```

Output will be : Joe

**Answer**

{% code overflow="wrap" %}
```sql
with cte as(
	Select a.Name as Employee, b.Name as Manager, a.Salary as Emp_Sal, b.Salary as Man_Salary
	from Employee a
	inner join Employee b
	on a.ManagerId = b.id)

Select Employee from cte where Emp_Sal > Man_Salary
```
{% endcode %}

</details>

<details>

<summary>[Leetcode] Highest Salary in each Department</summary>

**Reference -** [**Leetcode**](https://leetcode.com/problems/department-highest-salary/)

Write an SQL query to find employees who have the highest salary in each of the departments.

(../SQL/images/image3.PNG)

**Answer**

```sql
with cte as(
	select Name, Salary, DepartmentId,
	RANK() over(Partition by DepartmentId order by salary desc) as Rank
	from Employee
)
		    
select b.Name as Department, a.Name as Employee, a.Salary
from cte a
inner join Department b
on a.DepartmentId = b.Id
where a.Rank = 1
```

</details>

<details>

<summary>[AMAZON] Cumulative Sum</summary>

Given a users table, write a query to get the cumulative number of new users added by day, with the total reset every month.

[🔫Playground](https://dbfiddle.uk/?rdbms=sqlserver_2017\&fiddle=516b59f188aaf8c5c1296143d1b13bcd)

**Answer**

{% code overflow="wrap" %}
```sql
Select Created_date
,SUM(Count(Id)) OVER(partition by month(Created_date) order by Created_date) as Total_users
from users
group by Created_date
```
{% endcode %}

</details>

<details>

<summary>Tree Structure Labeling</summary>

[🔫Playground](https://dbfiddle.uk/?rdbms=sqlserver_2019\&fiddle=922326a37527cc50e64fe896c6d70608) Input:

```
| node | parent |
|------|--------|
| 1    | 2      |
| 2    | 5      |
| 3    | 5      |
| 4    | 3      |
| 5    | NULL   |
```

Write SQL such that you label each node as a “leaf”, “inner” or “Root” node, such that for the nodes above the output is:

Output:

```
| node | label |
|------|-------|
| 1    | Leaf  |
| 2    | Inner |
| 3    | Inner |
| 4    | Leaf  |
| 5    | Root  |
```

**Answer**

{% code overflow="wrap" %}
```sql
select node,
case
when parent is null then 'Root'
when node not in (select parent from tree where parent is not null) then 'Leaf'
else 'Inner'
end as label
from tree
```
{% endcode %}

</details>

<details>

<summary>[FACEBOOK] Binning data</summary>

[🔫Playground](https://dbfiddle.uk/?rdbms=sqlserver_2019\&fiddle=813e35800a6e3d955f57ac7e6c7c2e91) Input:

```
| id | length |
|---:|-------:|
|  1 |      4 |
|  2 |      3 |
|  3 |      7 |
|  4 |      8 |
|  5 |      9 |
|  6 |    110 |
|  7 |    113 |
```

Bin the videos into groups of 5 secs each

Output:

```
| bucket  | count |
|---------|------:|
| 0-5     |     2 |
| 5-10    |     3 |
| 110-115 |     2 |
```

Another similar question was asked in Facebook but instead of video length the ask was to write a SQL query to create a histogram of number of comments per user in the month of January 2020. As the approach is similar hence not including it here.

**Answer**

{% code overflow="wrap" %}
```sql
with cte as(
select id, length, ((CAST((FLOOR(length)/5)*5 as varchar)) +'-'+(CAST((FLOOR(length)/5)*5+5 as varchar))) as bucket
from video_view_details
)
select bucket, count(id) as 'count'
from cte
group by bucket
order by len(bucket) asc, bucket desc
```
{% endcode %}

</details>

<details>

<summary>[DROPBOX] Closest SAT Scores</summary>

[🔫Playground](https://dbfiddle.uk/?rdbms=sqlserver_2019\&fiddle=b7d44c3f8ec7caaab70d11fd7502f65f)

Given a table of students and their SAT test scores, write a query to return the two students with the closest test scores with the score difference. Assume a random pick if there are multiple students with the same score difference.

Input:

```
| id | score |
|---:|------:|
|  1 |    40 |
|  2 |    35 |
|  3 |    70 |
|  4 |    80 |
```

Output:

```
| id | other_student | diff |
|---:|--------------:|-----:|
|  1 |             2 |    5 |
```

**Answer**

```sql
with cte as(
select id
  , LEAD(id, 1) over(order by score desc) as other_student
  , score - LEAD(score, 1) over(order by score desc) as diff
from 
score)

select top 1 * from cte
where diff is not null
order by diff
```

</details>

<details>

<summary>[AMAZON] Average Distance between Cities</summary>

[🔫Playground](https://dbfiddle.uk/?rdbms=sqlserver_2017\&fiddle=876bddb9c3e31a222ce95fbb8eef7a00)

You are given a table with varying distances from various cities. How do you find the average distance between each of the pairs of the cities?

```
| scity  | dcity  | distance |
|--------|--------|---------:|
| City A | City B |       30 |
| City A | City B |       32 |
| City B | City A |       29 |
| City A | City C |       40 |
| City C | City A |       41 |
```

Output:

```
| city1  | city2  |         distance |
|--------|--------|-----------------:|
| City A | City C |             40.5 |
| City A | City B | 30.3333333333333 |
```

Another variant of this question is

"Write a query to create a new table, named flight routes, that displays unique pairs of two locations?"

**Answer**

```sql
select 
  (case when scity < dcity then scity else dcity end) city1, 
  (case when scity < dcity then dcity else scity end) city2,
  avg(cast(distance as float)) distance
from tablename 
group by
  (case when scity < dcity then scity else dcity end), 
  (case when scity < dcity then dcity else scity end)
order by avg(cast(distance as float)) desc
```

</details>

<details>

<summary>[AMAZON] Duplicate Rows</summary>

Given a users table, write a query to return only its duplicate rows

**Answer**

Multiple solutions are possible only one approach is given below for reference

Let's assume there are 2 columns: id, name

```sql
SELECT *, COUNT(*) FROM userstable
GROUP BY id, name
HAVING COUNT(*) > 1
```

</details>

<details>

<summary>[INTUIT] Product Average</summary>

**transactions table**

```
|   column   |   type   |
|:----------:|:--------:|
| id         | integer  |
| user_id    | integer  |
| created_at | datetime |
| product_id | integer  |
| quantity   | integer  |
```

**products table**

```
| column |   type  |
|:------:|:-------:|
| id     | integer |
| name   | string  |
| price  | float   |
```

Given a table of transactions and products, write a query to return the product id, product price, and average transaction price of all products with price greater than the average transaction price.

**Answer**

[Source](https://www.interviewquery.com/questions/zipcode-average?ref=question_email)

```sql
with cte as (
select 
    t.product_id, 
    avg(t.quantity * p.price) as avg_trans_price
from transactions t
inner join products p
	on t.product_id = p.id
group by t.product_id
)

select 
    p.id as product_id, 
    p.price as product_price, 
    c.avg_trans_price as avg_price
from products p
inner join cte c
	on p.id = c.product_id
where p.price > c.avg_trans_price
```

</details>

<details>

<summary>[INTUIT] Data Analyst Interview Question</summary>

Given the following tables:

&#x20;<img src="../.gitbook/assets/image (31).png" alt="" data-size="original">&#x20;

&#x20;Where

Experiments is a table in which we store whether a user is part of an experiment and if so whether they are in test or control (assume there is only one test variant per experiment).  The fields are:

●     user\_id - There are many users each of whom can be in many experiments

●     assignment\_ts - timestamp of when the user was allocated to the experiment.  A user is only allocated once per experiment.

●     experiment\_id - An experiment has many users

●     experiment\_assignment - Whether the user is in test or control.  Assignments are immutable and there is only one assignment per user/experiment combo.

&#x20;Subscriptions is a table of subscription related events.  For each user, there will always be a trial start event however there will only be a subscription start event if the user subscribes.  Assume a given user can only have one trial start and at most one subscription start.  The subscription can start at any time after the trial start and times for either event type are captured in event\_ts.

**Questions**

Write queries to produce the following:

1. When did each experiment start?  Use the first instance of an experiment assignment to either test or control for an experiment to equate to when the experiment started.  Results should look like:

&#x20;![](<../.gitbook/assets/image (32).png>)

2. How long did each experiment last, expressed in days?  Assume the last instance of an experiment assignment to test or control for an experiment to equate to when the experiment ended.  Results should look like:

&#x20;![](<../.gitbook/assets/image (33).png>)

3. How many users are in test and control for each experiment?  Result should look like:

![](<../.gitbook/assets/image (34).png>)

4. What is the conversion rate by experiment assignment for each experiment?  A conversion is any user for whom there is a subscription start event in addition to the trial start event (all users have a trial start event).  If a user is in multiple experiments at the same time, it’s ok to count them towards the conversion rate of each experiment.  We also want to only return one row per experiment.  Result should look like:

![](<../.gitbook/assets/image (35).png>)

5\) For each experiment\_id, rank and list first 3 user\_ids who subscribed to the product. Output should look like:

&#x20;![](<../.gitbook/assets/image (36).png>)

</details>

<details>

<summary>[INTUIT] Employer EINs</summary>

🔫[Playground](https://dbfiddle.uk/wXAiFvAe)

We're given a table called _**employers**_ that consists of a _user\_id, year_, and _employer EIN_ label. Users can have multiple employers dictated by the different EIN labels.

Write a query to add a flag to each user if they've added a new employer in the current year.

Example:&#x20;



```
# employer
# 
# user_id    year    employer_ein
# 34323      2018    A 
# 34323      2018    B
# 34323      2018    C
# 34323      2017    F
# 34323      2017    A
# 34323      2017    B
# 
# 86323      2018    A
# 86323      2018    B
# 86323      2018    C
# 86323      2017    B
# 
# 98787      2018    A
# 98787      2018    B
# 98787      2017    B
# 98787      2017    A

# Output
# user_id    year    new_ein_flag
# 34323      2018      1
# 86323      2018      1
# 98787      2018      0 
```

**Answer**

This problem is a little trickier than it looks at the outset

```sql
with cte as
  (
select user_id, ein,
case when year = max(year) over() then 1 else 0 end as 'CY_flg',
case when year = max(year) over() -1 then 1 else 0 end as 'LY_flg'
from users
),

cte2 as(
select user_id, ein,  sum(CY_flg) as 'CY_flg', sum(LY_flg) as 'LY_flg' from cte
group by user_id, ein)

select b.user_id, isnull(newflg,0) as new_ein_count  from
  (select user_id, isnull(count(ein),0) as newflg from cte2
where CY_flg = 1 and Ly_flg = 0
  group by user_id)a
right join
(select distinct(user_id) from users) b
on a.user_id = b.user_id
```

</details>

<details>

<summary>[FACEBOOK] Distribution of User Posts</summary>

Given a `users` table and a `posts` table, write a SQL query to find the distribution of post counts across all users (i.e., the number of users with 0 posts, 1 post, 2 posts, and so on).

**`users`**

| Column | Type |
|---|---|
| `user_id` | `integer` |
| `date` | `datetime` |

**`posts`**

| Column | Type |
|---|---|
| `post_id` | `integer` |
| `user_id` | `integer` |
| `body` | `string` |
| `date` | `datetime` |

**Answer**

Build the histogram in two stages:

1. **Count posts per user (`LEFT JOIN`):** Start from `users` so inactive users with zero rows in `posts` are not dropped. Use `COUNT(p.post_id)` rather than `COUNT(*)` because `COUNT(column)` ignores `NULL`s and returns `0` for unmatched users (whereas `COUNT(*)` would return `1`).
2. **Aggregate users per bucket:** Group the CTE output by `post_count` and count `user_id` to get the frequency distribution.

**Toy example:** If `users` has `{u1, u2, u3}` and `posts` has 2 posts by `u1` and none by `u2` or `u3`, the CTE produces `(u1, 2), (u2, 0), (u3, 0)`, and the final query returns `post_count=0 -> user_count=2` and `post_count=2 -> user_count=1`.

```sql
WITH user_post_counts AS (
    SELECT
        u.user_id,
        COUNT(p.post_id) AS post_count
    FROM users u
    LEFT JOIN posts p
        ON u.user_id = p.user_id
    GROUP BY u.user_id
)
SELECT
    post_count,
    COUNT(user_id) AS user_count
FROM user_post_counts
GROUP BY post_count
ORDER BY post_count;
```

</details>

<details>

<summary>[SNAPCHAT] Daily Cohorts</summary>

Given a `users` table recording user signups and a `sessions` table tracking user activity sessions, write a SQL query to compute the active user count for each daily signup cohort.

**`sessions`**

| Column | Type |
|---|---|
| `session_id` | `integer` |
| `user_id` | `integer` |
| `date` | `datetime` |

**`users`**

| Column | Type |
|---|---|
| `user_id` | `integer` |
| `email` | `string` |
| `date` | `datetime` |

**Answer**

Build the cohort summary in two steps:

1. **Preserve every signup cohort (`LEFT JOIN`):** Group `users` by `CAST(u.date AS DATE)` and `LEFT JOIN` `sessions` on `user_id` so cohorts whose users never logged a session still appear with `active_users = 0`.
2. **Deduplicate multiple sessions per user:** Use `COUNT(DISTINCT u.user_id)` and `COUNT(DISTINCT s.user_id)` so a registered user with 5 sessions counts as `1` active user rather than `5`.

**Toy example:** On `2024-01-01`, users `u1` (2 sessions) and `u2` (0 sessions) sign up. The join emits `(2024-01-01, u1, s1)`, `(2024-01-01, u1, s2)`, `(2024-01-01, u2, NULL)`, yielding `registered_users = 2` and `active_users = 1`.

```sql
SELECT
    CAST(u.date AS DATE) AS cohort_date,
    COUNT(DISTINCT u.user_id) AS registered_users,
    COUNT(DISTINCT s.user_id) AS active_users
FROM users u
LEFT JOIN sessions s
    ON u.user_id = s.user_id
GROUP BY CAST(u.date AS DATE)
ORDER BY cohort_date;
```

If daily cohort activity over subsequent session dates is needed, group by both `CAST(u.date AS DATE)` and `CAST(s.date AS DATE)` (using an `INNER JOIN` on `user_id`) and count `DISTINCT s.user_id`.

</details>

<details>

<summary>[UBER] Cumulative Spend by Product</summary>

Given a `total_transactions` table of customer orders, write a SQL query to compute the running cumulative spend for each product in chronological order.

**`total_transactions`**

| Column | Type |
|---|---|
| `order_id` | `integer` |
| `user_id` | `integer` |
| `product_id` | `string` |
| `spend` | `float` |
| `date` | `datetime` |

**Answer**

Use a running window sum partitioned by product:

1. **`PARTITION BY product_id`:** Reset the running total for each separate product.
2. **`ORDER BY date, order_id`:** Accumulate rows chronologically within each product, using `order_id` as a tie-breaker. Without `order_id`, SQL's default frame (`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`) combines peer rows sharing the same `date` into identical totals rather than stepping row by row.

**Toy example:** For `product_id = 10` with orders `(order 1, Jan 1, spend = 20)`, `(order 2, Jan 1, spend = 15)`, `(order 3, Jan 2, spend = 30)`, the running total outputs `20 -> 35 -> 65`. Without `order_id`, both Jan 1 rows would show `35`.

```sql
SELECT
    order_id,
    product_id,
    date,
    spend,
    SUM(spend) OVER (
        PARTITION BY product_id
        ORDER BY date, order_id
    ) AS cumulative_spend
FROM total_transactions
ORDER BY product_id, date, order_id;
```

</details>

<details>

<summary>[FACEBOOK] App Click-Through Rate (2019)</summary>

Given an `events` table logging app impressions and clicks, write a SQL query to calculate the click-through rate (CTR, as a percentage) for each app during 2019.

**`events`**

| Column | Type |
|---|---|
| `app_id` | `integer` |
| `event_id` | `string` (`"impression"`, `"click"`) |
| `timestamp` | `datetime` |

**Answer**

By definition, percentage click-through rate is:

$$\text{CTR (\%)} = 100 \times \frac{\text{clicks}}{\text{impressions}}$$

Compute this per app in three steps:

1. **Filter to 2019 (`>= '2019-01-01'` and `< '2020-01-01'`):** A half-open interval captures every timestamp on `2019-12-31` accurately without relying on `YEAR(...)`, which often disables index usage.
2. **Count clicks and impressions with conditional aggregation:** `SUM(CASE WHEN event_id = 'click' THEN 1 ELSE 0 END)` computes clicks per app without a self-join, and similarly for impressions.
3. **Avoid integer truncation and division by zero:** Multiplying by `100.0` forces floating-point division (otherwise `3 / 120` evaluates to `0` in SQL integer math), and `NULLIF(..., 0)` returns `NULL` instead of raising an error if an app has zero impressions.

**Toy example:** If `app_id = 1` logs `3` clicks and `120` impressions in 2019, `100.0 * 3 / 120 = 2.5`, and `ROUND(..., 2)` outputs `2.50`.

```sql
SELECT
    app_id,
    ROUND(
        100.0 * SUM(CASE WHEN event_id = 'click' THEN 1 ELSE 0 END)
        / NULLIF(SUM(CASE WHEN event_id = 'impression' THEN 1 ELSE 0 END), 0),
        2
    ) AS ctr_pct
FROM events
WHERE timestamp >= '2019-01-01'
  AND timestamp < '2020-01-01'
GROUP BY app_id
ORDER BY app_id;
```

</details>

<details>

<summary>[ROBINHOOD] Top 3 Cities by Completed Orders</summary>

Given `trades` and `users` tables, write a SQL query to find the top 3 cities with the largest number of completed orders.

**`trades`**

| Column | Type |
|---|---|
| `order_id` | `integer` |
| `user_id` | `integer` |
| `symbol` | `string` (e.g., `"NFLX"`, `"FB"`) |
| `price` | `float` |
| `quantity` | `integer` |
| `side` | `string` (`"buy"`, `"sell"`) |
| `status` | `string` (`"complete"`, `"cancelled"`) |
| `timestamp` | `datetime` |

**`users`**

| Column | Type |
|---|---|
| `user_id` | `integer` |
| `city` | `string` |
| `email` | `string` |
| `signup_date` | `datetime` |

**Answer**

Find the top 3 cities in three steps:

1. **Attach city labels (`INNER JOIN`):** Join `trades` to `users` on `user_id` (every trade belongs to a user whose `city` lives in `users`).
2. **Keep completed orders only (`WHERE t.status = 'complete'`):** Filter out cancelled or pending trades *before* aggregating (`WHERE`, not `HAVING`, avoids wasted grouping work).
3. **Count and take the top 3 (`GROUP BY` + `ORDER BY ... DESC LIMIT 3`):** Count matching `order_id`s per city and return the top three.

**Toy example:** Suppose trades belong to NYC (`2` complete, `1` cancelled), SF (`3` complete), Austin (`1` complete), and Boston (`2` complete). After filtering out NYC's cancelled trade, counts are SF=`3`, NYC=`2`, Boston=`2`, Austin=`1`. `LIMIT 3` returns 3 rows (one of NYC/Boston may be arbitrary on a tie—use the `DENSE_RANK()` variant below if ties for 3rd place must all be kept).

```sql
SELECT
    u.city,
    COUNT(t.order_id) AS completed_orders
FROM trades t
INNER JOIN users u
    ON t.user_id = u.user_id
WHERE t.status = 'complete'
GROUP BY u.city
ORDER BY completed_orders DESC
LIMIT 3;
```

If ties for third place should all be included, rank cities using `DENSE_RANK() OVER (ORDER BY COUNT(t.order_id) DESC)` in a CTE and filter where `city_rank <= 3`.

</details>

<details>

<summary>[FACEBOOK] Monthly Active User Retention</summary>

Given a `user_actions` table recording user activity events, write a SQL query to measure month-over-month active user retention.

**`user_actions`**

| Column | Type |
|---|---|
| `user_id` | `integer` |
| `event_id` | `string` (`"sign-in"`, `"like"`, `"comment"`) |
| `timestamp` | `datetime` |

**Answer**

First deduplicate `user_actions` to distinct `(user_id, activity_month)` pairs using `DATE_TRUNC('month', timestamp)` (PostgreSQL/ANSI syntax). Then self-join each active user-month against the previous calendar month (`prev.activity_month + INTERVAL '1 month'`) to count how many users in month $$m$$ were also active in month $$m - 1$$, and divide by the previous month's MAU using `NULLIF(..., 0)` to guard against missing prior months or zero denominators.

**Step-by-step walk-through:**
1. **`monthly_active` CTE:** Truncate every event timestamp to the first day of its month and `SELECT DISTINCT` so a user with 20 likes in January counts once for January.
2. **`monthly_summary` CTE:** `LEFT JOIN` `monthly_active` (`curr`) to itself (`prev`) matching the same `user_id` and `curr.activity_month = prev.activity_month + 1 month`. `COUNT(curr.user_id)` gives the current month's MAU; `COUNT(prev.user_id)` counts only users who were also active the prior month.
3. **Final `SELECT`:** Join `monthly_summary` to its prior month row (`prev_m`) so you can divide `retained_users` by `prev_m.mau` (the denominator of month-over-month retention).

```sql
WITH monthly_active AS (
    SELECT DISTINCT
        user_id,
        CAST(DATE_TRUNC('month', timestamp) AS DATE) AS activity_month
    FROM user_actions
),
monthly_summary AS (
    SELECT
        curr.activity_month,
        COUNT(curr.user_id) AS mau,
        COUNT(prev.user_id) AS retained_users
    FROM monthly_active curr
    LEFT JOIN monthly_active prev
        ON curr.user_id = prev.user_id
       AND curr.activity_month = CAST(prev.activity_month + INTERVAL '1 month' AS DATE)
    GROUP BY curr.activity_month
)
SELECT
    m.activity_month,
    m.mau,
    m.retained_users,
    ROUND(
        100.0 * m.retained_users / NULLIF(prev_m.mau, 0),
        2
    ) AS retention_rate_pct
FROM monthly_summary m
LEFT JOIN monthly_summary prev_m
    ON m.activity_month = CAST(prev_m.activity_month + INTERVAL '1 month' AS DATE)
ORDER BY m.activity_month;
```

</details>
