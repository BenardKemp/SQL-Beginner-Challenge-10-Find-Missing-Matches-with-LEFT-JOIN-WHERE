# SQL Beginner Challenge #10: Find Missing Matches with LEFT JOIN

**Difficulty:** Beginner  
**Estimated time:** 15–20 minutes  
**Concepts:** `LEFT JOIN`, `WHERE ... IS NULL`, missing relationships  

This challenge teaches a critical real-world SQL pattern: **finding records that do not have a matching row in a related table**.

---

## 🧠 The Problem

After reviewing a product–supplier report, a product manager asks:

> “Which products are missing a supplier?”

Some products:
- Have a `NULL` supplier ID  
- Or reference a supplier that doesn’t exist  

You need to identify **all products without a valid supplier match**.

---

## 📊 Table Schemas

### `products`

| Column Name | Type | Description |
|------------|------|-------------|
| product_id | INTEGER | Unique product ID |
| name | TEXT | Product name |
| category | TEXT | Product category |
| price | DECIMAL | Product price |
| supplier_id | INTEGER | References `suppliers.supplier_id` (can be NULL or invalid) |

---

### `suppliers`

| Column Name | Type | Description |
|------------|------|-------------|
| supplier_id | INTEGER | Unique supplier ID |
| supplier_name | TEXT | Supplier name |

---

## 🧪 Sample Data

### `products`

| product_id | name | category | price | supplier_id |
|-----------:|------|----------|------:|------------:|
| 101 | Wireless Mouse | Accessories | 24.99 | 1 |
| 102 | Mechanical Keyboard | Accessories | 89.00 | 1 |
| 103 | 27-inch Monitor | Displays | 229.99 | 2 |
| 104 | USB-C Hub | Accessories | 34.50 | NULL |
| 105 | Laptop Stand | Workspace | 39.99 | 2 |
| 106 | Webcam | Accessories | 59.99 | 99 |

---

### `suppliers`

| supplier_id | supplier_name |
|------------:|---------------|
| 1 | TechSource |
| 2 | DisplayWorks |

---

## ✅ Requirements

Your query must:

- Use a `LEFT JOIN`
- Join `products` to `suppliers` using `supplier_id`
- Return **only products without a matching supplier**
- Return only:
  - Product `name`
  - `supplier_id`
- Not use `SELECT *`

---

## ✍️ Your Task

Write a SQL query that fulfills the requirements.

```sql
-- Write your query here

