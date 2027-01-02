# **🍕 案例研究 #2：Pizza Runner（披萨配送员）**

## **解决方案 - C. 食材优化（Ingredient Optimisation）**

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

该查询首先使用 `REGEXP_SPLIT_TO_TABLE()` 函数，将配料字段中的多个配料 ID 拆分成独立的行，然后通过 `INNER JOIN` 将配料 ID 与配料名称进行关联。

最后，使用 `COUNT()` 统计每种配料出现的次数，并按照出现次数从高到低排序，从而找出最常被添加的配料。

### **3. 最常被排除的配料是什么？**

### **4. 为&#x20;**`customer_orders`**&#x20;表中的每条记录生成一个订单项目，格式如下：**

- Meat Lovers（肉食爱好者披萨）
- Meat Lovers - Exclude Beef（肉食爱好者披萨 - 不加牛肉）
- Meat Lovers - Extra Bacon（肉食爱好者披萨 - 额外添加培根）
- Meat Lovers - Exclude Cheese, Bacon - Extra Mushroom, Peppers（肉食爱好者披萨 - 不加奶酪和培根，额外添加蘑菇和甜椒）

### **5. 为&#x20;**`customer_orders`**&#x20;表中的每份披萨订单生成一个按字母顺序排列、以逗号分隔的配料清单，并在所有相关的额外配料前面添加&#x20;**`2x`**&#x20;标记。**

### **6. 例如：**

`Meat Lovers: 2xBacon, Beef, ... , Salami`

即：

`肉食爱好者披萨：2份培根、牛肉、……、萨拉米香肠`

其中，`2x` 表示该配料需要使用双倍份量。

### **7. 统计所有已成功配送的披萨中，每种配料的总使用数量，并按照使用频率从高到低排序。**

**核心 SQL 术语：**

| 英文术语                   | 中文含义           |
| ---------------------- | -------------- |
| Ingredient             | 食材 / 配料        |
| Topping                | 披萨配料           |
| Standard ingredients   | 标准配料           |
| Extra                  | 额外添加的配料        |
| Exclusion              | 排除的配料 / 不添加的配料 |
| Most commonly added    | 最常被添加的         |
| Most common exclusion  | 最常被排除的         |
| Alphabetically ordered | 按字母顺序排列        |
| Comma separated        | 以逗号分隔          |
| Delivered pizzas       | 已成功配送的披萨       |
| Total quantity         | 总数量            |
| Most frequent first    | 按出现频率从高到低排序    |
