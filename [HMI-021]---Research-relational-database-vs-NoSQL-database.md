# Conclusion to research (below):

<br /> 

For my primary database, I will be using **a SQL Database** (through SQLAlchemy) as it will be great to structure my data in tables (as it was already the case in the IMDb database). By creating a new database, I will be able to only store the IMDb data I need.

<br /> 

# Research:

Interesting Reading: [NoSQL vs Relational Databases](https://www.mongodb.com/scale/nosql-vs-relational-databases#:~:text=NoSQL%20databases%20don't%20require,databases%20is%20more%20cost%2Defficient.)

<br /> 

### Relevant Quotes for RDBMS Database -> SQL Database -> SQLAlchemy:

* "RDBMS stands for **Relational Database Management System**, [and it] is the **basis for SQL**, and for all modern database systems such as MS SQL Server, IBM DB2, Oracle, MySQL, and Microsoft Access. The data in RDBMS is **stored in database objects called tables**. A table is a collection of related data entries and it consists of columns and rows." ([W3 school link](https://www.w3schools.com/sql/sql_intro.asp)) 

* "SQL stands for **Structured Query Language** [that] lets you access and manipulate databases." But "there are different versions of the SQL language" [and] "they all **support at least the major commands (such as SELECT, UPDATE, DELETE, INSERT, WHERE)** in a similar manner." ([W3 school link](https://www.w3schools.com/sql/sql_intro.asp)) 

* "SQL databases provide **great benefits for transactional data whose structure doesn’t change frequently (or at all)** and where data integrity is paramount. It’s also best for fast analytical queries." ([SQL vs. NoSQL article from Thorntech](https://www.thorntech.com/2019/03/sql-vs-nosql/#:~:text=SQL%20databases%20provide%20great%20benefits,to%20rapid%20development%20and%20iteration.))

* "If your data is primarily structured, a SQL database is likely the right choice." ([SQL vs. NoSQL article from Thorntech](https://www.thorntech.com/2019/03/sql-vs-nosql/#:~:text=SQL%20databases%20provide%20great%20benefits,to%20rapid%20development%20and%20iteration.))

* "A SQL database is a **great fit for transaction-oriented systems such as customer relationship management tools**, accounting software, and e-commerce platforms" ([SQL vs. NoSQL article from Thorntech](https://www.thorntech.com/2019/03/sql-vs-nosql/#:~:text=SQL%20databases%20provide%20great%20benefits,to%20rapid%20development%20and%20iteration.))

* "Because of these distinct, structured relationships between rows and columns in a table, SQL databases are best when you need ACID compliance. ACID stands for:

  * **Atomicity** – each transaction either succeeds completely or is fully rolled back.
  * **Consistency** – data written to a database must be valid according to all defined rules.
  * **Isolation** – When transactions are run concurrently, they do not contend with each other, and act as if they were being run sequentially.
  * **Durability** – Once a transaction has been committed to the database, it is considered permanent, even in the event of a system failure."
([SQL vs. NoSQL article from Thorntech](https://www.thorntech.com/2019/03/sql-vs-nosql/#:~:text=SQL%20databases%20provide%20great%20benefits,to%20rapid%20development%20and%20iteration.))

* "SQLAlchemy is the Python SQL toolkit and Object Relational Mapper that gives application developers the full power and flexibility of SQL. SQLAlchemy provides a full suite of well known enterprise-level persistence patterns, designed for efficient and high-performing database access, adapted into a simple and Pythonic domain language." [SQLAlchemy link](https://pypi.org/project/SQLAlchemy/)

Note: Using SQLAlchemy as it works well with Flask. 

<br /> 

### Relevant Quotes for NoSQL Database:

* "traditional **SQL-based relational database** was **less equipped to handle rapidly expanding data volumes and the growing complexities of data structures**. In the last decade, the non-relational, **NoSQL databases** became more popular for offering a **more flexible, scalable, cost-efficient, alternative to the traditional SQL-based relational databases**." ([MongoDB link](https://www.mongodb.com/scale/nosql-vs-relational-databases))

* "NoSQL databases feature **dynamic schema**, and allow you to use what’s known as “unstructured data.” [...] you can build your application **without having to first define the schema**. Not needing a predefined schema makes **NoSQL databases much easier to update as data and requirements change.**" ([MongoDB link](https://www.mongodb.com/scale/nosql-vs-relational-databases))

* "NoSQL databases **can be document based, graph databases, key-value pairs, or wide-column stores.**" ([MongoDB link](https://www.mongodb.com/scale/nosql-vs-relational-databases))

* "**Scaling a NoSQL database is much cheaper,** compared to a relational database, because you can add capacity by scaling horizontally over cheap, commodity servers." ([MongoDB link](https://www.mongodb.com/scale/nosql-vs-relational-databases))

* "**NoSQL tends to be a better option for modern applications** that have more complex, constantly changing data sets, requiring a **flexible data model that doesn’t need to be immediately defined**. Most developers or organizations that prefer NoSQL databases, are attracted to the agile features that allow them to go to market faster, make updates faster. Unlike traditional, SQL based, relational databases, **NoSQL databases can store and process data in real-time**. ([MongoDB link](https://www.mongodb.com/scale/nosql-vs-relational-databases))

Note: Potential [NoSQL Databases](https://www.trustradius.com/nosql-databases) list. MongoDB seems to be the leading NoSQL Database.

<br /> 