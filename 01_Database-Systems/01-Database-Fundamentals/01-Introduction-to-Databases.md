# Introduction to Databases and DBMS



## Introduction to data
### What is data?
Data refers to raw, unorganized facts, figures, or observations—such as numbers, text, symbols, or dates—that can be recorded and stored digitally.
### What is information?
Information in a DBMS is processed, organized, and structured data that has been given context to make it meaningful and useful for decision-making.
### Data vs. Information in DBMS

| Basis | Data | Information |
| --- | --- | --- |
| Definition | Raw facts and figures | Processed and meaningful data |
| Nature | Unorganized or unprocessed | Organized and structured |
| Meaning | May lack context | Provides meaningful context |
| Dependency | Does not necessarily depend on information | Derived from data |
| Example | 85, 90, 75 | Average marks = 83.33 |

### What is metadata?
Metadata is "data about data". It describes the structure, properties, rules, and context of the actual data stored in a database, allowing the system and users to organize, locate, and manage records effectively.
In relational databases, Metadata is stored in a special repository called the Data Dictionary or System Catalog.
### Types of data
- **Structured data**: 
Data organized into fixed rows and columns with a strict schema, making exact lookups and aggregations fast.

  - Common formats & sources: SQL tables, CSVs/spreadsheets, CRM records, inventory and transaction tables.

  - Storage: Relational databases (MySQL, PostgreSQL) and data warehouses (Snowflake, BigQuery, Redshift).

  - Trade-offs: Great consistency and SQL querying, but changing the schema can be rigid and costly
- **Semi-structured data**:
Data without rigid relational tables that still carries tags, keys, or markers to express hierarchy and nesting.

  - Common formats & sources: JSON, XML, YAML, API payloads, log files, IoT telemetry, emails with headers.

  - Storage: Document/NoSQL stores (MongoDB), object storage, or modern lakehouses/warehouses with native JSON support.

  - Trade-offs: Adapts well to evolving fields, though schema drift and nested structures can complicate parsing.
- **Unstructured data**: 
Free-form content with no predefined data model.

  - Common formats & sources: Images, audio, video, PDFs, contracts, raw text, support tickets, social posts.

  - Storage: Object storage (S3, GCS) and data lakes, often paired with metadata tables or vector indexes for search and AI.

  - Trade-offs: Carries rich context, but may benefit from preprocessing, embeddings, NLP, or vision models to query effectively.
### Comparison

| Dimension | Structured | Semi-Structured | Unstructured |
| -- | -- | -- | -- |
| Schema | Fixed / predefined | Flexible / tags & nesting | None / free-form |
| Primary querying | Standard SQL & joins | Path/JSON queries, parsers | Full-text, vector search, ML/NLP |
| Best fit | Transactions, BI, metrics | APIs, events, configs, logs | Media, docs, RAG/context |
## Introduction to databases
A database is an organized collection of data that can be stored, managed and retrieved using a database management system (DBMS).

- Supports storing, searching, updating and deleting information.
- Uses constraints, permissions and other controls to protect data and maintain its validity.
### Working of Databases
Users and applications send requests to the DBMS, which interprets them and carries out the required operations on the stored data.

It may provide transaction handling, backup and recovery features.
It can optimize queries and manage how data is stored, depending on the DBMS.
### Characteristics of a Database

- Self-describing (metadata): Stores both the actual data and a catalog describing its structure (tables, columns, types, constraints).

- Data abstraction & independence: Separates how apps view data from how it’s physically stored on disk, so certain schema or storage changes can be made without changing application code.

- Multiple views: Lets different users or apps see tailored slices of the same underlying data.

- Controlled redundancy & integrity: Minimizes duplicate records and enforces rules (primary/foreign keys, NOT NULL, checks) so data stays accurate.

- Multi-user sharing & concurrency control: Handles simultaneous reads and writes safely (often backed by ACID transaction guarantees).

- Security & recovery: Supports authentication, role-based access, encryption, backups, and crash recovery.
### Why We Need Databases
- Preventing drift and duplicates: Updating a customer’s address in five separate files leaves stale copies; a centralized database keeps one source of truth.

- Fast querying at scale: Indexes and query engines can retrieve specific rows efficiently instead of scanning whole files.

- Safe concurrent writes: Prevents race conditions like two buyers claiming the last seat or inventory unit at the exact same instant.

- Governance & compliance: Centralizes auditing, permissions, and backups instead of scattering sensitive data on laptops.
### Components of a Database System
- _Data_: The information stored, such as text, numbers, records and files.
- _Schema_: Defines the structure of data, including fields, data types and relationships, where applicable.
- _DBMS_: Software that manages the database, such as MySQL or PostgreSQL.
- _Queries_: Instructions used to retrieve or modify data, often written in SQL for relational databases.
- _Users and Applications_: People or software that send requests to the database.

### Real-World Applications of Databases
Databases support many everyday services and business operations.

- Banking and Finance: Manage accounts, payments and transaction records.
- Transportation: Store bookings, schedules and route information.
- Education: Maintain student records, attendance and grades.
- Retail and E-commerce: Manage products, inventory, orders and customer information.
- Social Media: Store user profiles, messages, posts and related metadata.
- Healthcare: Manage patient records, appointments and clinical information.
### Types of Databases
The following diagram presents selected database types. NoSQL is an umbrella term for several non-relational models; these categories are not necessarily mutually exclusive.

```
flowchart TD
    A[Database Types] --> B[Relational]
    A --> C[Hierarchical]
    A --> D[Network]
    A --> E[Object-oriented]
    A --> F[NoSQL]
    F --> G[Document]
    F --> H[Key-value]
    F --> I[Wide-column]
    F --> J[Graph]
```



| Type | Description | Example DBMS |
| --- | --- | --- |
| Relational | Organizes data into relations, commonly represented as tables | PostgreSQL |
| Hierarchical | Organizes records in a tree of parent-child relationships | IBM IMS |
| Network | Connects records through links, allowing multiple parent relationships | IDMS |
| Object-oriented | Stores persistent objects with attributes, identity and relationships | ObjectDB |
| Document | Stores records as documents, often JSON-like | MongoDB |
| Key-value | Associates unique keys with values | Redis |
| Wide-column | Organizes data using rows and column families | Cassandra |
| Graph | Represents entities and relationships using nodes and edges | Neo4j |


## Introduction to DBMS
### What is DBMS?

DBMS (Database Management System) is a software system that manages, stores, and retrieves data efficiently using a supported data model. DBMS acts as a bridge between a central database and multiple clients, including apps and users.

The **primary goal** of a DBMS is to provide a way to store and retrieve database information that is both convenient and efficient.

- A DBMS connects the central database with multiple clients (applications and users).
- It allows users to create, update, and query databases efficiently.
- Ensures data integrity, consistency, and security across multiple users and applications.
- Reduces data redundancy and inconsistency through centralized control.
- Supports concurrent data access, transaction management, and backup facilities, depending on the DBMS.
- Provides query languages or APIs for data access; security depends on configuration.
```
flowchart LR
    A[Users and applications] -->|Requests| B[DBMS]
    B -->|Results| A
    B <-->|Read and write| C[(Database)]
```


### Objectives of DBMS
- Data availability: Keep data accessible in a usable format when and where applications need it.

- Data integrity and consistency: Enforce rules (keys, constraints, validation) so records stay accurate and free of contradictions.

- Data security and privacy: Restrict reads and writes using authentication, roles, permissions, and encryption.

- Data independence: Separate physical storage and schema tweaks from application code so changes don't break everything upstream.

- Controlled redundancy: Minimize duplicate data (often via normalization) to save space and prevent update anomalies.

### Characteristics of DBMS
- Self-describing nature (metadata): Stores schema details—tables, columns, types, constraints, and indexes—alongside the data itself.

- Insulation between programs and data: Applications talk through query languages or APIs rather than hardcoding disk layouts.

- Multiple views of data: Supports tailored perspectives (external/logical views) for different users or roles.

- Multi-user and concurrent access: Coordinates simultaneous reads and writes so users don't step on each other.

- ACID-backed transactions: Supports atomicity, consistency, isolation and durability where ACID transactions are provided.

### Functions of DBMS
- Data dictionary management: Maintains metadata and schema definitions.

- Data storage and retrieval: Organizes records, indexes, caches, and compression on physical disks.

- Query processing and optimization: Parses queries and, where supported, selects efficient execution plans. SQL includes statements for definition, manipulation, querying, access control and transaction control.

- Transaction and concurrency management: Handles locks, isolation, commits, and rollbacks.

- Backup and recovery: Uses logs and snapshots to restore state after crashes or hardware faults.

- Security and access control: Enforces privileges (GRANT/REVOKE) and auditability.

- Application and reporting interfaces: Connects with app code, APIs, and reporting tools.
### Database vs DBMS vs Database System
- A Database is the organized collection of data itself.

- A DBMS is the software used to manage that data.

- A Database System is the complete ecosystem combining the database, the DBMS, and the applications or users interacting with them.


### Comparison
| Feature | Database | DBMS | Database System |
| -- | -- | -- | -- |
| What it is | Organized collection of data | Management software | Complete working ecosystem (Database + DBMS + App) |
| Primary Role | Stores facts, records, and relationships | Creates, queries, secures, and maintains data | Delivers end-to-end functionality to end users |
| Analogy | Books inside a library | The librarian and catalog system | The entire library building, staff, books, and visitors |
| Examples | Student tables, product inventory records | MySQL, PostgreSQL, MongoDB, Oracle | IRCTC ticket booking system, Amazon, a banking app |
## Introduction to RDBMS
RDBMS stands for **Relational Database Management System**.

A Relational Database Management System (RDBMS) is a
software system used to create, manage, retrieve, and
manipulate data stored in relational databases.

A relational database organizes data into tables
consisting of rows and columns. Relationships between
tables can be established using keys.

**Examples of RDBMS software:**
- MySQL
- PostgreSQL
- Oracle Database
- Microsoft SQL Server

### Characteristics of RDBMS

- Data is organized in a structured, tabular format

- Tables are related to each other using keys

- Supports easy and powerful query execution

- Can handle large volumes of data efficiently


### DBMS vs RDBMS

| Basis | DBMS | RDBMS |
| --- | --- | --- |
| Meaning | General category of database management software | A DBMS based on the relational model |
| Data model | May use relational or non-relational models | Relational model |
| Relationships | Depend on the supported model | Can be represented using keys and constraints |
| Examples | MongoDB, Redis, PostgreSQL | PostgreSQL, MySQL |

Every RDBMS is a DBMS, but not every DBMS is an RDBMS.

### Practical Example: Student Database

```sql
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    marks INT CHECK (marks BETWEEN 0 AND 100)
);

INSERT INTO Students VALUES (1, 'Asha', 85);
SELECT * FROM Students;
```

Here, MySQL or PostgreSQL is the RDBMS software, the student database is the collection of stored data, and the table definition describes its schema.

## Key Takeaways

- Data becomes information when interpreted in context.
- Metadata describes data and its structure.
- A database stores data; a DBMS manages it.
- An RDBMS is software that manages relational databases.
- Database models and management features vary by system.


