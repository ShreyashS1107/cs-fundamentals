# Database Management Systems (DBMS)

A DBMS stores, retrieves, and manages data while providing mechanisms for consistency, concurrency, and access.

## Relational model, tables, and keys

- **Definition:** A relational database represents data in relations (commonly shown as tables) with rows and columns. Keys identify rows and express relationships.
- **Simple explanation:** A table stores records of one kind; a key lets the database identify a record or connect it to another table.
- **Real-world example:** An `orders` table can store a `customer_id` that refers to a customer row.
- **Important points:** A primary key uniquely identifies each row and is not null. A foreign key constrains references to another key. Candidate keys are minimal attributes that can uniquely identify a row.
- **Common interview questions and answers:**
  - **Q: What is a primary key?** A: A chosen candidate key that uniquely identifies each row; it must not be null.
  - **Q: What is a foreign key?** A: A constraint that requires referenced values to match a key in a related table, subject to the database's constraint rules.

## Transactions and ACID

- **Definition:** A transaction is a logical unit of database work. ACID describes atomicity, consistency, isolation, and durability properties associated with transactions.
- **Simple explanation:** A transaction groups related changes so the database does not leave a half-finished operation when something goes wrong.
- **Real-world example:** Moving money between accounts should debit one account and credit the other as one logical operation.
- **Important points:** Atomicity is all-or-nothing behavior; consistency preserves defined rules; isolation controls interactions between concurrent transactions; durability means committed changes survive failures according to the system's guarantees. Isolation levels differ.
- **Common interview questions and answers:**
  - **Q: What does ACID stand for?** A: Atomicity, consistency, isolation, and durability.
  - **Q: Does ACID mean transactions never conflict?** A: No. Isolation provides defined concurrency behavior; the chosen isolation level determines which anomalies may be possible.

## Normalization

- **Definition:** Normalization structures relational data to reduce undesirable redundancy and update anomalies.
- **Simple explanation:** Store each fact in an appropriate place and connect related records with keys instead of repeating the same fact everywhere.
- **Real-world example:** Store a department's name once in a `departments` table and refer to it from employee rows by `department_id`.
- **Important points:** First normal form requires atomic values in the relational model; higher normal forms address dependencies and redundancy. Normalization is a design tool, not a guarantee of best performance for every read workload.
- **Common interview questions and answers:**
  - **Q: Why normalize a database?** A: To reduce repeated facts and avoid insertion, update, and deletion anomalies.
  - **Q: What is denormalization?** A: Deliberately introducing redundancy or precomputed data to support a workload, with consistency costs to manage.

## Indexes

- **Definition:** An index is an auxiliary data structure that helps a database locate rows or satisfy ordering more efficiently.
- **Simple explanation:** An index is like a book's index: it can reduce how much data must be searched.
- **Real-world example:** An index on `employees.department_id` may help queries that filter or join by department.
- **Important points:** Indexes consume storage and add write/maintenance cost. The query planner decides whether an index is useful. Index behavior depends on the database engine and index type.
- **Common interview questions and answers:**
  - **Q: Why not index every column?** A: Indexes use space and can slow inserts, updates, and deletes; each index should support a real workload.
  - **Q: Does a query always use an available index?** A: No. The planner may choose another plan if it estimates that to be cheaper.
