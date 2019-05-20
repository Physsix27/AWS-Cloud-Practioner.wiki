Database Services
------------------------

-   What are RDS and DynamoDB?
    -   In the world of the database, there are two main databases
        -   Relational Databases are known as “SQL”
        -   Non-Relational Databases know as “NoSQL” 

    -   Amazon services for databases:
        -   RDS for SQL databases
        -   DynamoDB for NoSQL databases


-   What is RDS?
    -   Relational Databases (RDS) is a SQL database service that provides a wide range of SQL database options to select from:
        -   Amazon Aurora
        -   MySQL
        -   MariaDB
        -   PostgresSQL
        -   Oracle (several Oracle options are available)
        -   Microsoft SQLServer (server Microsoft options are available)	

-   What is DynamoDB?
    -   DynamoDB is a NoSQL database service. Unlike RDS, DynamoDB does NOT provide other NoSQLL software options, DynamoDB can replace:
        -   MongoDB
        -   CassandraDB
        -   Oracle NoSQL

-   What is the difference?
    -   RDS (SQL)
        -   stores related data in tables (using columns and rows).
        -   Typically used for very structured data, such as contact list
    -   DynamoDB (NoSQL)
        -   Stores related data in JSON-file, name-value documents
        -   Typically used for non-structure data such as cataloging documents 

-   What are the benefits?
    -   RDS
        -   For when you need SQL database option
        -   Easy to set-up, highly available, fault-tolerant, and scalable
        -   Used when data is clearly defined
    -   DynamoDB (NoSQL)
        -   For when you need a NoSQL database option
        -   Fast, highly scalable, and fully-managed
        -   Used when data is fluid and can change 