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

