# TASK-4
Objective:Use aggregate functions and grouping to summarize data

Deliverables:SQL queries using SUM, COUNT, AVG, GROUP BY

1.Apply aggregate functions on numeric columns
2.Use GROUP BY to categorize
3.Filter groups using HAVING


*****-- Total amount from all orders
SELECT SUM(amount) AS total_sales FROM orders;

-- Average order amount
SELECT AVG(amount) AS avg_order_amount FROM orders;

-- Count of all orders
SELECT COUNT(*) AS total_orders FROM orders;

-- Maximum order amount
SELECT MAX(amount) AS max_order FROM orders;



 ******* Use GROUP BY to Categorize
   -- Total amount spent by each customer
SELECT customer, SUM(amount) AS total_spent
FROM orders
GROUP BY customer;

-- Count of orders per status
SELECT status, COUNT(*) AS order_count
FROM orders
GROUP BY status;




******* Filter Groups Using HAVING
   -- Customers who spent more than 600 in total
SELECT customer, SUM(amount) AS total_spent
FROM orders
GROUP BY customer
HAVING total_spent > 600;

-- Statuses with more than 1 order
SELECT status, COUNT(*) AS order_count
FROM orders
GROUP BY status
HAVING order_count > 1;




