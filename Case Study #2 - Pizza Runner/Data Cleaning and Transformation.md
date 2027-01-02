# **🍕 案例研究 #2 - Pizza Runner（披萨配送）**

## **🧼 数据清洗与转换（Data Cleaning & Transformation）**

### **🔨 表：customer_orders（客户订单表）**

查看下面的 `customer_orders` 表，我们可以发现以下问题：

- 在 `exclusions`（排除的配料）列中，存在缺失值、空格 `' '` 和 `NULL` 值。
- 在 `extras`（额外添加的配料）列中，存在缺失值、空格 `' '` 和 `NULL` 值。

**我们的数据清洗方案：**

- 创建一个包含原表所有字段的临时表。
- 删除 `exclusions` 和 `extras` 列中的 `NULL` 值，并将其替换为空格 `' '`。

```sql
CREATE TEMP TABLE customer_orders_temp AS
SELECT 
  order_id, 
  customer_id, 
  pizza_id, 
  CASE
    WHEN exclusions IS null OR exclusions LIKE 'null' THEN ' '
    ELSE exclusions
    END AS exclusions,
  CASE
    WHEN extras IS NULL or extras LIKE 'null' THEN ' '
    ELSE extras
    END AS extras,
  order_time
FROM pizza_runner.customer_orders;
```

这就是清洗后的 `customer_orders_temp` 表。接下来，我们将使用这张临时表来执行所有 SQL 查询。

### **🔨 表：runner_orders（配送员订单表）**

查看下面的 `runner_orders` 表，我们可以发现以下问题：

- 在 `pickup_time`（取餐时间）列中，存在空值和 `NULL` 值。
- 在 `distance`（配送距离）列中，存在带有 `"km"` 单位的数值以及 `NULL` 值。
- 在 `duration`（配送时长）列中，存在带有 `"minutes"`、`"minute"` 等单位的数值以及 `NULL` 值。
- 在 `cancellation`（订单取消情况）列中，存在 `NULL` 和字符串 `'null'` 值。

**我们的数据清洗方案：**

- 在 `pickup_time` 列中，删除 `NULL` 值，并将其替换为空格 `' '`。
- 在 `distance` 列中，删除 `"km"` 单位和 `NULL` 值，并将其替换为空格 `' '`。
- 在 `duration` 列中，删除 `"minutes"`、`"minute"` 等时间单位和 `NULL` 值，并将其替换为空格 `' '`。
- 在 `cancellation` 列中，将 `NULL` 和字符串 `'null'` 替换为空格 `' '`。

```sql
CREATE TEMP TABLE runner_orders_temp AS
SELECT 
  order_id, 
  runner_id,  
  CASE
    WHEN pickup_time LIKE 'null' THEN ' '
    ELSE pickup_time
    END AS pickup_time,
  CASE
    WHEN distance LIKE 'null' THEN ' '
    WHEN distance LIKE '%km' THEN TRIM('km' from distance)
    ELSE distance 
    END AS distance,
  CASE
    WHEN duration LIKE 'null' THEN ' '
    WHEN duration LIKE '%mins' THEN TRIM('mins' from duration)
    WHEN duration LIKE '%minute' THEN TRIM('minute' from duration)
    WHEN duration LIKE '%minutes' THEN TRIM('minutes' from duration)
    ELSE duration
    END AS duration,
  CASE
    WHEN cancellation IS NULL or cancellation LIKE 'null' THEN ' '
    ELSE cancellation
    END AS cancellation
FROM pizza_runner.runner_orders;
```

接下来，我们需要将 `pickup_time`、`distance` 和 `duration` 列修改为正确的数据类型。

```sql
ALTER TABLE runner_orders_temp
ALTER COLUMN pickup_time DATETIME,
ALTER COLUMN distance FLOAT,
ALTER COLUMN duration INT;
```

这就是清洗后的 `runner_orders_temp` 表。接下来，我们将使用这张临时表来执行所有 SQL 查询。

点击这里查看 [解决方案（Solution）](https://github.com/katiehuangx/8-Week-SQL-Challenge/blob/main/Case%20Study%20%232%20-%20Pizza%20Runner/A.%20Pizza%20Metrics.md?utm_source=chatgpt.com)，了解 **A. 披萨指标分析（Pizza Metrics）** 的具体内容！

**核心 SQL 术语：**

| 英文                  | 中文          |
| ------------------- | ----------- |
| Data Cleaning       | 数据清洗        |
| Data Transformation | 数据转换        |
| Temporary Table     | 临时表         |
| Missing Values      | 缺失值         |
| Blank Space         | 空格 / 空白字符   |
| NULL Values         | 空值          |
| Exclusions          | 排除的配料       |
| Extras              | 额外添加的配料     |
| Pickup Time         | 取餐时间        |
| Distance            | 配送距离        |
| Duration            | 持续时间 / 配送时长 |
| Cancellation        | 订单取消情况      |
| Data Type           | 数据类型        |
| ALTER TABLE         | 修改数据表结构     |
| ALTER COLUMN        | 修改列         |

**学习提示：**

这部分最重要的是掌握三个数据清洗技巧：

1. 使用 `CASE WHEN` 处理缺失值和异常值。
2. 使用 `TRIM()` 删除字符串中的单位或多余字符。
3. 使用 `ALTER TABLE` 和 `ALTER COLUMN` 将字段转换为正确的数据类型。

这些都是数据分析师在实际工作中经常使用的 SQL 技能。
