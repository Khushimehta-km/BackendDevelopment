\# Assignment 2 — PostgreSQL as SQL + NoSQL: Working with JSONB



\## Part A — Conceptual Questions

### Q1. What is the difference between JSON and JSONB in PostgreSQL?



PostgreSQL supports two data types for storing JSON data: `JSON` and `JSONB`.



The main difference is how they store data. The `JSON` data type stores JSON information as plain text. It preserves the original formatting, including spaces and the order of keys. However, PostgreSQL needs to process the text whenever we query it.



On the other hand, `JSONB` stands for JSON Binary. It stores JSON data in a decomposed binary format. This makes querying and searching data faster because PostgreSQL does not need to parse the entire JSON text every time. JSONB also supports indexing, which improves query performance.



Writing data into JSONB can be slightly slower because PostgreSQL has to convert the input into its binary representation. However, JSONB is generally preferred when we frequently search or filter JSON data.



\*\*SQL Example:\*\*



```sql

CREATE TABLE products (

&#x20;   id SERIAL PRIMARY KEY,

&#x20;   details JSONB

);



INSERT INTO products (details)

VALUES ('{"brand": "Dell", "ram": 16}');



SELECT details->>'brand'

FROM products;

```



In this example, JSONB stores product details, and the query retrieves the brand name as text.

### Q2. How can PostgreSQL act as both SQL and NoSQL in the same table?



PostgreSQL is a relational database, but it also supports flexible JSONB data storage. This allows it to work as both an SQL and a NoSQL database.



In a PostgreSQL table, we can store fixed information in normal columns and flexible information in a JSONB column. Normal columns follow a predefined structure and data types, while JSONB allows us to store different attributes for different records without creating a new column for every attribute.



For example, an online shopping application may store product ID, name, and price in regular columns. Additional details such as RAM, storage, size, or colour can be stored in a JSONB column.



\*\*SQL Example:\*\*



```sql

CREATE TABLE products (

&#x20;   id SERIAL PRIMARY KEY,

&#x20;   name VARCHAR(100),

&#x20;   price NUMERIC(10,2),

&#x20;   attributes JSONB

);



INSERT INTO products (name, price, attributes)

VALUES


('Laptop', 55000, '{"brand": "Dell", "ram": 16}'),

('Shoes', 2500, '{"brand": "Nike", "size": 8}');

```



Here, `id`, `name`, and `price` provide a structured relational design, while `attributes` stores flexible product details.



Thus, PostgreSQL combines the reliability of SQL with the flexibility of NoSQL in one database table.

### Q3. Explain the JSONB operators: ->, ->>, @>, and ?. What is the difference between -> and ->>?



PostgreSQL provides several operators to work with JSONB data. These operators help us extract values, check conditions, and search for specific keys.



1\. \*\*`->` Operator:\*\* Extracts a JSON value by its key. The result is returned as JSONB.



2\. \*\*`->>` Operator:\*\* Extracts the value as plain text (TEXT), not JSONB.



3\. \*\*`@>` Operator:\*\* Checks whether one JSONB value contains another JSONB value. It returns TRUE or FALSE.



4\. \*\*`?` Operator:\*\* Checks whether a particular key exists at the top level of a JSONB object.



\*\*SQL Examples:\*\*



```sql

\-- Extract brand as JSONB

SELECT attributes->'brand'

FROM products;



\-- Extract brand as text

SELECT attributes->>'brand'

FROM products;



\-- Find products having RAM 16

SELECT name

FROM products

WHERE attributes @> '{"ram": 16}';



\-- Check whether the color key exists

SELECT name

FROM products

WHERE attributes ? 'color';

```



For example, `attributes->'brand'` returns `"Dell"` with JSON string formatting, whereas `attributes->>'brand'` returns `Dell` as plain text.



Therefore, the main difference is that `->` returns JSONB, while `->>` returns TEXT.

### Q4. What is a GIN index in PostgreSQL? Give one query it speeds up and one query it does not help.



GIN stands for Generalized Inverted Index. It is an index type in PostgreSQL that is useful for searching values inside complex data types such as JSONB, arrays, and full-text search documents.



A GIN index helps PostgreSQL find matching JSONB records without checking every row one by one. It is especially useful when we frequently search for specific keys or key-value pairs inside JSONB data.



For example, if we want to find all products that have 16 GB RAM, a GIN index on the `attributes` column can improve the performance of a JSONB containment query.



\*\*SQL Example — Query that can use a GIN index:\*\*



```sql

CREATE INDEX idx\_products\_attributes

ON products USING GIN (attributes);



SELECT name

FROM products

WHERE attributes @> '{"ram": 16}';

```



However, a GIN index on `attributes` does not help queries that filter using a different column, such as `price`.



\*\*SQL Example — Query not helped by this GIN index:\*\*



```sql

SELECT name

FROM products

WHERE price > 10000;

```



For this query, a B-tree index on the `price` column would be more suitable.



Thus, GIN indexes improve searches inside JSONB data, but they do not speed up every type of query. The actual performance benefit also depends on the table size and query planner.




### Q5. Compare PostgreSQL with JSONB and MongoDB. When would you choose one over the other?



PostgreSQL with JSONB and MongoDB are both capable of storing flexible document-like data, but they have different strengths.



PostgreSQL is a relational database that supports SQL, relationships, joins, and transactions. Its JSONB data type allows developers to store flexible JSON documents along with regular relational columns. It also provides features such as foreign keys, constraints, and strong transaction support.



MongoDB is a NoSQL document database that stores data in BSON documents. It is designed for document-oriented applications where data structures may change frequently. It also supports horizontal scaling through sharding.



PostgreSQL with JSONB is a good choice when an application needs relational data, complex joins, reliable transactions, and some flexible attributes in the same database.



MongoDB may be a better choice when the application mainly works with independent documents, requires flexible document structures, and benefits from its document-oriented scaling features.



\*\*SQL Example:\*\*



```sql id="z2m3kq"

CREATE TABLE users (

&#x20;   id SERIAL PRIMARY KEY,

&#x20;   name VARCHAR(100),

&#x20;   details JSONB

);



INSERT INTO users (name, details)

VALUES ('Rahul', '{"city": "Dehradun", "age": 22}');

```



This example shows how PostgreSQL can store structured user information and flexible details together.



Therefore, the choice depends on the application's requirements rather than one database being universally better than the other.

---



\## Part B — Practical Implementation



\### 1. Create a Database



```sql

CREATE DATABASE jsonb\_assignment2;

```



\### 2. Connect to the Database



```sql

\\c jsonb\_assignment2

```



\### 3. Create a Products Table



```sql

CREATE TABLE products (

&#x20;   id SERIAL PRIMARY KEY,

&#x20;   name VARCHAR(100),

&#x20;   price NUMERIC(10,2),

&#x20;   attributes JSONB

);

```



\### 4. Insert Sample Records



```sql

INSERT INTO products (name, price, attributes)

VALUES

('Laptop', 55000, '{"brand": "Dell", "ram": 16, "color": "Black"}'),

('Shoes', 2500, '{"brand": "Nike", "size": 8, "color": "White"}'),

('Phone', 30000, '{"brand": "Samsung", "storage": 128, "color": "Black"}');

```



\### 5. Display All Products



```sql

SELECT \* FROM products;



\### 6. Demonstrate JSONB Operators



\*\*A. Using `->` to extract a JSONB value\*\*



```sql

SELECT attributes->'brand'

FROM products

WHERE name = 'Laptop';

```



\*\*Output:\*\* `"Dell"`



\*\*B. Using `->>` to extract a text value\*\*



```sql

SELECT attributes->>'brand'

FROM products

WHERE name = 'Laptop';

```



\*\*Output:\*\* `Dell`



\*\*C. Using `@>` to search for a JSONB key-value pair\*\*



```sql

SELECT name

FROM products

WHERE attributes @> '{"ram": 16}';

```



\*\*Output:\*\* `Laptop`



\*\*D. Using `?` to check whether a key exists\*\*



```sql

SELECT name

FROM products

WHERE attributes ? 'color';

```



\*\*Output:\*\* `Laptop`, `Shoes`, `Phone`

### 7. Create a GIN Index on the JSONB Column



```sql id="0x2pkq"

CREATE INDEX idx\_products\_attributes

ON products USING GIN (attributes);

```



\*\*Output:\*\*



```text

CREATE INDEX

```



\### 8. Test the JSONB Query with EXPLAIN ANALYZE



```sql id="e9g2cb"

EXPLAIN ANALYZE

SELECT name

FROM products

WHERE attributes @> '{"ram": 16}';

```



This command displays the query execution plan and execution time. PostgreSQL may choose a sequential scan because the table contains only a few rows. This is normal.



\### 9. Query Using a Regular Column



```sql id="9g2cb"

SELECT name

FROM products

WHERE price > 10000;

```



\*\*Expected Output:\*\* Laptop, Phone



This query filters records using the `price` column. The GIN index on `attributes` does not directly help with this condition.

### 7. Create a GIN Index on the JSONB Column



```sql id="0x2pkq"

CREATE INDEX idx\_products\_attributes

ON products USING GIN (attributes);

```



\*\*Output:\*\*



```text

CREATE INDEX

```



\### 8. Test the JSONB Query with EXPLAIN ANALYZE



```sql id="e9g2cb"

EXPLAIN ANALYZE

SELECT name

FROM products

WHERE attributes @> '{"ram": 16}';

```



This command displays the query execution plan and execution time. PostgreSQL may choose a sequential scan because the table contains only a few rows. This is normal.



\### 9. Query Using a Regular Column



```sql id="9g2cb"

SELECT name

FROM products

WHERE price > 10000;

```



\*\*Expected Output:\*\* Laptop, Phone



This query filters records using the `price` column. The GIN index on `attributes` does not directly help with this condition.

```

