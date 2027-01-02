# **🥑 案例研究 #3：Foodie-Fi**

<img src="https://user-images.githubusercontent.com/81607668/129742132-8e13c136-adf2-49c4-9866-dec6be0d30f0.png" width="500" height="520" alt="image">

## **📚 目录（Table of Contents）**

- 商业任务（Business Task）
- 实体关系图（Entity Relationship Diagram）
- 问题与解决方案（Question and Solution）
- A. 客户旅程（Customer Journey）
- B. 数据分析问题（Data Analysis Questions）

## **商业任务（Business Task）**

Danny 和他的朋友们创办了一家名为 Foodie-Fi 的初创公司，开始销售月度和年度订阅服务，为客户提供来自世界各地的独家美食视频，让客户可以随时点播观看，不受观看次数限制。

本案例研究重点是利用数字订阅业务数据，回答有关以下方面的重要商业问题：

- 客户旅程（Customer Journey）
- 付款情况（Payments）
- 业务表现（Business Performance）

## **实体关系图（Entity Relationship Diagram）**

[Analyzing a Subscription based Business — SQL | by rohit | Medium](https://images.openai.com/static-rsc-4/-bogYZ4sLNiYDxxsaS3g-Us958W5b9_vOC5vjtrFivleSEE0tkYy19yL_tSRyaA5u_daYATCMPNz8OyngcAXYQSlvg-u0qAUjTjeWQgjHGxRm6eCunZsTiUHQ4hF_m28hUzhYuiw3YrdO_F8_R8Ej_LnY7wvWz1finPWhKa0ls8?purpose=inline)

[medium.com](https://medium.com/%40ryan.951994/8-week-sql-challenge-case-study-3-b90353b1210b?utm_source=chatgpt.com)

### **表 1：**`plans`**（订阅计划表）**

共有 5 种客户订阅计划。

1. **Trial（免费试用）**

   客户注册后，首先获得为期 7 天的免费试用期。试用期结束后，系统会自动转为 Pro 月度订阅计划，除非客户在试用期间选择取消订阅、降级为 Basic 计划，或升级为年度 Pro 计划。
2. **Basic plan（基础计划）**

   客户只能观看有限范围内的视频内容，并且仅提供月度订阅，价格为每月 $9.90。
3. **Pro plan（专业计划）**

   客户没有观看时长限制，还可以下载视频以便离线观看。

   Pro 计划有两种付费方式：
   - 月度订阅：每月 $19.90。
   - 年度订阅：每年 $199。

当客户取消 Foodie-Fi 服务时，系统会生成一条 `Churn`（流失）计划记录，其价格为 `NULL`。但是，客户仍然可以继续使用服务，直到当前计费周期结束。

### **表 2：**`subscriptions`**（订阅记录表）**

客户订阅记录会显示每位客户具体订阅的 `plan_id` 的**准确生效日期**。

- 如果客户从 Pro 计划降级，或者取消订阅，那么较高级别的计划仍然会持续生效，直到当前计费周期结束。`subscriptions` 表中的 `start_date` 会记录实际计划发生变更的日期。
- 如果客户从 Basic 计划升级到 Pro 月度计划或 Pro 年度计划，那么更高级别的计划会立即生效。
- 当客户取消订阅时，他们仍然可以使用服务，直到当前计费周期结束。但是，从技术上来说，`start_date` 记录的是客户决定取消服务的日期。

## **问题与解决方案（Question and Solution）**

请使用 PostgreSQL，在 [DB Fiddle](https://www.db-fiddle.com/f/rHJhRrXy5hbVBNJ6F6b9gJ/16?utm_source=chatgpt.com) 上一起编写和执行 SQL 查询。

# **🎞️ A. 客户旅程（Customer Journey）**

根据下面 `subscriptions` 表中提供的 8 个示例客户数据，简要描述每位客户从注册到订阅过程中经历的不同阶段。

**表：**`subscriptions`**（订阅记录表示例）**

**答案：**

```sql
SELECT
  sub.customer_id,
  plans.plan_id, 
  plans.plan_name,  
  sub.start_date
FROM foodie_fi.plans
JOIN foodie_fi.subscriptions AS sub
  ON plans.plan_id = sub.plan_id
WHERE sub.customer_id IN (1,2,11,13,15,16,18,19);
```

根据上面的查询结果，作者选择了 3 位客户作为重点分析对象，并介绍他们的订阅旅程。

（请参考下方的表格。）

**客户 1：**

该客户于 2020 年 8 月 1 日开始免费试用。

免费试用期结束后，于 2020 年 8 月 8 日订阅了 Basic 月度计划。

**客户 13：**

该客户于 2020 年 12 月 15 日开始免费试用。

免费试用期结束后，于 2020 年 12 月 22 日订阅了 Basic 月度计划。

三个月后，即 2021 年 3 月 29 日，该客户升级到了 Pro 月度计划。

**客户 15：**

该客户最初于 2020 年 3 月 17 日开始免费试用。

试用期结束后，于 2020 年 3 月 24 日升级到了 Pro 月度计划。

然而，在接下来的一个月，即 2020 年 4 月 29 日，该客户决定终止订阅，并选择取消服务（Churn），但仍然可以使用付费服务，直到当前订阅周期结束。

# **B. 数据分析问题（Data Analysis Questions）**

### **1. Foodie-Fi 历史上总共有多少名客户？**

为了计算 Foodie-Fi 的唯一客户数量，使用 `COUNT()` 函数结合 `DISTINCT` 关键字。

```sql
SELECT COUNT(DISTINCT customer_id) AS num_of_customers
FROM foodie_fi.subscriptions;
```

**答案：**

\- Foodie-Fi 总共有 **1,000 名不同的客户**。

### **2. 在当前数据集中，免费试用计划的&#x20;**`start_date`**&#x20;按月份分布情况如何？请使用每个月的月份作为分组依据。**

换句话说，这道题要求统计每个月有多少客户开始免费试用订阅计划。

解题步骤：

- 首先，使用 `DATE_PART()` 函数从 `start_date` 列中提取月份的数字。
- 然后，筛选出订阅计划为免费试用的客户（`plan_id = 0`）。

```sql
SELECT
  DATE_PART('month', start_date) AS month_date, -- 将 start_date 提取为数字格式的月份
  COUNT(sub.customer_id) AS trial_plan_subscriptions
FROM foodie_fi.subscriptions AS sub
JOIN foodie_fi.plans p
  ON s.plan_id = p.plan_id
WHERE s.plan_id = 0 -- 免费试用计划的 ID 为 0
GROUP BY DATE_PART('month',start_date)
ORDER BY month_date;
```

**答案：**

- 在所有月份中，3 月份的免费试用计划数量最多。
- 2 月份的免费试用计划数量最少。

### **3. 在当前数据集中，2020 年之后有哪些订阅计划的&#x20;**`start_date`**？请按照&#x20;**`plan_name`**&#x20;统计每种计划的事件数量。**

简单来说，这道题要求统计从 2021 年 1 月 1 日开始（包含当天）生效的各种订阅计划数量，并按照计划名称分组。

解题步骤：

1. 根据计划开始日期筛选数据，只保留 2021 年 1 月 1 日及之后开始的订阅计划。
2. 使用客户数量作为事件数量进行统计。
3. 按照计划名称分组。
4. 为了让结果更容易阅读，按照 `plan_id` 升序排列。

```sql
SELECT 
  plans.plan_id,
  plans.plan_name,
  COUNT(sub.customer_id) AS num_of_events
FROM foodie_fi.subscriptions AS sub
JOIN foodie_fi.plans
  ON sub.plan_id = plans.plan_id
WHERE sub.start_date >= '2021-01-01'
GROUP BY plans.plan_id, plans.plan_name
ORDER BY plans.plan_id;
```

**答案：**

| plan_id | plan_name             | 事件数量 |
| ------- | --------------------- | ---- |
| 1       | basic monthly（基础月度计划） | 8    |
| 2       | pro monthly（专业月度计划）   | 60   |
| 3       | pro annual（专业年度计划）    | 63   |
| 4       | churn（取消订阅）           | 71   |

### **4. 有多少客户取消了订阅？这些客户占总客户数的百分比是多少？结果保留 1 位小数。**

分析这道题：

首先，需要确定：

- 已经取消订阅的客户数量，也就是不再继续订阅服务的客户。
- 客户总数，包括仍然订阅的客户和已经取消订阅的客户。

计算客户流失率（Churn Rate）的方法是：

已流失客户数量 ÷ 客户总数 × 100%

最终结果保留 1 位小数。

```sql
SELECT
  COUNT(DISTINCT sub.customer_id) AS churned_customers,
  ROUND(100.0 * COUNT(sub.customer_id)
    / (SELECT COUNT(DISTINCT customer_id) 
      FROM foodie_fi.subscriptions)
  ,1) AS churn_percentage
FROM foodie_fi.subscriptions AS sub
JOIN foodie_fi.plans
  ON sub.plan_id = plans.plan_id
WHERE plans.plan_id = 4; -- 只筛选取消订阅计划的客户
```

**答案：**

- 在 Foodie-Fi 的全部客户中，共有 **307 名客户取消了订阅**。
- 这相当于总客户数的 **30.7%**。

### **5. 有多少客户在最初的免费试用期结束后立即取消了订阅？这个比例是多少？结果四舍五入到最接近的整数。**

在名为 `ranked_cte` 的 CTE（公用表表达式）中，使用 `ROW_NUMBER()` 窗口函数为每位客户的订阅计划进行排名，从而找出那些在免费试用期结束后立即取消订阅的客户。

在这种情况下，如果客户在免费试用后立即取消订阅，那么计划排名应该如下：

- Trial Plan（免费试用计划）——排名 1
- Churn（取消订阅）——排名 2

在外层查询中：

- 在 `WHERE` 子句中设置两个筛选条件：
  - 筛选 `plan_id = 4`。
  - 筛选免费试用后立即取消订阅的客户，即 `row_num = 2`。
- 使用 `CASE` 语句统计符合条件的客户数量，检查排名是否为 2（`row_num = 2`），并且计划名称是否为 `'churn'`。
- 将立即取消订阅的客户数量除以 `subscriptions` 表中的不同客户总数，计算客户流失率，并将百分比四舍五入为整数。

```sql
WITH ranked_cte AS (
  SELECT 
    sub.customer_id, 
    plans.plan_id, 
    ROW_NUMBER() OVER (
      PARTITION BY sub.customer_id 
      ORDER BY sub.start_date) AS row_num
  FROM foodie_fi.subscriptions AS sub
  JOIN foodie_fi.plans 
    ON sub.plan_id = plans.plan_id
)

SELECT 
  COUNT(CASE 
    WHEN row_num = 2 AND plan_name = 'churn' THEN 1 
    ELSE 0 END) AS churned_customers,
  ROUND(100.0 * COUNT(
    CASE 
      WHEN row_num = 2 AND plan_name = 'churn' THEN 1 
      ELSE 0 END) 
    / (SELECT COUNT(DISTINCT customer_id) 
      FROM foodie_fi.subscriptions)
  ) AS churn_percentage
FROM ranked_cte
WHERE plan_id = 4 -- 只筛选取消订阅计划
  AND row_num = 2; -- 免费试用后立即取消订阅的客户，其取消订阅计划排名为 2
```

另一种解决方案是使用 `LEAD()` 窗口函数：

```sql
WITH ranked_cte AS (
  SELECT 
    sub.customer_id,  
    plans.plan_name, 
    LEAD(plans.plan_name) OVER ( 
      PARTITION BY sub.customer_id
      ORDER BY sub.start_date) AS next_plan
  FROM foodie_fi.subscriptions AS sub
  JOIN foodie_fi.plans 
    ON sub.plan_id = plans.plan_id
)

SELECT 
  COUNT(customer_id) AS churned_customers,
  ROUND(100.0 * 
    COUNT(customer_id) 
    / (SELECT COUNT(DISTINCT customer_id) 
      FROM foodie_fi.subscriptions)
  ) AS churn_percentage
FROM ranked_cte
WHERE plan_name = 'trial' 
  AND next_plan = 'churn';
```

**答案：**

- 共有 **92 名客户**在最初的免费试用期结束后立即取消了订阅。
- 这约占全部客户的 **9%**。

### **6. 客户在最初的免费试用结束后，分别转向了哪些订阅计划？每种计划的客户数量和转化率是多少？**

```sql
WITH next_plans AS (
  SELECT 
    customer_id, 
    plan_id, 
    LEAD(plan_id) OVER(
      PARTITION BY customer_id 
      ORDER BY plan_id) AS next_plan_id
  FROM foodie_fi.subscriptions
)

SELECT 
  next_plan_id AS plan_id, 
  COUNT(customer_id) AS converted_customers,
  ROUND(100 * 
    COUNT(customer_id)::NUMERIC 
    / (SELECT COUNT(DISTINCT customer_id) 
      FROM foodie_fi.subscriptions)
  ,1) AS conversion_percentage
FROM next_plans
WHERE next_plan_id IS NOT NULL 
  AND plan_id = 0
GROUP BY next_plan_id
ORDER BY next_plan_id;
```

**答案：**

| plan_id | 转化客户数量 | 转化率（%） |
| ------- | ------ | ------ |
| 1       | 546    | 54.6   |
| 2       | 325    | 32.5   |
| 3       | 37     | 3.7    |
| 4       | 92     | 9.2    |

**分析结论：**

- Foodie-Fi 超过 80% 的客户选择了付费计划，其中大多数客户选择了计划 1（基础月度计划）和计划 2（专业月度计划）。
- 计划 3（专业年度计划）的客户转化率较低，只有少部分客户选择价格更高的年度计划，因此该计划在客户获取方面仍有提升空间。

### **7. 截至 2020 年 12 月 31 日，5 种订阅计划各自的客户数量和占比是多少？**

在名为 `next_dates` 的 CTE 中，首先筛选出开始日期不晚于 `'2020-12-31'` 的订阅计划。

为了找出每位客户下一次订阅计划的开始日期，使用 `LEAD()` 窗口函数。

在外层查询中，筛选 `next_date IS NULL` 的记录。

这一步可以帮助我们找出截至 `'2020-12-31'`，每位客户最近订阅的计划。

最后，计算每种订阅计划对应的客户总数及其占比。

```sql
WITH next_dates AS (
  SELECT
    customer_id,
    plan_id,
    start_date,
    LEAD(start_date) OVER (
      PARTITION BY customer_id
      ORDER BY start_date
    ) AS next_date
  FROM foodie_fi.subscriptions
  WHERE start_date <= '2020-12-31'
)

SELECT
  plan_id, 
  COUNT(DISTINCT customer_id) AS customers,
  ROUND(100.0 * 
    COUNT(DISTINCT customer_id)
    / (SELECT COUNT(DISTINCT customer_id) 
      FROM foodie_fi.subscriptions)
  ,1) AS percentage
FROM next_dates
WHERE next_date IS NULL
GROUP BY plan_id;
```

**答案：**

此题的结果展示了截至 2020 年 12 月 31 日，不同订阅计划对应的客户数量及其占总客户数的比例。

### **8. 2020 年有多少客户升级到了年度订阅计划？**

```sql
SELECT COUNT(DISTINCT customer_id) AS num_of_customers
FROM foodie_fi.subscriptions
WHERE plan_id = 3
  AND start_date <= '2020-12-31';
```

**答案：**

\- 2020 年共有 **196 名客户**升级到了年度订阅计划。

### **9. 从客户加入 Foodie-Fi 到升级为年度订阅计划，平均需要多少天？**

这道题比较直接，提供的 SQL 查询已经清楚地展示了解题思路。

```sql
WITH trial_plan AS (
-- trial_plan CTE：筛选出订阅了免费试用计划的客户。
  SELECT 
    customer_id, 
    start_date AS trial_date
  FROM foodie_fi.subscriptions
  WHERE plan_id = 0
), annual_plan AS (
-- annual_plan CTE：筛选出订阅了 Pro 年度计划的客户。
  SELECT 
    customer_id, 
    start_date AS annual_date
  FROM foodie_fi.subscriptions
  WHERE plan_id = 3
)
-- 计算免费试用计划开始日期与 Pro 年度计划开始日期之间的平均天数。
SELECT 
  ROUND(
    AVG(
      annual.annual_date - trial.trial_date)
  ,0) AS avg_days_to_upgrade
FROM trial_plan AS trial
JOIN annual_plan AS annual
  ON trial.customer_id = annual.customer_id;
```

**答案：**

\- 从加入 Foodie-Fi 开始计算，客户平均需要约 **105 天**才会升级到年度订阅计划。

### **10. 能否进一步按照每 30 天一个时间段细分这个平均值？（例如：0–30 天、31–60 天等）**

如果想了解 `WIDTH_BUCKET()` 函数如何将数据划分为每 30 天一个区间，可以参考这篇 [StackOverflow 解答](https://stackoverflow.com/questions/50518548/creating-a-bin-column-in-postgres-to-check-an-integer-and-return-a-string?utm_source=chatgpt.com)。

```sql
WITH trial_plan AS (
-- trial_plan CTE：筛选出订阅了免费试用计划的客户。
  SELECT 
    customer_id, 
    start_date AS trial_date
  FROM foodie_fi.subscriptions
  WHERE plan_id = 0
), annual_plan AS (
-- annual_plan CTE：筛选出订阅了 Pro 年度计划的客户。
  SELECT 
    customer_id, 
    start_date AS annual_date
  FROM foodie_fi.subscriptions
  WHERE plan_id = 3
), bins AS (
-- bins CTE：根据客户升级到 Pro 年度计划所花费的天数，将客户划分到不同的 30 天区间。
  SELECT 
    WIDTH_BUCKET(annual.annual_date - trial.trial_date, 0, 365, 12) AS avg_days_to_upgrade
  FROM trial_plan AS trial
  JOIN annual_plan AS annual
    ON trial.customer_id = annual.customer_id
)

SELECT 
  ((avg_days_to_upgrade - 1) * 30 || ' - ' || avg_days_to_upgrade * 30 || ' days') AS bucket, 
  COUNT(*) AS num_of_customers
FROM bins
GROUP BY avg_days_to_upgrade
ORDER BY avg_days_to_upgrade;
```

**答案：**

| 时间区间      | 客户数量 |
| --------- | ---- |
| 0–30 天    | 49   |
| 30–60 天   | 24   |
| 60–90 天   | 35   |
| 90–120 天  | 35   |
| 120–150 天 | 43   |
| 150–180 天 | 37   |
| 180–210 天 | 24   |
| 210–240 天 | 4    |
| 240–270 天 | 4    |
| 270–300 天 | 1    |
| 300–330 天 | 1    |
| 330–360 天 | 1    |

### **11. 2020 年有多少客户从 Pro 月度计划降级到了 Basic 月度计划？**

```sql
WITH ranked_cte AS (
  SELECT 
    sub.customer_id,  
    plans.plan_id,
    plans.plan_name, 
    LEAD(plans.plan_id) OVER ( 
      PARTITION BY sub.customer_id
      ORDER BY sub.start_date) AS next_plan_id
  FROM foodie_fi.subscriptions AS sub
  JOIN foodie_fi.plans 
    ON sub.plan_id = plans.plan_id
  WHERE DATE_PART('year', start_date) = 2020
)

SELECT 
  COUNT(customer_id) AS churned_customers
FROM ranked_cte
WHERE plan_id = 2
  AND next_plan_id = 1;
```

**答案：**

\- 在 2020 年，没有客户从 Pro 月度计划降级到 Basic 月度计划。

## **核心 SQL 术语总结**

| 英文术语             | 中文含义        |
| ---------------- | ----------- |
| Subscription     | 订阅          |
| Customer Journey | 客户旅程        |
| Onboarding       | 客户注册与初始使用流程 |
| Trial            | 免费试用        |
| Basic Monthly    | 基础月度计划      |
| Pro Monthly      | 专业月度计划      |
| Pro Annual       | 专业年度计划      |
| Churn            | 客户流失 / 取消订阅 |
| Churn Rate       | 客户流失率       |
| Conversion Rate  | 转化率         |
| Upgrade          | 升级          |
| Downgrade        | 降级          |
| Billing Period   | 计费周期        |
| Unique Customers | 不重复客户       |
| Start Date       | 开始日期        |
| Window Function  | 窗口函数        |
| ROW_NUMBER()     | 行编号函数       |
| LEAD()           | 获取下一行数据的函数  |
| DATE_PART()      | 提取日期部分的函数   |
| WIDTH_BUCKET()   | 数据区间划分函数    |
| CTE              | 公用表表达式      |
| Partition By     | 分区依据        |
| Order By         | 排序依据        |

**学习提示：** 这个案例的核心是利用 SQL 分析订阅业务中的客户行为，特别是客户从免费试用到付费订阅的转化、升级、降级和流失情况。这些技能对于数据分析师分析 SaaS（软件即服务）业务、会员业务和用户留存情况非常有用。
