---
description: Practice real SQL interview problems with step-by-step solutions covering window functions, self-joins, retention cohorts, and complex aggregations.
---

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

![Problems: image (29](<../.gitbook/assets/image (29).png>)

Where

Experiments is a table in which we store whether a user is part of an experiment and if so whether they are in test or control (assume there is only one test variant per experiment). The fields are:

● user\_id - There are many users each of whom can be in many experiments

● assignment\_ts - timestamp of when the user was allocated to the experiment. A user is only allocated once per experiment.

● experiment\_id - An experiment has many users

● experiment\_assignment - Whether the user is in test or control. Assignments are immutable and there is only one assignment per user/experiment combo.

Subscriptions is a table of subscription related events. For each user, there will always be a trial start event however there will only be a subscription start event if the user subscribes. Assume a given user can only have one trial start and at most one subscription start. The subscription can start at any time after the trial start and times for either event type are captured in event\_ts.

**Questions**

Write queries to produce the following:

1. When did each experiment start? Use the first instance of an experiment assignment to either test or control for an experiment to equate to when the experiment started. Results should look like:

![Problems: image (30](<../.gitbook/assets/image (30).png>)

2. How long did each experiment last, expressed in days? Assume the last instance of an experiment assignment to test or control for an experiment to equate to when the experiment ended. Results should look like:

![Problems: image (31](<../.gitbook/assets/image (31).png>)

3. How many users are in test and control for each experiment? Result should look like:

![Problems: image (32](<../.gitbook/assets/image (32).png>)

4. What is the conversion rate by experiment assignment for each experiment? A conversion is any user for whom there is a subscription start event in addition to the trial start event (all users have a trial start event). If a user is in multiple experiments at the same time, it’s ok to count them towards the conversion rate of each experiment. We also want to only return one row per experiment. Result should look like:

![Problems: image (33](<../.gitbook/assets/image (33).png>)

5\) For each experiment\_id, rank and list first 3 user\_ids who subscribed to the product. Output should look like:

![Problems: image (34](<../.gitbook/assets/image (34).png>)

</details>

<details>

<summary>[INTUIT] Employer EINs</summary>

🔫[Playground](https://dbfiddle.uk/wXAiFvAe)

We're given a table called _**employers**_ that consists of a _user\_id, year_, and _employer EIN_ label. Users can have multiple employers dictated by the different EIN labels.

Write a query to add a flag to each user if they've added a new employer in the current year.

Example:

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

| Column    | Type       |
| --------- | ---------- |
| `user_id` | `integer`  |
| `date`    | `datetime` |

**`posts`**

| Column    | Type       |
| --------- | ---------- |
| `post_id` | `integer`  |
| `user_id` | `integer`  |
| `body`    | `string`   |
| `date`    | `datetime` |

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

| Column       | Type       |
| ------------ | ---------- |
| `session_id` | `integer`  |
| `user_id`    | `integer`  |
| `date`       | `datetime` |

**`users`**

| Column    | Type       |
| --------- | ---------- |
| `user_id` | `integer`  |
| `email`   | `string`   |
| `date`    | `datetime` |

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

| Column       | Type       |
| ------------ | ---------- |
| `order_id`   | `integer`  |
| `user_id`    | `integer`  |
| `product_id` | `string`   |
| `spend`      | `float`    |
| `date`       | `datetime` |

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

| Column      | Type                                 |
| ----------- | ------------------------------------ |
| `app_id`    | `integer`                            |
| `event_id`  | `string` (`"impression"`, `"click"`) |
| `timestamp` | `datetime`                           |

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

| Column      | Type                                   |
| ----------- | -------------------------------------- |
| `order_id`  | `integer`                              |
| `user_id`   | `integer`                              |
| `symbol`    | `string` (e.g., `"NFLX"`, `"FB"`)      |
| `price`     | `float`                                |
| `quantity`  | `integer`                              |
| `side`      | `string` (`"buy"`, `"sell"`)           |
| `status`    | `string` (`"complete"`, `"cancelled"`) |
| `timestamp` | `datetime`                             |

**`users`**

| Column        | Type       |
| ------------- | ---------- |
| `user_id`     | `integer`  |
| `city`        | `string`   |
| `email`       | `string`   |
| `signup_date` | `datetime` |

**Answer**

Find the top 3 cities in three steps:

1. **Attach city labels (`INNER JOIN`):** Join `trades` to `users` on `user_id` (every trade belongs to a user whose `city` lives in `users`).
2. **Keep completed orders only (`WHERE t.status = 'complete'`):** Filter out cancelled or pending trades _before_ aggregating (`WHERE`, not `HAVING`, avoids wasted grouping work).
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

| Column      | Type                                          |
| ----------- | --------------------------------------------- |
| `user_id`   | `integer`                                     |
| `event_id`  | `string` (`"sign-in"`, `"like"`, `"comment"`) |
| `timestamp` | `datetime`                                    |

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

<details>

<summary>[NYT] Laptop vs. Mobile Viewership</summary>

Given a `viewership` table tracking content views across three device types (`"laptop"`, `"tablet"`, and `"phone"`), define `"mobile"` viewership as the combined count of `"tablet"` and `"phone"` views. Write a SQL query comparing total laptop views against total mobile views.

**`viewership`**

| Column        | Type                                         |
| ------------- | -------------------------------------------- |
| `user_id`     | `integer`                                    |
| `device_type` | `string` (`"laptop"`, `"tablet"`, `"phone"`) |
| `view_time`   | `datetime`                                   |

**Answer**

No `GROUP BY` gymnastics required here—**conditional aggregation** (`SUM(CASE WHEN ... THEN 1 ELSE 0 END)`) turns row categories directly into side-by-side summary columns in a single scan of the table:

1. **Count laptop views:** Give every `"laptop"` row a `1` and everything else a `0`, then sum.
2. **Count mobile views:** Give every `"tablet"` or `"phone"` row a `1` and everything else a `0`, then sum. (In PostgreSQL, `COUNT(*) FILTER (WHERE device_type = 'laptop')` is an equally clean shorthand!)

**Toy example:** With views `(u1, laptop)`, `(u2, phone)`, `(u3, tablet)`, `(u4, phone)`, the query sums `[1, 0, 0, 0]` for laptops (`1`) and `[0, 1, 1, 1]` for mobile (`3`).

```sql
SELECT
    SUM(CASE WHEN device_type = 'laptop' THEN 1 ELSE 0 END) AS laptop_views,
    SUM(CASE WHEN device_type IN ('tablet', 'phone') THEN 1 ELSE 0 END) AS mobile_views
FROM viewership;
```

</details>

<details>

<summary>[EBAY] Top 10 High-Spending Customers by Product Count</summary>

Given a `user_transactions` table of customer orders, find the top 10 customers who ordered the highest total number of products, considering **only** customers whose cumulative spend is at least $1,000.

**`user_transactions`**

| Column           | Type       |
| ---------------- | ---------- |
| `transaction_id` | `integer`  |
| `product_id`     | `integer`  |
| `user_id`        | `integer`  |
| `spend`          | `float`    |
| `trans_date`     | `datetime` |

**Answer**

Think of this as a two-part club bouncer problem: first check if a customer's total spend clears the $1,000 VIP minimum, _then_ rank the VIPs by how many products they bought.

1. **Aggregate per customer (`GROUP BY user_id`):** Compute `COUNT(product_id)` (or `COUNT(DISTINCT product_id)` if the interviewer defines "highest number of products" as unique items rather than total line items—always good to clarify!).
2. **Enforce the spend threshold (`HAVING SUM(spend) >= 1000`):** Because total spend is an _aggregate_ across all of a user's transactions, it belongs in `HAVING`, never `WHERE`! Watch the wording too: "at least $1,000" means `>= 1000`, not `> 1000`.
3. **Sort and limit (`ORDER BY product_count DESC LIMIT 10`):** Return the top 10 qualifying customers. _(Note: Since the table only provides `user_id`, return `user_id`; if a `users` table with customer names were provided, you'd join on `user_id`.)_

**Toy example:** User `101` spends `\$600 + \$450 = \$1,050` across `2` items (qualifies), User `102` spends `\$900` across `5` items (filtered out by `HAVING`), and User `103` spends `\$1,000` across `4` items (qualifies and ranks ahead of `101`).

```sql
SELECT
    user_id,
    COUNT(product_id) AS product_count
FROM user_transactions
GROUP BY user_id
HAVING SUM(spend) >= 1000
ORDER BY product_count DESC
LIMIT 10;
```

</details>

<details>

<summary>[TWITTER] Histogram of Tweets (2020)</summary>

Given a `tweets` table, write a SQL query to build a histogram showing how many users posted 1 tweet, 2 tweets, 3 tweets, etc., during the year 2020.

**`tweets`**

| Column       | Type       |
| ------------ | ---------- |
| `tweet_id`   | `integer`  |
| `user_id`    | `integer`  |
| `msg`        | `string`   |
| `tweet_date` | `datetime` |

**Answer**

Unlike the `[FACEBOOK] Distribution of User Posts` problem (which `LEFT JOIN`s a `users` table so 0-post users appear in bucket `0`), here we only have `tweets`, so we only count users who actually tweeted in 2020.

1. **Filter to 2020 safely:** Because `tweet_date` is a `datetime`, avoid `BETWEEN '2020-01-01' AND '2020-12-31'`—that secretly stops at midnight on Dec 31 and drops every tweet posted during New Year's Eve! Use the half-open interval `tweet_date >= '2020-01-01' AND tweet_date < '2021-01-01'`.
2. **Count tweets per user in a CTE (`user_tweet_counts`):** `GROUP BY user_id` and count `tweet_id`.
3. **Build the histogram:** Group the CTE by `tweet_bucket` (`tweet_count`) and count how many users fall into each bucket.

**Toy example:** If in 2020 user `u1` tweeted twice, `u2` tweeted twice, and `u3` tweeted once, the CTE emits `(u1, 2)`, `(u2, 2)`, `(u3, 1)`, and the final histogram returns `tweet_bucket = 1 -> users_num = 1` and `tweet_bucket = 2 -> users_num = 2`.

```sql
WITH user_tweet_counts AS (
    SELECT
        user_id,
        COUNT(tweet_id) AS tweet_bucket
    FROM tweets
    WHERE tweet_date >= '2020-01-01'
      AND tweet_date < '2021-01-01'
    GROUP BY user_id
)
SELECT
    tweet_bucket,
    COUNT(user_id) AS users_num
FROM user_tweet_counts
GROUP BY tweet_bucket
ORDER BY tweet_bucket ASC;
```

</details>

<details>

<summary>[STITCH FIX] Repeat Product Purchases Across Multiple Days</summary>

Given a `purchases` table, find the number of unique users who bought the **same** product on two or more **different calendar days**.

**`purchases`**

| Column          | Type       |
| --------------- | ---------- |
| `purchase_id`   | `integer`  |
| `user_id`       | `integer`  |
| `product_id`    | `integer`  |
| `quantity`      | `integer`  |
| `price`         | `float`    |
| `purchase_time` | `datetime` |

**Answer**

The sneaky trap here is buying the same product _twice on the same afternoon_—that shouldn't count! We specifically need at least 2 distinct _dates_ for the same `(user_id, product_id)` pair.

1. **Group by `(user_id, product_id)`:** Strip the clock time off `purchase_time` using `CAST(purchase_time AS DATE)`.
2. **Keep pairs spanning multiple days (`HAVING COUNT(DISTINCT CAST(purchase_time AS DATE)) >= 2`):** Any user-product pair appearing on 2+ separate dates survives.
3. **Count distinct users:** A super-fan who bought _both_ blue jeans and white sneakers on multiple days should only count as `1` user, so wrap the outer count in `COUNT(DISTINCT user_id)`.

_(Watch out: A common buggy shortcut uses `RANK()` ordered by date and filters `rank = 2`—if a user buys the same product twice on Day 1 and once on Day 2, `RANK()` assigns `1, 1, 3` and skips `2` completely! `COUNT(DISTINCT date) >= 2` or `DENSE_RANK() = 2` avoids that trap cleanly.)_

**Toy example:** User `u1` buys product `p10` twice on `2024-03-01` (1 distinct day $$\to$$ excluded). User `u2` buys `p20` on `2024-03-01` and again on `2024-03-05` (2 distinct days $$\to$$ included). Result: `1` repeat user.

```sql
WITH repeat_product_users AS (
    SELECT
        user_id
    FROM purchases
    GROUP BY user_id, product_id
    HAVING COUNT(DISTINCT CAST(purchase_time AS DATE)) >= 2
)
SELECT
    COUNT(DISTINCT user_id) AS repeat_users
FROM repeat_product_users;
```

</details>

<details>

<summary>[LINKEDIN] Companies with Duplicate Job Listings</summary>

Given a `job_listings` table, count how many companies have posted duplicate job listings—defined as two or more postings from the same company with identical `title` and `description`.

**`job_listings`**

| Column        | Type       |
| ------------- | ---------- |
| `job_id`      | `integer`  |
| `company_id`  | `integer`  |
| `title`       | `string`   |
| `description` | `string`   |
| `post_date`   | `datetime` |

**Answer**

Instead of overcomplicating this with self-joins, let `GROUP BY` and `HAVING` do the heavy lifting:

1. **Find duplicate listing groups (`duplicate_jobs` CTE):** Group by `(company_id, title, description)` and keep only groups where `COUNT(*) > 1` (meaning at least two rows share the exact same company, title, and description).
2. **Count unique companies:** What if one enthusiastic company posted _three_ duplicate Data Scientist listings and _two_ duplicate Analyst listings? `COUNT(DISTINCT company_id)` ensures that company is counted once, not twice.

**Toy example:** Company `1` posts `"Data Scientist"` twice with the same description, and Company `2` posts `"Data Scientist"` and `"ML Engineer"`. Only `(1, "Data Scientist", ...)` has `COUNT(*) = 2 > 1`, so the output is `1`.

```sql
WITH duplicate_jobs AS (
    SELECT
        company_id
    FROM job_listings
    GROUP BY company_id, title, description
    HAVING COUNT(*) > 1
)
SELECT
    COUNT(DISTINCT company_id) AS duplicate_companies
FROM duplicate_jobs;
```

</details>

<details>

<summary>[ETSY] Customers Whose First Transaction Was $50 or More</summary>

Given a `user_transactions` table, return all customers (`user_id`) whose very first chronological purchase had a `spend` of $50 or more.

**`user_transactions`**

| Column             | Type       |
| ------------------ | ---------- |
| `transaction_id`   | `integer`  |
| `product_id`       | `integer`  |
| `user_id`          | `integer`  |
| `spend`            | `float`    |
| `transaction_date` | `datetime` |

**Answer**

Whenever a question asks for a user's _first_ (or _latest_, or _Nth_) event, `ROW_NUMBER()` is your best friend:

1. **Number each user's transactions (`ranked_transactions` CTE):** Partition by `user_id` and sort by `transaction_date ASC, transaction_id ASC` (adding `transaction_id` breaks ties deterministically if two purchases share an identical timestamp).
2. **Filter to the first purchase and check spend:** Keep only `tx_rank = 1` AND `spend >= 50.0`. _(Crucial detail: Do **not** filter `spend >= 50` inside the CTE! Otherwise a user whose first purchase was $10 and second purchase was $80 would see their $80 purchase promoted to rank `1`!)_

**Toy example:** User `u1` spends `\$20` on Jan 1 and `\$100` on Jan 5 (`tx_rank = 1` has `\$20 < 50` $$\to$$ excluded). User `u2` spends `\$65` on Jan 2 (`tx_rank = 1` has `\$65 >= 50` $$\to$$ included).

```sql
WITH ranked_transactions AS (
    SELECT
        user_id,
        spend,
        ROW_NUMBER() OVER (
            PARTITION BY user_id
            ORDER BY transaction_date ASC, transaction_id ASC
        ) AS tx_rank
    FROM user_transactions
)
SELECT
    user_id
FROM ranked_transactions
WHERE tx_rank = 1
  AND spend >= 50.0
ORDER BY user_id;
```

</details>

<details>

<summary>[TWITTER] 7-Day Rolling Average of Tweets</summary>

Given a `tweets` table logging every tweet posted over time, calculate each user's 7-day rolling average tweet count for every date they tweeted.

**`tweets`**

| Column       | Type       |
| ------------ | ---------- |
| `tweet_id`   | `integer`  |
| `msg`        | `string`   |
| `user_id`    | `integer`  |
| `tweet_date` | `datetime` |

**Answer**

First aggregate raw tweets down to **one row per `(user_id, tweet_day)`**, and then apply a rolling window average!

1. **Daily counts per user (`daily_tweets` CTE):** Truncate `tweet_date` to `DATE` and count `tweet_id` per `(user_id, tweet_day)`.
2. **Compute the 7-day rolling average:**
   * **Option A (PostgreSQL `RANGE` over 7 calendar days):** `RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW` averages only over days that actually fall within `[tweet_day - 6, tweet_day]`—even if the user skipped a few days!
   * **Option B (`ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`):** Averages the current active row plus the 6 previous _active rows_ (assuming no missing days, or after joining to a calendar date spine filled with `0`s).

**Toy example:** User `u1` posts `3` tweets on Jan 1, `5` on Jan 2, and `4` on Jan 3. On Jan 1 the rolling average is `3.00`, on Jan 2 it's `(3 + 5) / 2 = 4.00`, and on Jan 3 it's `(3 + 5 + 4) / 3 = 4.00`.

```sql
WITH daily_tweets AS (
    SELECT
        user_id,
        CAST(tweet_date AS DATE) AS tweet_day,
        COUNT(tweet_id) AS tweet_count
    FROM tweets
    GROUP BY user_id, CAST(tweet_date AS DATE)
)
SELECT
    user_id,
    tweet_day,
    ROUND(
        AVG(tweet_count) OVER (
            PARTITION BY user_id
            ORDER BY tweet_day
            RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW
        ),
        2
    ) AS rolling_avg_7d
FROM daily_tweets
ORDER BY user_id, tweet_day;
```

_(Tip: Mention to your interviewer that if days with zero tweets should drag the denominator to `7`—i.e., `SUM / 7` over every calendar date—you'd generate a daily date series per user with `GENERATE_SERIES` and `COALESCE(..., 0)` first.)_

</details>

<details>

<summary>[UBER] Third Transaction of Every User</summary>

Given a `transactions` table of user rides/orders, write a SQL query to retrieve the third chronological transaction for every user (skipping users who have fewer than three transactions).

**`transactions`**

| Column             | Type       |
| ------------------ | ---------- |
| `user_id`          | `integer`  |
| `spend`            | `float`    |
| `transaction_date` | `datetime` |

**Answer**

Classic window-function warm-up! Because SQL forbids window functions inside a `WHERE` clause, wrap the numbering step in a CTE first:

1. **Number each user's transactions (`numbered_tx` CTE):** Use `ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY transaction_date ASC)` so each user's timeline starts at `1, 2, 3, ...`.
2. **Pick the 3rd row:** Filter `WHERE tx_num = 3`. Users with only 1 or 2 rides never reach `3`, so they're naturally excluded.

**Toy example:** User `u1` has transactions on Jan 1 (`\$12`), Jan 3 (`\$18`), and Jan 9 (`\$25`); User `u2` only has one on Jan 2 (`\$15`). Only `(u1, 25, Jan 9)` has `tx_num = 3`.

```sql
WITH numbered_tx AS (
    SELECT
        user_id,
        spend,
        transaction_date,
        ROW_NUMBER() OVER (
            PARTITION BY user_id
            ORDER BY transaction_date ASC
        ) AS tx_num
    FROM transactions
)
SELECT
    user_id,
    spend,
    transaction_date
FROM numbered_tx
WHERE tx_num = 3
ORDER BY user_id;
```

</details>

<details>

<summary>[AMAZON] Top 3 Highest-Grossing Items per Category (2020)</summary>

Given a `product_spend` table, identify the top 3 highest-grossing products within each product category during the year 2020.

**`product_spend`**

| Column             | Type       |
| ------------------ | ---------- |
| `transaction_id`   | `integer`  |
| `category_id`      | `integer`  |
| `product_id`       | `integer`  |
| `user_id`          | `integer`  |
| `spend`            | `float`    |
| `transaction_date` | `datetime` |

**Answer**

Solve this cleanly in two stacked CTEs—aggregate first, rank second:

1. **Total 2020 spend per `(category_id, product_id)`:** Filter `transaction_date >= '2020-01-01' AND transaction_date < '2021-01-01'` and sum `spend`.
2. **Rank within each category:** Use `DENSE_RANK()` (or `RANK()`, depending on tie-handling preference) `OVER (PARTITION BY category_id ORDER BY total_spend DESC)`.
3. **Keep the podium finishers:** Filter `WHERE spend_rank <= 3` and sort nicely by `category_id ASC, spend_rank ASC`.

**Toy example:** In `category_id = 1`, products earn `p1 = \$500`, `p2 = \$350`, `p3 = \$200`, `p4 = \$100`. Ranks are `1, 2, 3, 4`, so `p1`, `p2`, and `p3` are returned.

```sql
WITH product_totals_2020 AS (
    SELECT
        category_id,
        product_id,
        SUM(spend) AS total_spend
    FROM product_spend
    WHERE transaction_date >= '2020-01-01'
      AND transaction_date < '2021-01-01'
    GROUP BY category_id, product_id
),
ranked_products AS (
    SELECT
        category_id,
        product_id,
        total_spend,
        DENSE_RANK() OVER (
            PARTITION BY category_id
            ORDER BY total_spend DESC
        ) AS spend_rank
    FROM product_totals_2020
)
SELECT
    category_id,
    product_id,
    total_spend,
    spend_rank
FROM ranked_products
WHERE spend_rank <= 3
ORDER BY category_id ASC, spend_rank ASC, product_id ASC;
```

</details>

<details>

<summary>[WALMART] Users and Products on Their Latest Transaction Date</summary>

Given a `user_transactions` table, bucket users by their **most recent** transaction date and return, for each date, the number of users whose latest purchase happened on that date along with the total number of products they bought on that date.

**`user_transactions`**

| Column             | Type       |
| ------------------ | ---------- |
| `transaction_id`   | `integer`  |
| `product_id`       | `integer`  |
| `user_id`          | `integer`  |
| `spend`            | `float`    |
| `transaction_date` | `datetime` |

**Answer**

Notice the nuance: a user might buy **three** items on their latest shopping day! If you used `ROW_NUMBER()`, you'd accidentally keep only 1 of those 3 items and undercount `total_products`. Using `RANK()` (or `DENSE_RANK()`) on the _date_ keeps **all** rows from that user's latest date!

1. **Rank each user's shopping days (`latest_user_tx` CTE):** Cast `transaction_date` to `DATE` and apply `RANK() OVER (PARTITION BY user_id ORDER BY CAST(transaction_date AS DATE) DESC)`. Every item bought on a user's newest date gets `date_rank = 1`.
2. **Aggregate by date:** Filter `WHERE date_rank = 1`, group by `tx_date`, and return `COUNT(DISTINCT user_id)` and `COUNT(product_id)`.

**Toy example:** User `u1` buys 1 item on Jan 1 and 3 items on Jan 10. User `u2` buys 2 items on Jan 10. Both users' `date_rank = 1` date is Jan 10, yielding `(2024-01-10, num_users = 2, total_products = 5)`.

```sql
WITH latest_user_tx AS (
    SELECT
        CAST(transaction_date AS DATE) AS tx_date,
        user_id,
        product_id,
        RANK() OVER (
            PARTITION BY user_id
            ORDER BY CAST(transaction_date AS DATE) DESC
        ) AS date_rank
    FROM user_transactions
)
SELECT
    tx_date AS transaction_date,
    COUNT(DISTINCT user_id) AS num_users,
    COUNT(product_id) AS total_products
FROM latest_user_tx
WHERE date_rank = 1
GROUP BY tx_date
ORDER BY tx_date DESC;
```

</details>

<details>

<summary>[TWITTER] Existing Users Not Following Any Top 100 Topic</summary>

Given `user_topics` (which records when users followed topics) and `topic_rankings` (daily topic popularity rankings), write a SQL query to find all users who existed as of `'2021-01-01'` and did **not** follow any of the top 100 topics ranked on `'2021-01-01'`.

**`user_topics`**

| Column        | Type       |
| ------------- | ---------- |
| `user_id`     | `integer`  |
| `topic_id`    | `integer`  |
| `follow_date` | `datetime` |

**`topic_rankings`**

| Column         | Type       |
| -------------- | ---------- |
| `topic_id`     | `integer`  |
| `ranking`      | `integer`  |
| `ranking_date` | `datetime` |

**Answer**

Think of this as basic set subtraction: **(All users existing on `2021-01-01`) minus (Users following at least one Top-100 topic on `2021-01-01`)**.

1. **Pull the Top 100 topics for `2021-01-01` (`top_100_topics` CTE):** Filter `CAST(ranking_date AS DATE) = '2021-01-01'` and `ranking <= 100`.
2. **Subtract via `EXCEPT` (PostgreSQL/ANSI equivalent of Oracle's `MINUS`):**
   * Top query: all `DISTINCT user_id` with `follow_date < '2021-01-02'` (captures everyone who had followed at least one topic by end of `2021-01-01`).
   * Bottom query: users from that same set who join to `top_100_topics` on `topic_id`.

**Toy example:** On `2021-01-01`, Top-100 topics are `{10, 20}`. User `u1` follows `{10, 500}` (excluded because `10` is Top-100), and User `u2` follows `{500, 600}` (returned!).

```sql
WITH top_100_topics AS (
    SELECT
        topic_id
    FROM topic_rankings
    WHERE CAST(ranking_date AS DATE) = '2021-01-01'
      AND ranking <= 100
)
SELECT DISTINCT
    user_id
FROM user_topics
WHERE follow_date < '2021-01-02'

EXCEPT

SELECT DISTINCT
    u.user_id
FROM user_topics u
INNER JOIN top_100_topics t
    ON u.topic_id = t.topic_id
WHERE u.follow_date < '2021-01-02'
ORDER BY user_id;
```

_(Note: A `WHERE NOT EXISTS` anti-join works identically and is often just as fast or faster depending on indexes!)_

</details>

<details>

<summary>[TWITTER] User Session Duration Rankings by Type</summary>

Given a `sessions` table, rank users within each `session_type` by their total session duration between `'2021-01-01'` and `'2021-02-01'`.

**`sessions`**

| Column         | Type       |
| -------------- | ---------- |
| `session_id`   | `integer`  |
| `user_id`      | `integer`  |
| `session_type` | `string`   |
| `duration`     | `integer`  |
| `start_time`   | `datetime` |

**Answer**

Break it cleanly into "sum first, rank second":

1. **Sum durations per `(user_id, session_type)` (`user_durations` CTE):** Filter `start_time` to the requested January window (`>= '2021-01-01' AND start_time < '2021-02-01'`; use `<= '2021-02-01'` if the interviewer wants Feb 1 included) and sum `duration`.
2. **Rank within each `session_type`:** Use `DENSE_RANK()` or `RANK() OVER (PARTITION BY session_type ORDER BY total_duration DESC)`—notice the partition is `session_type` **only**, NOT `user_id`!

**Toy example:** For `session_type = 'like'`, User `u1` logs `30 + 20 = 50` mins and User `u2` logs `40` mins, giving `(u1, 'like', 50, rank = 1)` and `(u2, 'like', 40, rank = 2)`.

```sql
WITH user_durations AS (
    SELECT
        user_id,
        session_type,
        SUM(duration) AS total_duration
    FROM sessions
    WHERE start_time >= '2021-01-01'
      AND start_time < '2021-02-01'
    GROUP BY user_id, session_type
)
SELECT
    user_id,
    session_type,
    total_duration,
    RANK() OVER (
        PARTITION BY session_type
        ORDER BY total_duration DESC
    ) AS duration_rank
FROM user_durations
ORDER BY session_type ASC, duration_rank ASC;
```

</details>

<details>

<summary>[SNAPCHAT] Sending vs. Opening Snaps Time Breakdown</summary>

Given `activities` and `age_breakdown` tables, compute the percentage of time users in each age bucket spend **sending** snaps versus **opening** snaps.

**`activities`**

| Column          | Type                                    |
| --------------- | --------------------------------------- |
| `activity_id`   | `integer`                               |
| `user_id`       | `integer`                               |
| `activity_type` | `string` (`"send"`, `"open"`, `"chat"`) |
| `time_spent`    | `float`                                 |
| `activity_date` | `datetime`                              |

**`age_breakdown`**

| Column       | Type                                  |
| ------------ | ------------------------------------- |
| `user_id`    | `integer`                             |
| `age_bucket` | `string` (e.g., `"21-25"`, `"26-30"`) |

**Answer**

1. **Join and filter (`snap_totals` CTE):** Join `activities` to `age_breakdown` on `user_id` and filter `activity_type IN ('send', 'open')` so unrelated actions (like `"chat"`) don't inflate the denominator.
2. **Conditionally sum time spent per `age_bucket`:** Sum `time_spent` separately for `'send'`, `'open'`, and combined total.
3. **Compute percentages safely:** Multiply by `100.0` (avoiding integer division), protect the denominator with `NULLIF(..., 0)`, and round to 2 decimal places.

**Toy example:** In bucket `"21-25"`, users spend `30` mins sending and `70` mins opening (`100` mins total) $$\implies$$ `send_perc = 30.00`, `open_perc = 70.00`.

```sql
WITH snap_totals AS (
    SELECT
        b.age_bucket,
        SUM(CASE WHEN a.activity_type = 'send' THEN a.time_spent ELSE 0 END) AS send_time,
        SUM(CASE WHEN a.activity_type = 'open' THEN a.time_spent ELSE 0 END) AS open_time,
        SUM(a.time_spent) AS total_time
    FROM activities a
    INNER JOIN age_breakdown b
        ON a.user_id = b.user_id
    WHERE a.activity_type IN ('send', 'open')
    GROUP BY b.age_bucket
)
SELECT
    age_bucket,
    ROUND(100.0 * send_time / NULLIF(total_time, 0), 2) AS send_perc,
    ROUND(100.0 * open_time / NULLIF(total_time, 0), 2) AS open_perc
FROM snap_totals
ORDER BY age_bucket;
```

</details>

<details>

<summary>[PINTEREST] Most Concurrent User Session</summary>

Given a `sessions` table with each session's `start_time` and `end_time`, find the `session_id` that overlapped with the largest number of _other_ user sessions.

**`sessions`**

| Column       | Type       |
| ------------ | ---------- |
| `session_id` | `integer`  |
| `start_time` | `datetime` |
| `end_time`   | `datetime` |

**Answer**

Here is a classic interview trap! Many people check `s2.start_time BETWEEN s1.start_time AND s1.end_time`—but that misses a session `s2` that started _before_ `s1` and was still running when `s1` began!

Two time intervals $$[a_1, b_1]$$ and $$[a_2, b_2]$$ overlap if and only if **each starts before (or when) the other ends**:

$$s_1.\text{start\_time} \le s_2.\text{end\_time} \quad \text{AND} \quad s_2.\text{start\_time} \le s_1.\text{end\_time}$$

1. **Self-join `sessions` (`s1` and `s2`):** Exclude identical rows (`s1.session_id <> s2.session_id`) and apply the symmetric overlap rule above.
2. **Count overlaps per `s1.session_id`:** Group by `s1.session_id`, count `s2.session_id`, and return the top row.

**Toy example:** Session `1` runs `10:00–10:30`, Session `2` runs `09:50–10:15`, and Session `3` runs `10:10–10:20`. Session `1` overlaps with both `2` (started earlier!) and `3` (started during `1`), giving `concurrent_sessions = 2`.

```sql
SELECT
    s1.session_id,
    COUNT(s2.session_id) AS concurrent_sessions
FROM sessions s1
INNER JOIN sessions s2
    ON s1.session_id <> s2.session_id
   AND s1.start_time <= s2.end_time
   AND s2.start_time <= s1.end_time
GROUP BY s1.session_id
ORDER BY concurrent_sessions DESC
LIMIT 1;
```

</details>

<details>

<summary>[YELP] Top-Rated Businesses Count and Percentage</summary>

Given a `reviews` table, define a **top-rated business** as one whose reviews consist _exclusively_ of 4-star or 5-star ratings. Write a SQL query to return both the total number and the percentage of businesses that are top-rated.

**`reviews`**

| Column         | Type       |
| -------------- | ---------- |
| `business_id`  | `integer`  |
| `user_id`      | `integer`  |
| `review_text`  | `string`   |
| `review_stars` | `integer`  |
| `review_date`  | `datetime` |

**Answer**

Instead of checking every single review row in a messy subquery, boil each business down to a single yes/no verdict first:

1. **Check every business (`business_ratings` CTE):** Group by `business_id`. In PostgreSQL, `BOOL_AND(review_stars IN (4, 5))` cleanly verifies that _all_ reviews for that business are 4 or 5 stars (equivalently, `MIN(review_stars) >= 4` if ratings are valid `1..5` integers).
2. **Count and compute percentage:** Count how many businesses pass (`SUM(CASE WHEN is_top_rated THEN 1 ELSE 0 END)`), divide by `COUNT(*)` total businesses, multiply by `100.0`, and round.

**Toy example:** Business `1` has `[5, 4]`, Business `2` has `[5, 3]`, Business `3` has `[4]`. Businesses `1` and `3` qualify (`2` out of `3`), so `top_rated_count = 2` and `top_rated_pct = 66.67`.

```sql
WITH business_ratings AS (
    SELECT
        business_id,
        BOOL_AND(review_stars IN (4, 5)) AS is_top_rated
    FROM reviews
    GROUP BY business_id
)
SELECT
    SUM(CASE WHEN is_top_rated THEN 1 ELSE 0 END) AS top_rated_count,
    ROUND(
        100.0 * SUM(CASE WHEN is_top_rated THEN 1 ELSE 0 END) / NULLIF(COUNT(*), 0),
        2
    ) AS top_rated_pct
FROM business_ratings;
```

</details>

<details>

<summary>[GOOGLE] Odd- and Even-Numbered Sensor Measurements</summary>

Given a `measurements` table logging multiple sensor readings per day, write a SQL query to compute, for each calendar date, the sum of the **odd-numbered** measurements (1st, 3rd, 5th, ...) and the sum of the **even-numbered** measurements (2nd, 4th, 6th, ...).

**`measurements`**

| Column              | Type       |
| ------------------- | ---------- |
| `measurement_id`    | `integer`  |
| `measurement_value` | `float`    |
| `measurement_time`  | `datetime` |

**Answer**

1. **Number measurements within each day (`numbered_measurements` CTE):** Partition by `CAST(measurement_time AS DATE)` and order by `measurement_time ASC, measurement_id ASC` using `ROW_NUMBER()`. That labels each day's readings `1, 2, 3, 4, ...`.
2. **Split odds and evens using modulo (`% 2`):** Group by `measurement_day`, summing `measurement_value` where `rn % 2 = 1` into `odd_sum` and `rn % 2 = 0` into `even_sum`.

**Toy example:** On `2024-06-01`, readings in chronological order are `10.5` (#1), `20.0` (#2), `5.5` (#3), `12.0` (#4). Output: `odd_sum = 16.0`, `even_sum = 32.0`.

```sql
WITH numbered_measurements AS (
    SELECT
        CAST(measurement_time AS DATE) AS measurement_day,
        measurement_value,
        ROW_NUMBER() OVER (
            PARTITION BY CAST(measurement_time AS DATE)
            ORDER BY measurement_time ASC, measurement_id ASC
        ) AS rn
    FROM measurements
)
SELECT
    measurement_day,
    SUM(CASE WHEN rn % 2 = 1 THEN measurement_value ELSE 0 END) AS odd_sum,
    SUM(CASE WHEN rn % 2 = 0 THEN measurement_value ELSE 0 END) AS even_sum
FROM numbered_measurements
GROUP BY measurement_day
ORDER BY measurement_day ASC;
```

</details>

<details>

<summary>[ETSY] Weekly Signup-to-Purchase Conversion Rate</summary>

Given `signups` and `user_purchases` tables, calculate the percentage of users who signed up within the past 7 days and went on to make at least one purchase.

**`signups`**

| Column        | Type       |
| ------------- | ---------- |
| `user_id`     | `integer`  |
| `signup_date` | `datetime` |

**`user_purchases`**

| Column            | Type       |
| ----------------- | ---------- |
| `user_id`         | `integer`  |
| `product_id`      | `integer`  |
| `purchase_amount` | `float`    |
| `purchase_date`   | `datetime` |

**Answer**

1. **Keep all recent signups (`LEFT JOIN`):** Start from `signups s` filtered to `s.signup_date >= NOW() - INTERVAL '7 days'`. Using `LEFT JOIN` ensures users who signed up and bought _nothing_ still stay in the denominator!
2. **Guard the join condition:** Joining on `s.user_id = p.user_id AND p.purchase_date >= s.signup_date` prevents any weird pre-signup test records from counting as post-signup conversions.
3. **Deduplicate repeat buyers:** A user who bought 4 mugs still counts as `1` converted user, so take `COUNT(DISTINCT p.user_id) / NULLIF(COUNT(DISTINCT s.user_id), 0)`.

**Toy example:** Suppose 4 users signed up in the past 7 days: `u1` made 2 purchases, `u2` made 1 purchase, and `u3`, `u4` made 0 purchases. `COUNT(DISTINCT p.user_id) = 2`, `COUNT(DISTINCT s.user_id) = 4`, returning `50.00`.

```sql
SELECT
    ROUND(
        100.0 * COUNT(DISTINCT p.user_id) / NULLIF(COUNT(DISTINCT s.user_id), 0),
        2
    ) AS conversion_pct
FROM signups s
LEFT JOIN user_purchases p
    ON s.user_id = p.user_id
   AND p.purchase_date >= s.signup_date
WHERE s.signup_date >= NOW() - INTERVAL '7 days';
```

</details>

<details>

<summary>[WALMART] Top 10 Product Pairs Most Frequently Bought Together</summary>

Given `transactions` and `products` tables, find the top 10 pairs of products that are most frequently bought together in the same transaction.

**`transactions`**

| Column             | Type       |
| ------------------ | ---------- |
| `transaction_id`   | `integer`  |
| `product_id`       | `integer`  |
| `user_id`          | `integer`  |
| `quantity`         | `integer`  |
| `transaction_time` | `datetime` |

**`products`**

| Column         | Type      |
| -------------- | --------- |
| `product_id`   | `integer` |
| `product_name` | `string`  |
| `price`        | `float`   |

**Answer**

This is classic market-basket analysis! The trick is joining the basket to itself without double-counting `(Milk, Eggs)` and `(Eggs, Milk)` or pairing `(Milk, Milk)` with itself.

1. **Deduplicate basket items (`tx_products` CTE):** Join `transactions` and `products` using `SELECT DISTINCT` on `(transaction_id, product_id, product_name)` (just in case the same `product_id` appears on two separate line items within one receipt).
2. **Self-join with `<` inequality:** Join `tx_products p1` to `tx_products p2` on `p1.transaction_id = p2.transaction_id AND p1.product_id < p2.product_id`. That strict `<` guarantees every unique pair appears **exactly once** in canonical order!
3. **Count and take top 10:** Group by `(p1.product_name, p2.product_name)` (or include `product_id`s in case two products share a name) and sort descending.

**Toy example:** Transaction `t1` contains `{Bread (1), Milk (2), Eggs (3)}`. The `<` join emits `(Bread, Milk)`, `(Bread, Eggs)`, and `(Milk, Eggs)`—3 clean pairs, zero mirrors, zero self-pairs.

```sql
WITH tx_products AS (
    SELECT DISTINCT
        t.transaction_id,
        p.product_id,
        p.product_name
    FROM transactions t
    INNER JOIN products p
        ON t.product_id = p.product_id
)
SELECT
    p1.product_name AS product_1,
    p2.product_name AS product_2,
    COUNT(*) AS pair_count
FROM tx_products p1
INNER JOIN tx_products p2
    ON p1.transaction_id = p2.transaction_id
   AND p1.product_id < p2.product_id
GROUP BY p1.product_id, p1.product_name, p2.product_id, p2.product_name
ORDER BY pair_count DESC
LIMIT 10;
```

</details>

<details>

<summary>[FACEBOOK] Monthly Reactivated Users</summary>

Given a `user_logins` table, calculate the number of **reactivated users** each month—defined as users who logged in during the current month after **not** logging in during the immediately preceding month.

**`user_logins`**

| Column       | Type       |
| ------------ | ---------- |
| `user_id`    | `integer`  |
| `login_date` | `datetime` |

**Answer**

Careful with two classic SQL traps here: (1) a user logging in 15 times in March should count as **1** reactivated user, not 15, and (2) clarify with your interviewer whether a user's _very first month ever_ counts as "reactivated" or if they must have had an _earlier_ login at least 2+ months ago!

1. **Deduplicate to `(user_id, login_month)` (`monthly_logins` CTE):** Truncate `login_date` with `DATE_TRUNC('month', login_date)` and apply `SELECT DISTINCT`.
2. **Find gaps from the prior month:**
   * If any user absent in month $$m - 1$$ counts (matching the literal problem phrasing): use `NOT EXISTS` checking `prev.login_month = CAST(curr.login_month - INTERVAL '1 month' AS DATE)`.
   * If "reactivated" strictly means _returning_ users (they logged in during some earlier month $$< m - 1$$, skipped $$m - 1$$, and came back in $$m$$): use `LAG(login_month) OVER (PARTITION BY user_id ORDER BY login_month)` and require `prev_login_month IS NOT NULL AND prev_login_month < CAST(login_month - INTERVAL '1 month' AS DATE)`!

**Toy example:** User `u1` logs in during Jan and Mar (skipped Feb $$\to$$ reactivated in Mar!). User `u2` logs in during Feb and Mar (active in Feb $$\to$$ retained, _not_ reactivated).

```sql
WITH monthly_logins AS (
    SELECT DISTINCT
        user_id,
        CAST(DATE_TRUNC('month', login_date) AS DATE) AS login_month
    FROM user_logins
)
SELECT
    curr.login_month,
    COUNT(curr.user_id) AS reactivated_users
FROM monthly_logins curr
WHERE NOT EXISTS (
    SELECT 1
    FROM monthly_logins prev
    WHERE prev.user_id = curr.user_id
      AND prev.login_month = CAST(curr.login_month - INTERVAL '1 month' AS DATE)
)
GROUP BY curr.login_month
ORDER BY curr.login_month ASC;
```

_(Note: To exclude brand-new users in their very first month, add an `EXISTS` check requiring at least one row with `earlier.login_month < CAST(curr.login_month - INTERVAL '1 month' AS DATE)`, or use the `LAG(login_month)` approach noted above.)_

</details>

<details>

<summary>[WAYFAIR] Year-over-Year Weekly Spend Growth by Product</summary>

Given a `user_transactions` table (assuming data exists for every week), calculate the year-over-year (YoY) growth rate in total weekly spend for each product.

**`user_transactions`**

| Column             | Type       |
| ------------------ | ---------- |
| `transaction_id`   | `integer`  |
| `product_id`       | `integer`  |
| `user_id`          | `integer`  |
| `spend`            | `float`    |
| `transaction_date` | `datetime` |

**Answer**

By definition, year-over-year percentage growth is:

$$\text{YoY Growth (\%)} = 100 \times \frac{\text{Spend}_{\text{current}} - \text{Spend}_{\text{prior year}}}{\text{Spend}_{\text{prior year}}}$$

1. **Aggregate weekly spend (`weekly_spend` CTE):** Bucket dates into weeks using `CAST(DATE_TRUNC('week', transaction_date) AS DATE)` and sum `spend` per `(week_start, product_id)`.
2. **Pull 52 weeks back (`yoy_spend` CTE):** Because every week has data, `LAG(curr_year_spend, 52) OVER (PARTITION BY product_id ORDER BY week_start ASC)` grabs the exact matching week from 1 year ago. _(If weeks could ever be missing, self-join on `curr.week_start = prev.week_start + INTERVAL '52 weeks'` instead of `LAG(..., 52)`!)_
3. **Compute the growth percentage:** Subtract prior spend from current spend, divide by `NULLIF(prev_year_spend, 0)`, multiply by `100.0`, and round.

**Toy example:** For `product_id = 7`, spend was `\$1,000` in week `2023-01-02` and `\$1,250` 52 weeks later $$\implies$$ YoY growth rate is `25.00%`.

```sql
WITH weekly_spend AS (
    SELECT
        CAST(DATE_TRUNC('week', transaction_date) AS DATE) AS week_start,
        product_id,
        SUM(spend) AS curr_year_spend
    FROM user_transactions
    GROUP BY CAST(DATE_TRUNC('week', transaction_date) AS DATE), product_id
),
yoy_spend AS (
    SELECT
        week_start,
        product_id,
        curr_year_spend,
        LAG(curr_year_spend, 52) OVER (
            PARTITION BY product_id
            ORDER BY week_start ASC
        ) AS prev_year_spend
    FROM weekly_spend
)
SELECT
    week_start,
    product_id,
    curr_year_spend,
    prev_year_spend,
    ROUND(
        100.0 * (curr_year_spend - prev_year_spend) / NULLIF(prev_year_spend, 0),
        2
    ) AS yoy_growth_pct
FROM yoy_spend
ORDER BY product_id, week_start;
```

</details>

<details>

<summary>[STRIPE] Rolling 7-Day Account Earnings</summary>

Given a `user_transactions` table recording payments for a business account on Stripe, write a SQL query to calculate the account's rolling 7-day earnings for each transaction date.

**`user_transactions`**

| Column             | Type       |
| ------------------ | ---------- |
| `transaction_id`   | `integer`  |
| `user_id`          | `integer`  |
| `amount`           | `float`    |
| `transaction_date` | `datetime` |

**Answer**

Because multiple transactions happen on the same day—and some days might have zero transactions—aggregating to **daily totals first** and then applying a **7-calendar-day `RANGE` window** is much cleaner (and safer!) than a `ROWS BETWEEN` frame:

1. **Roll up daily earnings (`daily_earnings` CTE):** Cast `transaction_date` to `DATE` and sum `amount` per day.
2. **Sum over a 7-calendar-day window:** `SUM(daily_amount) OVER (ORDER BY tx_date RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW)` totals today plus the previous 6 calendar days (7 days inclusive). _(Note: If `user_id` represented multiple separate Stripe merchant accounts rather than customers paying one business, simply add `user_id` to `GROUP BY` and `PARTITION BY user_id` inside `OVER(...)`!)_

**Toy example:** Daily earnings are `\$100` on Mar 1, `\$200` on Mar 3, and `\$50` on Mar 9. On Mar 3, the 7-day rolling window covers `[Feb 25, Mar 3]` (`\$100 + \$200 = \$300`). On Mar 9, `[Mar 3, Mar 9]` includes Mar 3 and Mar 9 (`\$200 + \$50 = \$250`), automatically dropping Mar 1!

```sql
WITH daily_earnings AS (
    SELECT
        CAST(transaction_date AS DATE) AS tx_date,
        SUM(amount) AS daily_amount
    FROM user_transactions
    GROUP BY CAST(transaction_date AS DATE)
)
SELECT
    tx_date AS transaction_date,
    daily_amount,
    SUM(daily_amount) OVER (
        ORDER BY tx_date ASC
        RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW
    ) AS rolling_7d_earnings
FROM daily_earnings
ORDER BY tx_date ASC;
```

</details>

<details>

<summary>[FACEBOOK] Email Thread Response Time</summary>

Given an `emails` table logging emails sent to and from `zach@g.com` (assuming each thread has a unique `subject` and can go back and forth multiple times), write a SQL query to return the time to first reply (`time_to_respond`) for each email `id` sent **to** `zach@g.com`.

**`emails`**

| Column      | Type        |
| ----------- | ----------- |
| `id`        | `integer`   |
| `subject`   | `varchar`   |
| `from_addr` | `varchar`   |
| `to_addr`   | `varchar`   |
| `timestamp` | `timestamp` |

**Answer**

Join each incoming email `a` (where `a.to_addr = 'zach@g.com'`) to all subsequent reply emails `b` in the same thread (`b.subject = a.subject`), with reversed sender/recipient (`b.from_addr = a.to_addr AND b.to_addr = a.from_addr`) and strictly later timestamp (`b.timestamp > a.timestamp`). Taking `MIN(b.timestamp)` finds the very first reply:

**Toy example:** Suppose `thomas@g.com` sends email `id = 3` (`subject = 'Yosemite'`) to `zach@g.com` at `16:35`, and Zach replies at `18:10` and again at `19:00`. The self-join pairs `id = 3` with both `18:10` and `19:00`, and `MIN(b.timestamp) - a.timestamp` returns `1 hour 35 minutes` (the **first** reply!). Meanwhile, an email `id = 2` sent from `sarah@g.com` to `thomas@g.com` is filtered out by `WHERE a.to_addr = 'zach@g.com'`.

```sql
SELECT
    a.id,
    MIN(b.timestamp) - a.timestamp AS time_to_respond
FROM emails a
INNER JOIN emails b
    ON b.subject = a.subject
   AND b.from_addr = a.to_addr
   AND b.to_addr = a.from_addr
   AND b.timestamp > a.timestamp
WHERE a.to_addr = 'zach@g.com'
GROUP BY a.id, a.timestamp
ORDER BY a.id;
```

*(Note: Use `LEFT JOIN` instead of `INNER JOIN` if you also want unanswered emails to appear with `NULL` response time!)*

</details>

<details>

<summary>[NETFLIX] Histogram of Video Session Lengths in 5-Second Buckets</summary>

Given a `sessions` table containing video stream durations (`session_id`, `length_seconds`), write a SQL query to count distinct sessions falling into 5-second histogram buckets labeled like `'20-25'`, `'450-455'`, etc., ordered chronologically by bucket.

**`sessions`**

| Column           | Type      |
| ---------------- | --------- |
| `session_id`     | `integer` |
| `length_seconds` | `integer` |

**Answer**

Compute the integer bucket index `bin_idx = FLOOR(length_seconds / 5.0)` so `23 -> 4` (`20-25`) and `27 -> 5` (`25-30`). Grouping and sorting by numeric `bin_idx` avoids alphabetical sorting bugs (where `'100-105'` would wrongly precede `'20-25'`!):

**Toy example:** Sessions `(id=1, 23s)`, `(id=2, 453s)`, and `(id=3, 24s)` map to `bin_idx = 4` (twice) and `90` (once), yielding `('20-25', 2)` followed by `('450-455', 1)`.

```sql
WITH binned_sessions AS (
    SELECT
        session_id,
        CAST(FLOOR(length_seconds / 5.0) AS INTEGER) AS bin_idx
    FROM sessions
)
SELECT
    CONCAT(bin_idx * 5, '-', bin_idx * 5 + 5) AS bucket,
    COUNT(DISTINCT session_id) AS session_count
FROM binned_sessions
GROUP BY bin_idx
ORDER BY bin_idx ASC;
```

</details>

<details>

<summary>[SPOTIFY] Pairs of States with Similar Total Streams (No Duplicate Pairs)</summary>

Given a `state_streams` table (`state`, `total_streams`), write a SQL query returning all pairs of distinct states whose `total_streams` differ by strictly less than `1000`, ensuring each unordered pair appears **only once** (e.g., return `('NC', 'SC')` without also returning `('SC', 'NC')`).

**`state_streams`**

| Column          | Type      |
| --------------- | --------- |
| `state`         | `varchar` |
| `total_streams` | `integer` |

**Answer**

A naive `a.state <> b.state` self-join returns every matching pair twice (`(NC, SC)` and `(SC, NC)`). Using a strict inequality **`a.state < b.state`** simultaneously excludes self-pairs (`NC = NC`) and breaks symmetry so each pair appears exactly once:

**Toy example:** Given `('NC', 34569)` and `('SC', 33999)`, `|34569 - 33999| = 570 < 1000`. Because `'NC' < 'SC'` lexicographically (while `'SC' < 'NC'` is false), only `('NC', 'SC', 570)` is emitted!

```sql
SELECT
    a.state AS state_a,
    b.state AS state_b,
    ABS(a.total_streams - b.total_streams) AS stream_diff
FROM state_streams a
INNER JOIN state_streams b
    ON a.state < b.state
   AND ABS(a.total_streams - b.total_streams) < 1000
ORDER BY state_a, state_b;
```

</details>

<details>

<summary>[STRIPE] User Priority Class Aggregation</summary>

Given an events table `user_classes(user_id, class_label)` where `class_label` is `'a'` or `'b'` and a single user can have multiple rows, count how many distinct users belong to each class—with the rule that any user who has **both** `'a'` and `'b'` rows must be assigned solely to class `'b'`.

**Answer**

First collapse to **user grain** (`GROUP BY user_id`), assigning `'b'` if the user has at least one `'b'` row and `'a'` otherwise; then count users per final class:

```sql
WITH user_final_class AS (
    SELECT
        user_id,
        CASE
            WHEN MAX(CASE WHEN class_label = 'b' THEN 1 ELSE 0 END) = 1 THEN 'b'
            ELSE 'a'
        END AS final_class
    FROM user_classes
    GROUP BY user_id
)
SELECT
    final_class AS class_label,
    COUNT(*) AS user_count
FROM user_final_class
GROUP BY final_class
ORDER BY final_class ASC;
```

**Toy example:** Rows `(1, 'a'), (1, 'b'), (2, 'b'), (3, 'a')` collapse to user `1 -> 'b'`, `2 -> 'b'`, `3 -> 'a'`, producing `('a', 1)` and `('b', 2)`.

</details>

<details>

<summary>[LINKEDIN] Monthly Churned Users (Active Last Month, Absent This Month)</summary>

Given a `logins(user_id, login_date)` table, write a SQL query to count **churned users** for each month—defined as users who logged in during month $$m - 1$$ but did **not** log in during month $$m$$.

**Answer**

First deduplicate to `(user_id, month_start)` so users with 30 logins don't inflate join work. Then perform a **`LEFT JOIN`** from `prior_month` (`p`) to `current_month` (`c`) on the same `user_id` and `c.month_start = p.month_start + INTERVAL '1 month'`, keeping rows where `c.user_id IS NULL`:

**Toy example:** User `u1` logs in during Jan and Feb (`c.user_id = u1` matches, so **not** churned in Feb). User `u2` logs in during Jan only (`c.user_id IS NULL` for Feb, so `u2` counts as **1 churned user** in `2026-02-01`!).

```sql
WITH monthly_users AS (
    SELECT DISTINCT
        user_id,
        DATE_TRUNC('month', login_date) AS month_start
    FROM logins
)
SELECT
    p.month_start + INTERVAL '1 month' AS churn_month,
    COUNT(p.user_id) AS churned_users
FROM monthly_users p
LEFT JOIN monthly_users c
    ON p.user_id = c.user_id
   AND c.month_start = p.month_start + INTERVAL '1 month'
WHERE c.user_id IS NULL
GROUP BY p.month_start
ORDER BY churn_month;
```

*(Note: Exclude the latest month beyond your data cutoff so you don't count everyone active in the final recorded month as "churned" next month!)*

</details>
