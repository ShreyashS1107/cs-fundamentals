# Interview Questions

Use these prompts for active recall after studying the relevant topic. Keep answers concise, then expand with a concrete example or trade-off when asked.

## OOP

1. **How do abstraction and encapsulation differ?**
   Abstraction presents the useful interface; encapsulation controls access to state and implementation.
2. **When would you choose composition over inheritance?**
   When the relationship is not a true subtype or when behavior should be assembled and replaced independently.
3. **What is polymorphism?**
   Using a common interface while different concrete types provide type-appropriate behavior.

## DBMS and SQL

1. **What are the ACID properties?**
   Atomicity, consistency, isolation, and durability; the precise guarantees depend on the database and transaction configuration.
2. **Why use a foreign key?**
   To enforce a referential relationship between rows in related tables.
3. **How do `WHERE` and `HAVING` differ?**
   `WHERE` filters rows before grouping; `HAVING` filters groups after aggregation.
4. **What is the difference between an inner join and a left join?**
   An inner join returns matched row pairs; a left join also retains every row from its left input.
5. **What is a database index's trade-off?**
   It may speed up reads but uses storage and adds write and maintenance cost.

## Operating Systems

1. **How do processes and threads differ?**
   Processes generally have separate address spaces; threads in one process share its address space and resources.
2. **Name the four necessary deadlock conditions.**
   Mutual exclusion, hold-and-wait, no preemption, and circular wait.
3. **What is a context switch?**
   Saving one execution context and restoring another so a different task can run.
4. **What does virtual memory provide?**
   A virtual address space and mappings managed by the OS and hardware, abstracting physical memory.

## Computer Networks

1. **How do TCP and UDP differ?**
   TCP provides a reliable ordered byte stream; UDP provides datagrams without built-in delivery or ordering guarantees.
2. **What does HTTPS add to HTTP?**
   TLS protection for confidentiality and integrity, and server authentication when correctly validated.
3. **What does DNS do?**
   It resolves names into records used to locate services, commonly including IP addresses.

## Practice approach

- Answer each question aloud in your own words before reading the notes.
- Define the term, give an example, and mention one relevant trade-off.
- If an answer depends on a particular language, database, OS, or protocol implementation, state that assumption.
- Add follow-up questions only after verifying the answer against reliable documentation or course material.
