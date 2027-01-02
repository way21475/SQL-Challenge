# 🍕 案例研究 #2 - Pizza Runner

## 🍝 解答 - A. 披萨指标（Pizza Metrics）

### 1. 一共下单了多少份披萨？

```sql
SELECT COUNT(*) AS pizza_order_count
FROM #customer_orders;
```

**答案：**

![1*Ma9L4y6O_zhln6Wy7CdWMQ](https://user-images.githubusercontent.com/81607668/129473598-d6d55ab2-59c7-4040-97db-d1b0c1c5b294.png)

- 一共下单了 14 份披萨。

### 2. 一共有多少笔不同的客户订单？

```sql
SELECT 
  COUNT(DISTINCT order_id) AS unique_order_count
FROM #customer_orders;
```

**答案：**

![image](https://user-images.githubusercontent.com/81607668/129737993-710198bd-433d-469f-b5de-14e4022a3a45.png)

- 一共有 10 笔不同的客户订单。

### 3. 每位配送员成功配送了多少笔订单？

```sql
SELECT 
  runner_id, 
  COUNT(order_id) AS successful_orders
FROM #runner_orders
WHERE distance != 0
GROUP BY runner_id;
```

**答案：**

![image](https://user-images.githubusercontent.com/81607668/129738112-6eada46a-8c32-495a-8e26-793b2fec89ef.png)

- 配送员 1 成功配送了 4 笔订单。
- 配送员 2 成功配送了 3 笔订单。
- 配送员 3 成功配送了 1 笔订单。

### 4. 每种类型的披萨分别配送了多少份？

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

![image](https://user-images.githubusercontent.com/81607668/129738140-c9c002ff-5aed-48ab-bdfa-cadbd98973a9.png)

- 一共配送了 9 份肉食爱好者披萨（Meatlovers）和 3 份素食披萨（Vegetarian）。

### 5. 每位客户分别订购了多少份素食披萨和肉食爱好者披萨？

```sql
SELECT 
  c.customer_id, 
  p.pizza_name, 
  COUNT(p.pizza_name) AS order_count
FROM #customer_orders AS c
JOIN pizza_names AS p
  ON c.pizza_id= p.pizza_id
GROUP BY c.customer_id, p.pizza_name
ORDER BY c.customer_id;
```

**答案：**

![image](https://user-images.githubusercontent.com/81607668/129738167-269df165-1c9a-446a-b757-c7fc9a9021ed.png)

- 客户 101 订购了 2 份肉食爱好者披萨和 1 份素食披萨。
- 客户 102 订购了 2 份肉食爱好者披萨和 2 份素食披萨。
- 客户 103 订购了 3 份肉食爱好者披萨和 1 份素食披萨。
- 客户 104 订购了 1 份肉食爱好者披萨。
- 客户 105 订购了 1 份素食披萨。

### 6. 单笔订单中配送的披萨数量最多是多少？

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

![image](https://user-images.githubusercontent.com/81607668/129738201-f676edd4-2530-4663-9ed8-6e6ec4d9cc68.png)

- 单笔订单中配送的披萨数量最多为 3 份。

### 7. 对于每位客户，配送的披萨中有多少份至少进行过一项修改，又有多少份没有任何修改？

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

![image](https://user-images.githubusercontent.com/81607668/129738236-2c4383cb-9d42-458c-b9be-9963c336ee58.png)

- 客户 101 和 102 喜欢按照原始配方制作披萨。
- 客户 103、104 和 105 对披萨配料有自己的偏好，因此要求至少进行一项修改（添加额外配料或去除某些配料）。

### 8. 有多少份已配送的披萨同时包含了去除的配料和额外添加的配料？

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

![image](https://user-images.githubusercontent.com/81607668/129738278-dd3e7056-309d-42fc-a5e3-00f7b5d4609e.png)

- 只有 1 份已配送的披萨同时包含了额外添加和去除的配料。这位顾客可真挑剔！

### 9. 每天各个小时段的披萨订单总量是多少？

```sql
SELECT 
  DATEPART(HOUR, [order_time]) AS hour_of_day, 
  COUNT(order_id) AS pizza_count
FROM #customer_orders
GROUP BY DATEPART(HOUR, [order_time]);
```

**答案：**

![image](https://user-images.githubusercontent.com/81607668/129738302-573430e9-1785-4c71-adc1-464ffa94de8a.png)

- 披萨订单量最高的时间是 13 点（下午 1 点）、18 点（下午 6 点）和 21 点（晚上 9 点）。
- 披萨订单量最低的时间是 11 点（上午 11 点）、19 点（晚上 7 点）和 23 点（晚上 11 点）。

### 10. 一周中的每一天分别有多少份披萨订单？

```sql
SELECT 
  FORMAT(DATEADD(DAY, 2, order_time),'dddd') AS day_of_week, -- 加 2 天，将一周的第一天调整为星期一
  COUNT(order_id) AS total_pizzas_ordered
FROM #customer_orders
GROUP BY FORMAT(DATEADD(DAY, 2, order_time),'dddd');
```

**答案：**

![image](https://user-images.githubusercontent.com/81607668/129738331-233744f6-3b57-4f4f-9a51-f7a699a9eb2e.png)

- 星期五和星期一各订购了 5 份披萨。
- 星期六订购了 3 份披萨。
- 星期日订购了 1 份披萨。

***点击[这里](https://github.com/katiehuangx/8-Week-SQL-Challenge/blob/main/Case%20Study%20%232%20-%20Pizza%20Runner/B.%20Runner%20and%20Customer%20Experience.md)，查看 B. 配送员与客户体验（Runner and Customer Experience）的解答！***
