# **🍕 案例研究 #2：Pizza Runner（披萨配送员）**

## **解决方案 - B. 配送员与客户体验（Runner and Customer Experience）**

### **1. 每周分别有多少名配送员注册？（例如，每周从 2021-01-01 开始计算）**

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

\- 配送员平均需要 15 分钟到达 Pizza Runner 总部并取走订单。

### **3. 披萨数量与订单准备时间之间是否存在某种关系？**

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

- 单份披萨订单平均需要 12 分钟准备。
- 一份包含 3 个披萨的订单平均需要 30 分钟准备，平均每个披萨需要 10 分钟。
- 一份包含 2 个披萨的订单平均需要 16 分钟准备，平均每个披萨需要 8 分钟。因此，一次订购 2 个披萨时，厨房的制作效率最高。

### **4. 不同客户与 Pizza Runner 总部之间的平均配送距离是多少？**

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

（假设配送距离是从 Pizza Runner 总部到客户所在地的距离。）

- 客户 104 距离 Pizza Runner 总部最近，平均距离为 10 公里。
- 客户 105 距离 Pizza Runner 总部最远，平均距离为 25 公里。

### **5. 所有订单中，最长配送时间与最短配送时间相差多少？**

*2021 年 10 月 8 日更新：感谢 Medium 上的读者 Ankush Taneja 指出了原始解决方案中的错误，作者已经修正为正确的查询结果。另外，作者几个月前使用 SQL Server 完成这个案例研究，但现在改用 SQLpad 上的 PostgreSQL，因此 SQL 语法可能存在一些差异。*

首先，作者会先筛选出配送时长不为空的记录，以便了解数据情况。你也可以跳过这一步，直接查看最终答案。

```sql
SELECT 
  order_id, duration
FROM #runner_orders
WHERE duration not like ' ';
```

接下来，计算最长配送时间与最短配送时间之间的差值：

```sql
SELECT MAX(duration::NUMERIC) - MIN(duration::NUMERIC) AS delivery_time_difference
FROM runner_orders2
where duration not like ' ';
```

**答案：**

- 最长配送时间为 40 分钟，最短配送时间为 10 分钟。
- 两者相差 30 分钟。

### **6. 每位配送员在每次配送中的平均速度是多少？你能从这些数值中发现什么趋势吗？**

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

（平均速度 = 配送距离（公里）÷ 配送时间（小时））

- 配送员 1 的平均速度介于 37.5 km/h 到 60 km/h 之间。
- 配送员 2 的平均速度介于 35.1 km/h 到 93.6 km/h 之间。Danny 应该调查一下配送员 2，因为他的平均速度波动幅度高达 300%！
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

（不能简单地将配送成功与否归咎于配送员，因为订单取消并不一定是配送员能够控制的。）

