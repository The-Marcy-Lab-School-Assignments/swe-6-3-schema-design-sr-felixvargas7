# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**

This table violates the rule of normalization regarding the utilization of atomic values, as the genres section of each row in this table has more than one value per cell.

The table also has a violation of the rule primary key dependency, with there being multiple instances of redundancy and repetition, such as patron information (patron: name, email, id), book information (book: title, author, genre, id), and checkout information (which order belongs to which patron).

To fix this schema, I would separate all this information into different tables, with each table handling a specific dependency. I would start by creating a patron table, which would hold patron id, name, and email. The second table would be for books, holding the book id, title, author. Since there were many genres per book, I would create a third table that holds these genres each in their specific cell. The fourth table would be for checkouts, holding the information of which patron checked out which book using checkout id and patron id. The final table I would create would have the name checked out books, and it would hold the information of which books were checked out for each checkout id.

---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**

The difference between a one-to-many relationship and a many-to-many relationship is that a one-to-many relationship refers to when one table can be referenced to many rows in another table, and a many-to-many relationship refers to when many rows in one table can reference many rows in another table.

An example of a one-to-many relationship would be in an online store, where one user may place many orders. In the same scenario, an example of a many-to-many relationship would be how many orders can have many products.

In a relational database, a one-to-many relationship with two tables is represented with a connection from one table to another table, where the first table has a specific row being referenced many times in the second table via a foreign key from the first table. A many-to-many relationship would require a bridge table to successfully showcase this relationship, which creates one row for every connection of each table it is bridging. Instead of cramming many values into one table, you are able to structure the relationship into the bridge table, and both sides are able to appear as many times as needed.

---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**
Referential integrity refers to a database constraint that ensures relationships are consistent and valid. In PostgreSQL, this is enforced through **foreign key constraints**, which essentially links a column or set of columns in one table to the **primary key** of another table. This means that any tables being referenced must exist before the table that is referencing them. To drop tables, the inverse is true. Tables that are referencing another table must be dropped first because tables must be dropped from least to most dependent; dropping a parent table while a child table is still referencing it would fail with a foreign key constraint.

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**
The `UNIQUE (col1, col2)` constraint in an association table ensures that no two rows can share the same information in each column. This allows for a one to many relationship to occur, meaning that the first column of information can appear many times, and the second column of information can do the same as well, but never both in two different rows.

This problem solves the issue of duplicate relationships. For example: if a `user_table` has a `user_id` and a `book_id`, without using the `UNIQUE` keyword, a user would be able to insert the same data in different rows, resulting in redundant and repetitive data. Additionally, using `UNIQUE` for each column is too strict. Going back to our example, using `UNIQUE` on `book_id` a book can only be favorited by one user, breaking the many-to-many relationship. `UNIQUE(user_id, book_id)` allows for each book and user to appear many times, just not combined twice for different rows.

---
