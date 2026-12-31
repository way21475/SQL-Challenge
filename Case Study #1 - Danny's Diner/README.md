# 🍜 Case Study #1: Danny's Diner 
<img src="https://user-images.githubusercontent.com/81607668/127727503-9d9e7a25-93cb-4f95-8bd0-20b87cb4b459.png" alt="Image" width="500" height="520">

## 📚 目录
- [Business Task](#business-task)
- [Entity Relationship Diagram](#entity-relationship-diagram)
- [Question and Solution](#question-and-solution)

本案例研究的所有相关信息均来自以下链接：[here](https://8weeksqlchallenge.com/case-study-1/). 

***

## Business Task
Danny 希望通过这些数据了解一些关于顾客的基本情况，尤其是他们的到店规律、消费金额，以及最喜欢的菜单菜品。

***

## Entity Relationship Diagram

![image](https://user-images.githubusercontent.com/81607668/127271130-dca9aedd-4ca9-4ed8-b6ec-1e1920dca4a8.png)

***

## Question and Solution

**1. 每位顾客在这家餐厅的总消费金额是多少？**

````sql
SELECT 
  sales.customer_id, 
  SUM(menu.price) AS total_sales
FROM dannys_diner.sales
INNER JOIN dannys_diner.menu
  ON sales.product_id = menu.product_id
GROUP BY sales.customer_id
ORDER BY sales.customer_id ASC; 
````

#### **步骤：**

- 使用 **JOIN（连接）** 将 `dannys_diner.sales` 和 `dannys_diner.menu` 两张表合并，因为 `sales.customer_id` 和 `menu.price` 分别来自这两张表。
- 使用 **SUM（求和）** 计算每位顾客的总消费金额。
- 使用 **GROUP BY（分组）** 按照 `sales.customer_id` 对汇总结果进行分组。

#### Answer:
| customer_id | total_sales |
| ----------- | ----------- |
| A           | 76          |
| B           | 74          |
| C           | 36          |

- Customer A spent $76.
- Customer B spent $74.
- Customer C spent $36.

***
**2. 每位顾客一共到这家餐厅消费了多少天？**

````sql
SELECT 
  customer_id, 
  COUNT(DISTINCT order_date) AS visit_count
FROM dannys_diner.sales
GROUP BY customer_id;
````

#### **步骤：**

- 使用 **COUNT(DISTINCT&#x20;**`order_date`**)** 统计每位顾客到店的不同日期数量，从而确定每位顾客一共到店了多少天。
- 在计算到店次数时，务必使用 **DISTINCT（去重）**，以避免重复计算同一天的到店记录。

例如：如果顾客 A 在 `2021-01-07` 这一天到餐厅消费了两次，如果不使用 **DISTINCT**，就会被错误地计算为 2 天；而实际应该是 1 天。

#### Answer:
| customer_id | visit_count |
| ----------- | ----------- |
| A           | 4          |
| B           | 6          |
| C           | 2          |

- Customer A visited 4 times.
- Customer B visited 6 times.
- Customer C visited 2 times.

***

**3. 每位顾客购买的第一道菜品是什么？**

````sql
WITH ordered_sales AS (
  SELECT 
    sales.customer_id, 
    sales.order_date, 
    menu.product_name,
    DENSE_RANK() OVER (
      PARTITION BY sales.customer_id 
      ORDER BY sales.order_date) AS rank
  FROM dannys_diner.sales
  INNER JOIN dannys_diner.menu
    ON sales.product_id = menu.product_id
)

SELECT 
  customer_id, 
  product_name
FROM ordered_sales
WHERE rank = 1
GROUP BY customer_id, product_name;
````

#### **步骤：**

- 创建一个名为 `ordered_sales_cte` 的公用表表达式（CTE）。在 CTE 中，使用 **DENSE_RANK()** 窗口函数计算每条记录的排名，并创建一个名为 `rank` 的新列。通过 **PARTITION BY** 子句按照 `customer_id` 对数据进行分区，再通过 **ORDER BY** 子句按照 `order_date` 对每个分区内的记录进行排序。
- 在外层查询中，选择需要的列，并在 **WHERE** 子句中添加筛选条件，只保留 `rank` 等于 1 的记录，也就是每位顾客对应分区中的第一条记录。
- 使用 **GROUP BY** 子句，按照 `customer_id` 和 `product_name` 对结果进行分组。

#### Answer:
| customer_id | product_name | 
| ----------- | ----------- |
| A           | curry        | 
| A           | sushi        | 
| B           | curry        | 
| C           | ramen        |

- 顾客 A 同时点了咖喱和寿司，因此这两道菜都是其首次点购的菜品。
- 顾客 B 的第一笔订单是咖喱。
- 顾客 C 的第一笔订单是拉面。

***


