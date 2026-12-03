<p align="center">
  <img src="https://raw.githubusercontent.com/VedGabani/MySql/main/Project/PR%201%20MYSQL/banner.svg" alt="Data Digger - animated banner" width="100%"/>
</p>

<p align="center">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white"/>
  <img alt="SQL" src="https://img.shields.io/badge/Language-SQL-16345f"/>
  <img alt="Tables" src="https://img.shields.io/badge/Tables-4-2563eb"/>
  <img alt="Status" src="https://img.shields.io/badge/Status-Completed-27c93f"/>
</p>

# Data Digger - E-Commerce SQL Project

**Data Digger** is a practical MySQL project that gives hands-on experience in managing a relational
database for an E-Commerce store. It covers CRUD operations, clauses, operators, aggregate functions,
primary keys and foreign keys.

---

## Program Flow

<p align="center">
  <img src="https://raw.githubusercontent.com/VedGabani/MySql/main/Project/PR%201%20MYSQL/workflow.svg" alt="Animated workflow of the Data Digger program" width="100%"/>
</p>

A static version of the full flow chart is available in [`Data_Digger_Flowchart.pdf`](Data_Digger_Flowchart.pdf).

---

## Database Design

<p align="center">
  <img src="https://raw.githubusercontent.com/VedGabani/MySql/main/Project/PR%201%20MYSQL/er-diagram.svg" alt="Animated ER diagram" width="100%"/>
</p>

| Table | Columns |
|---|---|
| `customers` | `customer_id` (PK), `name`, `email`, `address` |
| `products` | `product_id` (PK), `product_name`, `price`, `stock` |
| `orders` | `order_id` (PK), `customer_id` (FK), `order_date`, `total_amount` |
| `order_details` | `order_detail_id` (PK), `order_id` (FK), `product_id` (FK), `quantity`, `sub_total` |

```sql
CREATE TABLE order_details (
order_detail_id INT PRIMARY KEY,
order_id       INT NOT NULL,
product_id     INT NOT NULL,
quantity       INT NOT NULL,
sub_total      DECIMAL(10,2) NOT NULL,
FOREIGN KEY (order_id)   REFERENCES orders(order_id),
FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

---

## Getting Started

**1. Clone the repository**
```bash
git clone <your-repository-link>
cd data-digger
```

**2. Run the script**
```bash
mysql -u root -p < data_digger.sql
```
Or, from inside the MySQL client:
```sql
SOURCE data_digger.sql;
```

**3. See the created tables**
```sql
USE data_digger;
SHOW TABLES;
DESC customers;
SELECT * FROM customers;
```

---

## Queries Performed

<details>
<summary><b>customers</b></summary>

| Task | Command |
|---|---|
| Insert 5+ customers | `INSERT INTO customers (...) VALUES (...);` |
| Retrieve all customers | `SELECT * FROM customers;` |
| Update an address | `UPDATE customers SET address = 'Piplod, Surat' WHERE customer_id = 3;` |
| Delete by id | `DELETE FROM customers WHERE customer_id = 6;` |
| Customers named Alice | `SELECT * FROM customers WHERE name = 'Alice';` |

</details>

<details>
<summary><b>products</b></summary>

| Task | Command |
|---|---|
| Insert 5+ products | `INSERT INTO products (...) VALUES (...);` |
| Sort by price (high to low) | `SELECT * FROM products ORDER BY price DESC;` |
| Update a price | `UPDATE products SET price = 649.00 WHERE product_id = 1;` |
| Delete if out of stock | `DELETE FROM products WHERE stock = 0;` |
| Price between 500 and 2000 | `SELECT * FROM products WHERE price BETWEEN 500 AND 2000;` |
| Most expensive / cheapest | `SELECT MAX(price), MIN(price) FROM products;` |

</details>

<details>
<summary><b>orders</b></summary>

| Task | Command |
|---|---|
| Insert 5+ orders | `INSERT INTO orders (...) VALUES (...);` |
| Orders of one customer | `SELECT * FROM orders WHERE customer_id = 1;` |
| Update total amount | `UPDATE orders SET total_amount = 1300.00 WHERE order_id = 2;` |
| Delete by id | `DELETE FROM order_details WHERE order_id = 5;` then `DELETE FROM orders WHERE order_id = 5;` |
| Last 30 days | `SELECT * FROM orders WHERE order_date >= DATE_SUB(CURDATE(), INTERVAL 30 DAY);` |
| Highest / lowest / average | `SELECT MAX(total_amount), MIN(total_amount), AVG(total_amount) FROM orders;` |

</details>

<details>
<summary><b>order_details</b></summary>

| Task | Command |
|---|---|
| Insert 5+ records | `INSERT INTO order_details (...) VALUES (...);` |
| Details of one order | `SELECT * FROM order_details WHERE order_id = 1;` |
| Total revenue | `SELECT SUM(total_amount) FROM orders;` |
| Top 3 most ordered products | `SELECT p.product_name, SUM(od.quantity) AS total_quantity FROM order_details od JOIN products p ON od.product_id = p.product_id GROUP BY p.product_id, p.product_name ORDER BY total_quantity DESC LIMIT 3;` |
| Times a product was sold | `SELECT COUNT(*) FROM order_details WHERE product_id = 3;` |

</details>

The complete, runnable version of every query is in [`data_digger.sql`](data_digger.sql).

---

## Project Structure

```
PR 1 MYSQL/
|-- README.md
|-- banner.svg                # animated header
|-- workflow.svg              # animated program flow
`-- er-diagram.svg            # animated ER diagram
```

> Keep `README.md` and the three `.svg` files in the same folder so the images load.
> `data_digger.sql` and `Data_Digger_Flowchart.pdf` go in the same folder as well
> (or update the two links above to where you uploaded them).

---

## Assumptions

- IDs are plain `INT` primary keys (no `AUTO_INCREMENT`); every `INSERT` supplies the ID values explicitly.
- `email` is `UNIQUE` per customer.
- Sample order dates use `CURDATE()` offsets so the "last 30 days" query always returns data.
- Customer 6 (Frank) has no orders and product 6 (Old Webcam) has zero stock and was never sold,
  so the delete tasks run without foreign-key errors.
- No `ON DELETE CASCADE` is used. To delete an order, its `order_details` rows are deleted first, then the order itself.
- "Specific" values (customer, order and product ids) are hard-coded examples; change them as needed.
- The order deletion is placed at the end of the script so earlier queries still show full data.

---

## Concepts Covered

`INSERT` · `SELECT` · `UPDATE` · `DELETE` · `WHERE` · `ORDER BY` · `BETWEEN` · `LIMIT` · `GROUP BY` · `JOIN` ·
`MAX` · `MIN` · `AVG` · `SUM` · `COUNT` · subqueries · date functions · primary keys · foreign keys

---

<p align="center"><i>Made as part of the Data Digger SQL project. Bring on your coding attitude!</i></p>
