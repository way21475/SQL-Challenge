# **🍕 案例研究 #2：Pizza Runner（披萨配送）**

## **📚 目录**

- 商业任务（Business Task）
- 实体关系图（Entity Relationship Diagram）
- 解决方案（Solution）
  - 数据清洗与转换（Data Cleaning & Transformation）
  - A. 披萨指标（Pizza Metrics）
  - B. 配送员与客户体验（Runner and Customer Experience）
  - C. 配料优化（Ingredient Optimisation）
  - D. 定价与评分（Pricing and Ratings）

请注意：本案例研究的所有相关信息均来自以下网站：[8 Week SQL Challenge - Case Study #2](https://8weeksqlchallenge.com/case-study-2/?utm_source=chatgpt.com)。

## **一、商业任务（Business Task）**

Danny 正在扩大自己的披萨帝国，同时他还希望将业务打造成类似 Uber 的配送模式，因此推出了 Pizza Runner！

Danny 首先招募了一批配送员（runners），负责从 Pizza Runner 总部（实际上就是 Danny 的家）配送新鲜制作的披萨。

与此同时，他还刷爆了自己的信用卡，聘请自由职业开发人员开发了一款手机应用程序，以便接收客户订单。

## **二、实体关系图（Entity Relationship Diagram）**

实体关系图（ERD）展示了数据库中各个数据表之间的关系。

## **三、数据清洗与转换（Data Cleaning & Transformation）**

### **1. 数据表：customer_orders**

查看 `customer_orders` 数据表，可以发现：

- 在 `exclusions` 列中，存在缺失值、空格 `' '` 和 `null` 值。
- 在 `extras` 列中，也存在缺失值、空格 `' '` 和 `null` 值。

**我们的数据清洗方法：**

- 创建一个包含所有原始字段的临时表。
- 删除 `exclusions` 和 `extras` 列中的 `null` 值，并将其替换为空格 `' '`。

SQL 代码：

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

这就是清洗后的 `customer_orders_temp` 临时表。接下来，我们将使用这张表执行所有 SQL 查询。

### **2. 数据表：runner_orders**

查看 `runner_orders` 数据表，可以发现：

- `pickup_time` 列中存在缺失值、空格和 `null` 值。
- `distance` 列中存在带有单位的数值（例如 km），以及缺失值和 `null` 值。
- `duration` 列中存在带有单位的数值（例如 minutes、minute），以及缺失值和 `null` 值。
- `cancellation` 列中存在 `NULL` 和 `null` 值。

**我们的数据清洗方法：**

- 在 `pickup_time` 列中，删除 `null` 值，并替换为空格 `' '`。
- 在 `distance` 列中，删除 `"km"` 单位和 `null` 值，并替换为空格 `' '`。
- 在 `duration` 列中，删除 `"minutes"`、`"minute"` 单位和 `null` 值，并替换为空格 `' '`。
- 在 `cancellation` 列中，删除 `NULL` 和 `null` 值，并替换为空格 `' '`。

SQL 代码：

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

这就是清洗后的 `runner_orders_temp` 临时表。接下来，我们将使用这张表执行所有 SQL 查询。

# **四、解决方案（Solution）**

## **A. 披萨指标（Pizza Metrics）**

### **1. 一共订购了多少个披萨？**

```sql
SELECT COUNT(*) AS pizza_order_count
FROM customer_orders_temp;
```

**答案：**

\- 总共订购了 14 个披萨。

### **2. 一共产生了多少笔不同的客户订单？**

```sql
SELECT COUNT(DISTINCT order_id) AS unique_order_count
FROM customer_orders_temp;
```

**答案：**

\- 一共有 10 笔不同的客户订单。

### **3. 每位配送员成功配送了多少笔订单？**

```sql
SELECT 
  runner_id, 
  COUNT(order_id) AS successful_orders
FROM #runner_orders
WHERE distance != 0
GROUP BY runner_id;
```

**答案：**

- 配送员 1 成功配送了 4 笔订单。
- 配送员 2 成功配送了 3 笔订单。
- 配送员 3 成功配送了 1 笔订单。

### **4. 每种类型的披萨分别成功配送了多少个？**

```sql
SELECT 
  p.pizza_name, 
  COUNT(c.pizza_id) AS delivered_pizza_count
FROM #customer_orders AS c
JOIN #runner_orders AS r
  ON c.order_id = r.order_id
JOIN pizza_names AS p
  ON c.pizza_id = p.pizza_id
WHERE r.distance != 0
GROUP BY p.pizza_name;
```

**答案：**

- 成功配送了 9 个 Meat Lovers（肉食爱好者披萨）。
- 成功配送了 3 个 Vegetarian（素食披萨）。

### **5. 每位客户分别订购了多少个 Vegetarian 和 Meat Lovers 披萨？**

```sql
SELECT 
  c.customer_id, 
  p.pizza_name, 
  COUNT(p.pizza_name) AS order_count
FROM #customer_orders AS c
JOIN pizza_names AS p
  ON c.pizza_id = p.pizza_id
GROUP BY c.customer_id, p.pizza_name
ORDER BY c.customer_id;
```

**答案：**

- 客户 101 订购了 2 个 Meat Lovers 和 1 个 Vegetarian。
- 客户 102 订购了 2 个 Meat Lovers 和 2 个 Vegetarian。
- 客户 103 订购了 3 个 Meat Lovers 和 1 个 Vegetarian。
- 客户 104 订购了 1 个 Meat Lovers。
- 客户 105 订购了 1 个 Vegetarian。

### **6. 单笔订单中成功配送的披萨数量最多是多少？**

```sql
WITH pizza_count_cte AS
(
  SELECT 
    c.order_id, 
    COUNT(c.pizza_id) AS pizza_per_order
  FROM #customer_orders AS c
  JOIN #runner_orders AS r
    ON c.order_id = r.order_id
  WHERE r.distance != 0
  GROUP BY c.order_id
)

SELECT 
  MAX(pizza_per_order) AS pizza_count
FROM pizza_count_cte;
```

**答案：**

\- 单笔订单中成功配送的披萨数量最多为 3 个。

### **7. 对于每位客户，有多少个已配送的披萨至少进行过一次修改？又有多少个没有进行过任何修改？**

```sql
SELECT 
  c.customer_id,
  SUM(
    CASE WHEN c.exclusions <> ' ' OR c.extras <> ' ' THEN 1
    ELSE 0
    END) AS at_least_1_change,
  SUM(
    CASE WHEN c.exclusions = ' ' AND c.extras = ' ' THEN 1 
    ELSE 0
    END) AS no_change
FROM #customer_orders AS c
JOIN #runner_orders AS r
  ON c.order_id = r.order_id
WHERE r.distance != 0
GROUP BY c.customer_id
ORDER BY c.customer_id;
```

**答案：**

- 客户 101 和 102 喜欢按照披萨的原始配方制作，不需要进行任何修改。
- 客户 103、104 和 105 有自己的披萨配料偏好，并且至少要求进行一次修改（添加额外配料或去除某些配料）。

### **8. 有多少个成功配送的披萨同时包含去除配料和额外添加配料的要求？**

```sql
SELECT  
  SUM(
    CASE WHEN exclusions IS NOT NULL AND extras IS NOT NULL THEN 1
    ELSE 0
    END) AS pizza_count_w_exclusions_extras
FROM #customer_orders AS c
JOIN #runner_orders AS r
  ON c.order_id = r.order_id
WHERE r.distance >= 1 
  AND exclusions <> ' ' 
  AND extras <> ' ';
```

**答案：**

\- 只有 1 个成功配送的披萨同时包含额外添加配料和去除配料的要求。这位客户可真是挑剔！

### **9. 每天不同小时的披萨订单总量是多少？**

```sql
SELECT 
  DATEPART(HOUR, [order_time]) AS hour_of_day, 
  COUNT(order_id) AS pizza_count
FROM #customer_orders
GROUP BY DATEPART(HOUR, [order_time]);
```

**答案：**

- 披萨订单量最高的时间是：
  - 13 点（下午 1 点）
  - 18 点（下午 6 点）
  - 21 点（晚上 9 点）
- 披萨订单量最低的时间是：
  - 11 点（上午 11 点）
  - 19 点（晚上 7 点）
  - 23 点（晚上 11 点）

### **10. 一周中每天的订单量分别是多少？**

```sql
SELECT 
  FORMAT(DATEADD(DAY, 2, order_time),'dddd') AS day_of_week,
  COUNT(order_id) AS total_pizzas_ordered
FROM #customer_orders
GROUP BY FORMAT(DATEADD(DAY, 2, order_time),'dddd');
```

**答案：**

- 星期五和星期一各订购了 5 个披萨。
- 星期六订购了 3 个披萨。
- 星期日订购了 1 个披萨。

## **B. 配送员与客户体验（Runner and Customer Experience）**

### **1. 每周分别有多少名配送员注册加入？（例如，从 2021-01-01 开始计算每周）**

```sql
SELECT 
  DATEPART(WEEK, registration_date) AS registration_week,
  COUNT(runner_id) AS runner_signup
FROM runners
GROUP BY DATEPART(WEEK, registration_date);
```

**答案：**

- 2021 年 1 月第 1 周，有 2 名新配送员注册。
- 2021 年 1 月第 2 周和第 3 周，各有 1 名新配送员注册。

### **2. 每位配送员平均需要多少分钟到达 Pizza Runner 总部取餐？**

```sql
WITH time_taken_cte AS
(
  SELECT 
    c.order_id, 
    c.order_time, 
    r.pickup_time, 
    DATEDIFF(MINUTE, c.order_time, r.pickup_time) AS pickup_minutes
  FROM #customer_orders AS c
  JOIN #runner_orders AS r
    ON c.order_id = r.order_id
  WHERE r.distance != 0
  GROUP BY c.order_id, c.order_time, r.pickup_time
)

SELECT 
  AVG(pickup_minutes) AS avg_pickup_minutes
FROM time_taken_cte
WHERE pickup_minutes > 1;
```

**答案：**

\- 配送员平均需要 15 分钟到达 Pizza Runner 总部取餐。

### **3. 披萨数量与订单准备时间之间是否存在关系？**

```sql
WITH prep_time_cte AS
(
  SELECT 
    c.order_id, 
    COUNT(c.order_id) AS pizza_order, 
    c.order_time, 
    r.pickup_time, 
    DATEDIFF(MINUTE, c.order_time, r.pickup_time) AS prep_time_minutes
  FROM #customer_orders AS c
  JOIN #runner_orders AS r
    ON c.order_id = r.order_id
  WHERE r.distance != 0
  GROUP BY c.order_id, c.order_time, r.pickup_time
)

SELECT 
  pizza_order, 
  AVG(prep_time_minutes) AS avg_prep_time_minutes
FROM prep_time_cte
WHERE prep_time_minutes > 1
GROUP BY pizza_order;
```

**答案：**

- 单个披萨订单平均需要 12 分钟准备。
- 包含 3 个披萨的订单平均需要 30 分钟准备，平均每个披萨需要 10 分钟。
- 包含 2 个披萨的订单需要 16 分钟准备，平均每个披萨只需要 8 分钟。因此，一次订购 2 个披萨的订单具有最高的制作效率。

### **4. 客户与 Pizza Runner 总部之间的平均配送距离是多少？**

```sql
SELECT 
  c.customer_id, 
  AVG(r.distance) AS avg_distance
FROM #customer_orders AS c
JOIN #runner_orders AS r
  ON c.order_id = r.order_id
WHERE r.duration != 0
GROUP BY c.customer_id;
```

**答案：**

（假设配送距离是从 Pizza Runner 总部到客户住所的距离。）

- 客户 104 距离 Pizza Runner 总部最近，平均距离为 10 公里。
- 客户 105 距离 Pizza Runner 总部最远，平均距离为 25 公里。

### **5. 所有订单中，最长配送时间和最短配送时间相差多少？**

*2021 年 10 月 8 日更新：感谢 Medium 读者 Ankush Taneja 发现了原答案中的错误，作者已经修改为正确的解决方案。另外，作者几个月前使用 SQL Server 完成这个案例研究，但现在在 SQLpad 中使用 PostgreSQL，因此 SQL 语法可能略有不同。*

首先，我会筛选出 `duration` 不为空的记录，以便初步了解数据情况。你也可以跳过这一步，直接查看最终答案。

```sql
SELECT 
  order_id, duration
FROM #runner_orders
WHERE duration not like ' ';
```

计算最长配送时间与最短配送时间的差值：

```sql
SELECT MAX(duration::NUMERIC) - MIN(duration::NUMERIC) AS delivery_time_difference
FROM runner_orders2
WHERE duration not like ' ';
```

**答案：**

- 最长配送时间为 40 分钟。
- 最短配送时间为 10 分钟。
- 两者相差 30 分钟。

### **6. 每位配送员在每次配送中的平均速度是多少？你能观察到什么趋势？**

```sql
SELECT 
  r.runner_id, 
  c.customer_id, 
  c.order_id, 
  COUNT(c.order_id) AS pizza_count, 
  r.distance, (r.duration / 60) AS duration_hr , 
  ROUND((r.distance/r.duration * 60), 2) AS avg_speed
FROM #runner_orders AS r
JOIN #customer_orders AS c
  ON r.order_id = c.order_id
WHERE distance != 0
GROUP BY r.runner_id, c.customer_id, c.order_id, r.distance, r.duration
ORDER BY c.order_id;
```

**答案：**

（平均速度 = 距离（公里）/ 时间（小时））

- 配送员 1 的平均速度在 37.5 km/h 至 60 km/h 之间。
- 配送员 2 的平均速度在 35.1 km/h 至 93.6 km/h 之间。Danny 应该调查一下配送员 2，因为其平均速度波动幅度达到了 300%！
- 配送员 3 的平均速度为 40 km/h。

### **7. 每位配送员的成功配送率是多少？**

```sql
SELECT 
  runner_id, 
  ROUND(100 * SUM(
    CASE WHEN distance = 0 THEN 0
    ELSE 1 END) / COUNT(*), 0) AS success_perc
FROM #runner_orders
GROUP BY runner_id;
```

**答案：**

- 配送员 1 的成功配送率为 100%。
- 配送员 2 的成功配送率为 75%。
- 配送员 3 的成功配送率为 50%。

（不能简单地将订单是否成功配送归咎于配送员，因为订单取消并不一定在配送员的控制范围之内。）

## **C. 配料优化（Ingredient Optimisation）**

### **1. 每种披萨的标准配料有哪些？**

### **2. 最常被额外添加的配料是什么？**

```sql
WITH toppings_cte AS (
SELECT
  pizza_id,
  REGEXP_SPLIT_TO_TABLE(toppings, '[,\s]+')::INTEGER AS topping_id
FROM pizza_runner.pizza_recipes)

SELECT 
  t.topping_id, pt.topping_name, 
  COUNT(t.topping_id) AS topping_count
FROM toppings_cte t
INNER JOIN pizza_runner.pizza_toppings pt
  ON t.topping_id = pt.topping_id
GROUP BY t.topping_id, pt.topping_name
ORDER BY topping_count DESC;
```

**解决方案：**

（原文在此处展示了查询结果截图。）

### **3. 客户最常要求去除的配料是什么？**

### **4. 为&#x20;**`customer_orders`**&#x20;表中的每条记录生成一个订单项目描述，格式如下：**

- Meat Lovers
- Meat Lovers - Exclude Beef（肉食披萨 - 去除牛肉）
- Meat Lovers - Extra Bacon（肉食披萨 - 额外添加培根）
- Meat Lovers - Exclude Cheese, Bacon - Extra Mushroom, Peppers（肉食披萨 - 去除奶酪、培根，额外添加蘑菇、甜椒）

### **5. 为&#x20;**`customer_orders`**&#x20;表中的每笔披萨订单生成按字母顺序排列、以逗号分隔的配料列表，并在相关配料前添加&#x20;**`2x`**。**

### **6. 例如：**

`Meat Lovers: 2xBacon, Beef, ... , Salami`

即：

肉食披萨：双份培根、牛肉……萨拉米香肠。

### **7. 统计所有成功配送的披萨中，每种配料的总使用数量，并按照使用频率从高到低排序。**

## **D. 定价与评分（Pricing and Ratings）**

### **1. 如果 Meat Lovers 披萨售价为 12 美元，Vegetarian 披萨售价为 10 美元，并且不对任何配料修改额外收费，那么截至目前 Pizza Runner 总共赚了多少钱？（不考虑配送费）**

### **2. 如果每增加一种额外配料收取 1 美元，会产生什么结果？**

\- 额外添加奶酪（Add cheese）收费 1 美元。

### **3. Pizza Runner 团队现在希望增加一个评分系统，让客户可以对配送员进行评分。你会如何为这个新数据集设计一张额外的数据表？**

请完成以下任务：

- 为这张新表设计数据库结构（Schema）。
- 为每一笔成功完成的客户订单插入你自己创建的评分数据。
- 评分范围为 1 到 5 分。

### **4. 使用你新创建的评分表，将所有相关信息连接起来，生成一张包含成功配送订单信息的数据表。**

需要包含以下字段：

- `customer_id`：客户 ID
- `order_id`：订单 ID
- `runner_id`：配送员 ID
- `rating`：客户评分
- `order_time`：下单时间
- `pickup_time`：取餐时间
- Time between order and pickup：从下单到取餐所花费的时间
- Delivery duration：配送持续时间
- Average speed：平均速度
- Total number of pizzas：披萨总数量

### **5. 如果 Meat Lovers 披萨固定售价为 12 美元，Vegetarian 披萨固定售价为 10 美元，不对额外配料收费，并且每位配送员每行驶 1 公里获得 0.30 美元报酬，那么 Pizza Runner 在支付配送员费用后，最终还剩下多少钱？**

