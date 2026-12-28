
# 01 — Introduction to Databases

## Introduction to Data

### What is Data?

Data refers to raw, unorganized facts, figures, or observations—such as numbers, text, symbols, or dates—that can be recorded and stored digitally.

### What is Information?

Information is processed, organized, and contextualized data that is meaningful and useful for understanding, analysis, and decision-making.

### Data vs. Information

| Feature | Data | Information |
|---|---|---|
| Nature | Raw facts and figures | Processed and contextualized data |
| Storage | Stored in tables, records or other formats | Can be stored or generated through queries and reports |
| Meaning | May lack sufficient context | Carries meaningful context |
| Decision-making | May require further processing | Supports analysis and decision-making |

### What is Metadata?

Metadata is "data about data". It describes the structure, properties, rules, and context of the actual data stored in a database, allowing the system and users to organize, locate, and manage records effectively.

In relational databases, metadata is maintained in a repository called the **Data Dictionary** or **System Catalog**.

Examples of database metadata include:

- Table names
- Column names
- Data types
- Primary keys
- Foreign keys
- Constraints
- Index definitions
- User privileges

### Types of Data

#### 1. Structured Data

Data organized according to a predefined schema, often in rows and columns. Query performance depends on indexing, database design, and workload.

- **Common formats and sources:** SQL tables, CSV files, spreadsheets, CRM records, inventory and transaction tables.
- **Storage:** Relational databases (MySQL, PostgreSQL) and data warehouses (Snowflake, BigQuery, Redshift).
- **Trade-offs:** Supports consistency and efficient SQL querying, but schema changes can require additional effort.

#### 2. Semi-Structured Data

Data that does not follow a rigid relational table structure but contains tags, keys, or markers to represent hierarchy and nesting.

- **Common formats and sources:** JSON, XML, YAML, API payloads, log files, IoT telemetry, and emails with headers.
- **Storage:** Document databases (MongoDB), object storage, or modern lakehouses and warehouses with native JSON support.
- **Trade-offs:** Adapts well to evolving fields, although schema drift and nested structures can complicate processing.

#### 3. Unstructured Data

Content without a predefined tabular or comparable structured data model.

- **Common formats and sources:** Images, audio, video, PDFs, contracts, raw text, support tickets, and social media posts.
- **Storage:** Object storage (Amazon S3, Google Cloud Storage) and data lakes, often paired with metadata tables or vector indexes for search and AI.
- **Trade-offs:** Carries rich context and may be searched using metadata, full-text search, preprocessing, embeddings, NLP, or computer vision models.

### Comparison of Data Types

| Dimension | Structured | Semi-Structured | Unstructured |
|---|---|---|---|
| Schema | Fixed or predefined | Flexible, tags and nesting | No predefined tabular schema |
| Organization | Rows and columns | Keys, tags and nested structures | Free-form content |
| Primary querying | SQL and joins | JSON queries and parsers | Full-text search, vector search, ML/NLP |
| Examples | SQL tables, CSV | JSON, XML, YAML | Images, audio, video, text |
| Best fit | Transactions, BI, metrics | APIs, events, configurations, logs | Media, documents, RAG |

---

## Introduction to Databases

A **database** is an organized collection of related data that can be stored, managed, and retrieved efficiently.

Databases are commonly managed using a Database Management System (DBMS).

A database system:

- Supports storing, searching, updating, and deleting information.
- Organizes data according to an appropriate data model.
- Uses constraints, permissions, and other controls to protect data and maintain its validity.

### Working of Databases

Users and applications send requests to the DBMS, which interprets them and carries out the required operations on the stored data.

A DBMS may provide transaction handling, backup, and recovery features.

It can optimize queries and manage how data is stored, depending on the specific DBMS.

### Characteristics of the Database Approach

- **Self-describing nature (metadata):** Maintains both the actual data and a catalog describing its structure, including tables, columns, data types, and constraints.

- **Data abstraction and independence:** Separates how applications view data from how it is physically stored, reducing the impact of certain schema or storage changes on applications.

- **Multiple views:** Allows different users or applications to see customized portions of the same underlying data.

- **Controlled redundancy and integrity:** Minimizes unnecessary duplicate data and enforces rules such as primary keys, foreign keys, NOT NULL, and CHECK constraints.

- **Multi-user sharing and concurrency control:** Coordinates simultaneous reads and writes, often backed by transaction guarantees.

- **Security and recovery:** Supports authentication, role-based access, encryption, backups, and crash recovery, depending on the DBMS.

### Why We Need Databases

- **Preventing inconsistency and duplicates:** Updating a customer's address in multiple separate files may leave outdated copies. A centralized database can provide a consistent source of information.

- **Fast querying at scale:** Indexes and query engines can retrieve relevant records efficiently without scanning every record.
=======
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


- **Safe concurrent writes:** Appropriate transaction controls help prevent race conditions, such as two buyers claiming the last available seat simultaneously.


- **Governance and compliance:** Centralizes auditing, permissions, and backups instead of scattering sensitive data across different devices.

- **Efficient data management:** Provides mechanisms to organize, retrieve, modify, and maintain large amounts of data.

### Data Redundancy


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


Data redundancy refers to the duplication of the same data in multiple locations within a database or across different storage systems.


Uncontrolled data redundancy can lead to:

- Increased storage requirements
- Update anomalies
- Data inconsistency
- Increased maintenance complexity

#### Example

Consider two tables containing student information.

**Student Records**

| Student ID | Name | Phone Number |
|---|---|---|
| 101 | Student A | 9876500001 |

**Library Records**

| Student ID | Name | Phone Number |
|---|---|---|
| 101 | Student A | 9876500001 |

The student's name and phone number are stored in multiple locations, resulting in data redundancy.

Not all redundancy is undesirable. Controlled redundancy may be intentionally introduced for performance, replication, or availability.

### Data Inconsistency

Data inconsistency occurs when different copies or representations of the same data contain conflicting values.

#### Example

Suppose a student updates their phone number in the student records, but the library records are not updated.

| Source | Student ID | Phone Number |
|---|---|---|
| Student Records | 101 | 9876500002 |
| Library Records | 101 | 9876500001 |

Both records refer to the same student but contain different phone numbers.

This creates data inconsistency.

```mermaid
flowchart TD
    A["Duplicate Data"] --> B["Multiple Copies"]
    B --> C["One Copy Updated"]
    B --> D["Other Copy Not Updated"]
    C --> E["Conflicting Values"]
    D --> E
    E --> F["Data Inconsistency"]

    classDef normal fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef warning fill:#b45309,color:#ffffff,stroke:#d97706
    classDef error fill:#991b1b,color:#ffffff,stroke:#dc2626

    class A,B normal
    class C,D warning
    class E,F error
```

### Data Redundancy vs Data Inconsistency

| Feature | Data Redundancy | Data Inconsistency |
|---|---|---|
| Meaning | Duplication of data | Conflicting values for the same data |
| Cause | Multiple copies of data | Copies are not updated consistently |
| Impact | Increased storage and maintenance | Incorrect or unreliable information |
| Example | Same phone number stored in multiple tables | Different phone numbers for the same student |
| Prevention | Normalization and appropriate database design | Constraints, transactions and controlled updates |

A DBMS helps control redundancy and maintain consistency through appropriate database design, integrity constraints, and transaction management.

### Components of a Database System

- **Data:** The information stored, such as text, numbers, records, and files.

- **Schema:** Defines the structure of data, including fields, data types, and relationships, where applicable.

- **DBMS:** Software that manages the database, such as MySQL or PostgreSQL.

- **Queries:** Instructions used to retrieve or modify data, often written in SQL for relational databases.

- **Users and Applications:** People or software that interact with the database.

- **Hardware:** Physical or virtual computing resources used to store and process data.

- **Procedures:** Rules and instructions for operating, maintaining, and securing the database system.

### Types of Databases

Databases can be classified according to their data models and specialized uses.

These categories are not necessarily mutually exclusive. Some database management systems support multiple data models.

```mermaid
flowchart TD
    A["Databases"]

    A --> B["Relational"]
    A --> C["Hierarchical"]
    A --> D["Network"]
    A --> E["Object-Oriented"]
    A --> F["Common NoSQL Models"]
    A --> G["Vector Databases"]

    F --> H["Document"]
    F --> I["Key-Value"]
    F --> J["Graph"]
    F --> K["Wide-Column"]

    B --> L["MySQL, PostgreSQL"]
    C --> M["IBM IMS"]
    D --> N["IDMS"]
    E --> O["ObjectDB"]
    H --> P["MongoDB"]
    I --> Q["Redis"]
    J --> R["Neo4j"]
    K --> S["Cassandra"]
    G --> T["Qdrant"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#1d4ed8
    classDef category fill:#0f766e,color:#ffffff,stroke:#115e59
    classDef example fill:#334155,color:#ffffff,stroke:#475569

    class A main
    class B,C,D,E,F,G,H,I,J,K category
    class L,M,N,O,P,Q,R,S,T example
```

| Database Type | Description | Example DBMS |
|---|---|---|
| Relational | Stores data as relations, commonly represented as tables | PostgreSQL |
| Hierarchical | Organizes records in a tree structure | IBM IMS |
| Network | Connects records through navigational relationships | IDMS |
| Object-Oriented | Stores persistent objects | ObjectDB |
| Document | Stores document-like records | MongoDB |
| Key-Value | Associates unique keys with values | Redis |
| Graph | Represents entities and relationships as nodes and edges | Neo4j |
| Wide-Column | Organizes data using partition keys and column families | Cassandra |
| Vector | Supports similarity search over vector embeddings | Qdrant |

---

## Introduction to DBMS

### What is DBMS?

A **Database Management System (DBMS)** is software that enables users and applications to define, store, retrieve, update, and manage data in a database.

A DBMS acts as an intermediary between users, applications, and the database.

The **primary goal** of a DBMS is to make data storage and retrieval convenient, efficient, and reliable.

```mermaid
flowchart LR
    U["Users"]
    A["Applications"]
    D["Database Management System"]
    B[("Database")]
    M["Metadata and System Catalog"]

    U -->|"Requests"| A
    A -->|"Queries or API Requests"| D
    D -->|"Read and Write"| B
    B -->|"Stored Data"| D
    D -->|"Results"| A
    A -->|"Response"| U
    D --- M

    classDef user fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef application fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef dbms fill:#7c3aed,color:#ffffff,stroke:#6d28d9
    classDef database fill:#b45309,color:#ffffff,stroke:#d97706
    classDef metadata fill:#334155,color:#ffffff,stroke:#64748b

    class U user
    class A application
    class D dbms
    class B database
    class M metadata
```

A DBMS may provide the following capabilities:

- Connects databases with applications and users.
- Allows users to create, update, and query databases.
- Provides data integrity, consistency, and security mechanisms.
- Helps reduce unnecessary data redundancy.
- Supports concurrent data access.
- Provides transaction management.
- Provides backup and recovery capabilities.
- Processes requests through query languages or APIs.

Available features depend on the specific DBMS.

### Objectives of DBMS

- **Data Availability:** Keeps data accessible in a usable format when and where applications need it.

- **Data Integrity and Consistency:** Enforces rules such as keys, constraints, and validation to maintain accurate and consistent records.

- **Data Security and Privacy:** Restricts reads and writes using authentication, roles, permissions, and encryption.

- **Data Independence:** Reduces the impact of certain storage and schema changes on application code.

- **Controlled Redundancy:** Minimizes unnecessary duplicate data, often through normalization, to prevent update anomalies.

- **Efficient Data Access:** Provides mechanisms to retrieve and modify data efficiently.

### Characteristics of DBMS

- **Self-describing nature:** Maintains metadata such as schema definitions, tables, columns, data types, constraints, and indexes.

- **Insulation between programs and data:** Applications interact through query languages or APIs rather than hardcoding physical storage details.

- **Multiple views of data:** Supports customized perspectives for different users or roles.

- **Multi-user and concurrent access:** Coordinates simultaneous reads and writes.

- **Transaction support:** Where supported, atomic transactions group operations so they succeed together or are rolled back.

### Functions of DBMS

#### 1. Data Dictionary Management

Maintains metadata and schema definitions.

#### 2. Data Storage and Retrieval

Manages records, indexes, caches, and storage structures.

#### 3. Query Processing and Optimization

Processes SQL or other query languages and selects efficient execution plans.

#### 4. Transaction and Concurrency Management

Handles transaction execution, isolation, locks, commits, and rollbacks.

#### 5. Backup and Recovery

Uses mechanisms such as logs, backups, and snapshots to restore data after failures.

#### 6. Security and Access Control

Manages authentication, authorization, privileges, and auditing.

#### 7. Application and Reporting Interfaces

Connects with application code, APIs, reporting tools, and analytical systems.

### Advantages and Disadvantages of DBMS

| Advantages | Disadvantages or Trade-offs |
|---|---|
| Controlled redundancy | Setup and maintenance complexity |
| Improved data consistency | Hardware and operational costs |
| Shared access and concurrency control | Requires appropriate administration |
| Security and integrity controls | Failures may affect multiple applications |
| Backup and recovery capabilities | Migration and performance tuning may require effort |
| Data independence | Additional resource requirements |
| Efficient data retrieval | Learning and training requirements |

---

## Database vs DBMS vs Database System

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


### Database

A database is the organized collection of data itself.

### DBMS


A DBMS is the software used to manage that data.

### Database System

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


A database system is the complete ecosystem combining the database, DBMS, applications, users, and supporting infrastructure.

### Comparison

| Feature | Database | DBMS | Database System |
|---|---|---|---|
| Definition | Organized collection of data | Database management software | Complete working ecosystem |
| Primary Role | Stores facts, records and relationships | Creates, queries, secures and maintains data | Delivers end-to-end functionality |
| Analogy | Books inside a library | Librarian and catalog system | Entire library, staff, books and visitors |
| Examples | Student records, product inventory | MySQL, PostgreSQL, MongoDB | Railway booking system, banking application |


---

## Introduction to RDBMS

RDBMS stands for **Relational Database Management System**.

An RDBMS is a type of DBMS based on the relational model.

Data is represented in tables containing rows (tuples) and columns (attributes).

Relationships between tables can be established using primary keys and foreign keys.

### Characteristics of RDBMS

- Organizes data into tables.
- Represents records using rows and attributes using columns.
- Supports relationships between tables.
- Maintains data integrity using constraints.
- Typically supports SQL for data manipulation and retrieval.
- Commonly supports transaction management.
- Helps reduce unnecessary data redundancy through normalization.

### Examples of RDBMS

- MySQL
- PostgreSQL
- Oracle Database
- Microsoft SQL Server
- SQLite

### Relationship Between DBMS and RDBMS

Every RDBMS is a DBMS, but not every DBMS is an RDBMS.

```mermaid
flowchart TD
    A["Database Management System"]

    A --> B["Relational DBMS"]
    A --> C["Other DBMS Models"]

    B --> D["MySQL"]
    B --> E["PostgreSQL"]
    B --> F["Oracle Database"]
    B --> G["SQLite"]

    C --> H["Document"]
    C --> I["Graph"]
    C --> J["Key-Value"]

    H --> K["MongoDB"]
    I --> L["Neo4j"]
    J --> M["Redis"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef relational fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef other fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef example fill:#334155,color:#ffffff,stroke:#64748b

    class A main
    class B relational
    class C,H,I,J other
    class D,E,F,G,K,L,M example
```

### DBMS vs RDBMS

| Feature | DBMS in General | RDBMS |
|---|---|---|
| Scope | Broad category | Specific type of DBMS |
| Data Model | Depends on the system | Relational model |
| Storage | Tables, documents, graphs or other structures | Relations represented as tables |
| Relationships | Model-dependent | Keys and relational operations |
| Redundancy | Depends on database design | Often reduced through normalization |
| Concurrent Access | Implementation-dependent | Commonly supported |
| ACID Transactions | Implementation-dependent | Commonly supported |
| Query Language | System-dependent | Typically SQL |
| Examples | MongoDB, Redis | MySQL, PostgreSQL, Oracle Database |

**Note:** RDBMS is a subset of DBMS. MongoDB and Redis are listed as non-relational examples for comparison. Relational systems are also included in the broader DBMS category.

---

## Database Languages

Database languages are used to define, manipulate, retrieve, and control data inside a Database Management System.

SQL commands are commonly grouped into five educational categories.

Exact classifications and supported commands vary by DBMS.

```mermaid
flowchart TD
    A["SQL Commands"]

    A --> B["DDL"]
    A --> C["DML"]
    A --> D["DQL"]
    A --> E["DCL"]
    A --> F["TCL"]

    B --> B1["Define Structure"]
    C --> C1["Modify Data"]
    D --> D1["Retrieve Data"]
    E --> E1["Control Access"]
    F --> F1["Manage Transactions"]

    B1 --> B2["CREATE, ALTER, DROP, TRUNCATE, RENAME"]
    C1 --> C2["INSERT, UPDATE, DELETE, MERGE"]
    D1 --> D2["SELECT"]
    E1 --> E2["GRANT, REVOKE"]
    F1 --> F2["COMMIT, ROLLBACK, SAVEPOINT"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef category fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef purpose fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef command fill:#334155,color:#ffffff,stroke:#64748b

    class A main
    class B,C,D,E,F category
    class B1,C1,D1,E1,F1 purpose
    class B2,C2,D2,E2,F2 command
```

### 1. DDL — Data Definition Language

DDL defines and modifies the structure of database objects.

It deals primarily with the database schema rather than directly manipulating individual records.

#### Commands

| Command | Purpose |
|---|---|
| CREATE | Creates a database object |
| ALTER | Modifies an existing database object |
| DROP | Removes a database object |
| TRUNCATE | Removes all records from a table |
| RENAME | Changes the name of a database object, where supported |

#### Example

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100)
);
```

**Note:** Transaction and rollback behavior of DDL commands depends on the specific DBMS.

PostgreSQL supports transactional execution of many DDL statements, whereas MySQL implicitly commits many DDL statements.

### 2. DML — Data Manipulation Language

DML is used to insert, update, and delete records stored in a database.

#### Commands

| Command | Purpose |
|---|---|
| INSERT | Adds new records |
| UPDATE | Modifies existing records |
| DELETE | Removes records |
| MERGE | Performs conditional insert, update or delete operations, depending on the DBMS |

#### Example

```sql
INSERT INTO students (student_id, name)
VALUES (1, 'Meenakshi');
```

**Note:** Whether changes are committed automatically depends on transaction and autocommit settings.

### 3. DQL — Data Query Language

DQL is used to retrieve data from a database without modifying the stored records.

#### Command

- SELECT

#### Example

```sql
SELECT *
FROM students
ORDER BY student_id;
```

**Note:** Some references classify SELECT under DML rather than treating DQL as a separate category.

### 4. DCL — Data Control Language

DCL manages database access and user privileges.

#### Commands

| Command | Purpose |
|---|---|
| GRANT | Provides privileges to users or roles |
| REVOKE | Removes privileges from users or roles |

### 5. TCL — Transaction Control Language

TCL manages transactions and controls how database changes are committed or rolled back.

#### Commands

| Command | Purpose |
|---|---|
| COMMIT | Completes a transaction and saves its changes |
| ROLLBACK | Reverses uncommitted transaction changes |
| SAVEPOINT | Creates a point within a transaction to which changes can be rolled back |

### Summary of Database Languages

| Category | Full Form | Purpose | Commands |
|---|---|---|---|
| DDL | Data Definition Language | Defines database structure | CREATE, ALTER, DROP, TRUNCATE, RENAME |
| DML | Data Manipulation Language | Modifies records | INSERT, UPDATE, DELETE, MERGE |
| DQL | Data Query Language | Retrieves records | SELECT |
| DCL | Data Control Language | Manages access | GRANT, REVOKE |
| TCL | Transaction Control Language | Manages transactions | COMMIT, ROLLBACK, SAVEPOINT |

**Note:** Command availability, syntax, and transaction behavior may vary across database management systems.

### DELETE vs DROP vs TRUNCATE

DELETE, DROP, and TRUNCATE are SQL commands used to remove records or database objects.

However, they differ in their purpose and behavior.

#### DELETE

DELETE is a DML command used to remove records from a table.

- Can remove selected records using a WHERE clause.
- Can remove all records if WHERE is omitted.
- Preserves the table structure.
- Rollback depends on transaction settings and DBMS support.

```sql
DELETE FROM students
WHERE student_id = 101;
```

#### TRUNCATE

TRUNCATE is commonly classified as a DDL command used to remove all records from a table.

- Removes all records from the table.
- Does not support a WHERE clause.
- Preserves the table structure.
- Is often more efficient than deleting all records using DELETE.
- Rollback and identity-reset behavior depend on the DBMS.

```sql
TRUNCATE TABLE students;
```

#### DROP

DROP is a DDL command used to remove an entire database object.

- Removes the table definition and its stored records.
- Does not support a WHERE clause for selecting records.
- Associated indexes and constraints belonging to the table are generally removed.
- Dependencies and rollback behavior depend on the DBMS.

```sql
DROP TABLE students;
```

### Comparison of DELETE, TRUNCATE and DROP

| Feature | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Command Category | DML | DDL | DDL |
| Purpose | Removes records | Removes all records | Removes a database object |
| WHERE Clause | Supported | Not supported | Not applicable |
| Selected Records | Can remove selected records | Cannot remove selected records | Not applicable |
| Table Structure | Preserved | Preserved | Removed |
| Table Exists After Execution | Yes | Yes | No |
| Rollback | Transaction-dependent | DBMS-dependent | DBMS-dependent |
| Performance | Depends on workload | Often efficient for removing all rows | Not directly comparable |

```mermaid
flowchart TD
    A["Remove Data or Database Objects"]

    A --> B["DELETE"]
    A --> C["TRUNCATE"]
    A --> D["DROP"]

    B --> E["Selected or All Records Removed"]
    C --> F["All Records Removed"]
    D --> G["Entire Table Removed"]

    E --> H["Table Structure Preserved"]
    F --> H
    G --> I["Table Structure Removed"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef command fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef preserved fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef removed fill:#991b1b,color:#ffffff,stroke:#dc2626

    class A main
    class B,C,D command
    class E,F,H preserved
    class G,I removed
```

**Important:** Transaction behavior differs across database management systems.

For example, PostgreSQL supports transactional execution of TRUNCATE, whereas MySQL generally performs an implicit commit for TRUNCATE TABLE.

The examples above demonstrate individual commands. They should not be executed sequentially on a table containing important data.

---

## CRUD Operations

CRUD represents the four fundamental operations performed on stored data.

- **C — Create**
- **R — Read**
- **U — Update**
- **D — Delete**

| Operation | Purpose | SQL Command |
|---|---|---|
| Create | Adds a new record | INSERT |
| Read | Retrieves existing records | SELECT |
| Update | Modifies existing records | UPDATE |
| Delete | Removes existing records | DELETE |

**Note:** CRUD Create refers to inserting records, not the DDL command CREATE TABLE.

---

## Applications of Database Systems

Database Management Systems are essential for storing, retrieving, and managing structured, semi-structured, and unstructured data across modern industries.

### 1. Banking and Finance

- **Account and Customer Management:** Stores customer profiles, KYC details, account balances, and credit histories.

- **Transaction Processing:** Handles deposits, withdrawals, UPI/NEFT transfers, and ATM operations using appropriate transaction controls to maintain data consistency.

- **Loan and Credit Card Tracking:** Manages EMI schedules, interest calculations, credit limits, and repayment records.

- **Fraud Detection:** Stores transaction patterns that can be analyzed by fraud detection systems.

### 2. Education

- **Student Information Systems (SIS):** Maintains student enrollments, personal records, attendance, and disciplinary records.

- **Course and Faculty Management:** Tracks course catalogs, class schedules, faculty assignments, and classroom allocations.

- **Examinations and Grading:** Stores examination results, GPA/CGPA calculations, transcripts, and degree certifications.

- **Learning Management Systems (LMS):** Manages assignments, quizzes, learning content, and student progress.

### 3. Healthcare

- **Electronic Health Records (EHR):** Centralizes patient medical histories, diagnoses, allergies, laboratory reports, and prescriptions.

- **Hospital and Appointment Management:** Coordinates doctor schedules, outpatient bookings, bed availability, and surgery schedules.

- **Pharmacy and Inventory Control:** Tracks medicine stock levels, batch numbers, expiration dates, and supplier orders.

- **Billing and Insurance Claims:** Maintains patient billing, insurance policy information, and claim records.

### 4. E-Commerce

- **Product Catalogs:** Organizes products with descriptions, pricing, images, categories, and customer reviews.

- **Inventory and Supply Chain:** Tracks stock availability across warehouses, order fulfillment, and shipping.

- **Order and Payment Processing:** Manages shopping carts, checkout workflows, payment records, returns, and refunds.

- **Recommendation Engines:** Stores user browsing and purchase history that recommendation systems can analyze.

### 5. Social Media

- **User Profiles and Connections:** Stores account records, password hashes where applicable, bios, privacy settings, and social relationships.

- **Content and Media Storage:** Manages posts, comments, likes, shares, messages, and media metadata.

- **Feed Generation:** Retrieves recent interactions and user preferences for personalized timelines.

- **Analytics and Ad Targeting:** Tracks engagement metrics and user interests.

### 6. Artificial Intelligence and Machine Learning (AI/ML)

#### Training Dataset Management

Manages dataset records and metadata required for training machine learning models.

Large media files may reside in object storage, with dataset versioning handled by specialized tools.

Applications include:

- Training dataset storage
- Data preprocessing pipelines
- Dataset metadata management
- Data quality management
- Dataset version tracking

#### Feature Stores

A feature store is a system used to manage, store, and serve machine learning features.

It helps models access consistent features during training and inference.

Feature stores may use databases and other storage systems as their underlying infrastructure.

Applications include:

- Feature reuse
- Feature versioning and management
- Consistent training and inference data
- Real-time feature retrieval
- Reducing training-serving skew

Examples:

- Feast
- Tecton

#### Vector Databases

A vector database stores and indexes high-dimensional vector embeddings to support similarity search.

Vector embeddings are numerical representations of data such as text, images, or audio.

Applications include:

- Semantic search
- Recommendation systems
- Image similarity search
- Retrieval-Augmented Generation (RAG)
- AI assistants and chatbots

Examples:

- Qdrant
- Milvus
- Weaviate

#### Model Registry and Logging

A model registry is a centralized system used to manage machine learning models throughout their lifecycle.

A model registry typically manages:

- Model versions
- Model metadata
- References to model artifacts
- Model lineage
- Deployment or approval status
- References to experiment runs and evaluation metrics

Production prediction logs are usually stored separately in monitoring systems, logging platforms, or databases.

These logs can help track:

- Model inputs and predictions, where appropriate
- Inference latency
- Prediction errors
- Model performance, when suitable evaluation data is available
- Data drift
- Changes in prediction distributions

Model registries and monitoring systems work together to support reliable machine learning applications.

**Examples of Model Registries:**

- MLflow Model Registry
- Weights & Biases Registry

**Examples of Monitoring and Logging Tools:**

- Evidently — ML monitoring and evaluation
- Prometheus — Metrics collection and monitoring
- Elasticsearch — Log storage and search

---

## Examples of Database Management Systems

| DBMS | Database Model |
|---|---|
| MySQL | Relational |
| PostgreSQL | Relational |
| Oracle Database | Relational and multi-model capabilities |
| Microsoft SQL Server | Relational |
| SQLite | Relational |
| MongoDB | Document |
| Redis | Key-Value and data structures |
| Neo4j | Graph |
| Cassandra | Wide-Column |
| Qdrant | Vector |

---

## Practical Example — Student Database

Consider a university that needs to store and manage student records.

The following example demonstrates basic database creation and CRUD operations using SQL.

Run this example in a fresh practice database where the students table does not already exist.

### Step 1: Create a Table

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    branch VARCHAR(50)
);
```

The table contains three columns:

- student_id: Unique identifier for each student.
- name: Name of the student.
- branch: Academic branch of the student.

### Step 2: Insert Records

```sql
INSERT INTO students (student_id, name, branch)
VALUES (1, 'Meenakshi', 'CSE');
```

```sql
INSERT INTO students (student_id, name, branch)
VALUES (2, 'Asha', 'IT');
```

### Step 3: Retrieve Records

```sql
SELECT *
FROM students
ORDER BY student_id;
```

#### Expected Output

| student_id | name | branch |
|---|---|---|
| 1 | Meenakshi | CSE |
| 2 | Asha | IT |

### Step 4: Update Records

```sql
UPDATE students
SET branch = 'AIML'
WHERE student_id = 1;
```

This query updates the branch of the student whose student_id is 1.

### Step 5: Delete Records

```sql
DELETE FROM students
WHERE student_id = 2;
```

This query removes the student whose student_id is 2.

### Step 6: Retrieve Updated Records

```sql
SELECT *
FROM students
ORDER BY student_id;
```

#### Expected Output

| student_id | name | branch |
|---|---|---|
| 1 | Meenakshi | AIML |

**Note:** SQL does not guarantee the order of returned rows unless an ORDER BY clause is specified.

The ORDER BY student_id clause ensures that the results are displayed in ascending order of student IDs.

---

## Quick Revision Notes

| Term | Meaning |
|---|---|
| Data | Raw facts, figures or observations |
| Information | Data interpreted in a meaningful context |
| Metadata | Data describing other data |
| Database | Organized collection of data |
| DBMS | Software used to manage databases |
| RDBMS | DBMS based on the relational model |
| Schema | Logical definition of database structure |
| Data Dictionary | Repository of database metadata |
| Data Redundancy | Duplication of data |
| Data Inconsistency | Conflicting values representing the same data |
| Data Integrity | Accuracy and validity of data |
| Data Consistency | Maintaining data without contradictions and according to applicable rules |
| Data Independence | Reducing dependencies between data organization and applications |
| SQL | Structured Query Language |
| CRUD | Create, Read, Update and Delete |
| DDL | Data Definition Language |
| DML | Data Manipulation Language |
| DQL | Data Query Language |
| DCL | Data Control Language |
| TCL | Transaction Control Language |
| DELETE | Removes selected or all records from a table |
| TRUNCATE | Removes all records while preserving the table structure |
| DROP | Removes a database object, such as a table |
| ORDER BY | Specifies the order of query results |
| Feature Store | System for managing and serving ML features |
| Vector Database | Database designed to support vector similarity search |
| Model Registry | Manages model versions, metadata and lifecycle |

### Key Takeaways

- Data becomes information when interpreted in a meaningful context.
- Metadata describes the properties and structure of data.
- A database stores organized data.
- A DBMS manages databases.
- A database system includes the database, DBMS, and supporting environment.
- Every RDBMS is a DBMS, but not every DBMS is an RDBMS.
- Uncontrolled data redundancy can lead to data inconsistency.
- SQL commands are commonly classified into DDL, DML, DQL, DCL, and TCL.
- Transaction behavior varies between database management systems.
- DELETE removes records, TRUNCATE removes all records, and DROP removes the database object.
- SQL result ordering is not guaranteed without ORDER BY.
- Database design, constraints, and transaction controls help maintain data integrity.
- Databases are fundamental to software engineering, data science, AI, ML, and generative AI applications.

---

## Interview Questions

### Beginner-Level Questions

1. What is data?
2. What is the difference between data and information?
3. What is metadata?
4. What is a database?
5. What is a DBMS?
6. Why do we need a DBMS?
7. What are the different types of data?
8. What is a data dictionary?
9. What are the components of a database system?
10. What are the different types of databases?

### Conceptual Questions

11. What is the difference between a database and a DBMS?
12. What is the difference between DBMS and RDBMS?
13. Is every DBMS an RDBMS? Explain.
14. What are the advantages and disadvantages of DBMS?
15. What is data redundancy?
16. What is data inconsistency?
17. What is data integrity?
18. What is data independence?
19. What is the difference between structured and semi-structured data?
20. What are the main functions of a DBMS?

### SQL-Based Questions

21. What are the different categories of SQL commands?
22. What is the difference between DDL and DML?
23. What is the purpose of DCL?
24. What is the purpose of TCL?
25. Can DDL statements be rolled back in every DBMS?
26. What are CRUD operations?
27. What is the difference between CREATE TABLE and INSERT?
28. What is the difference between DELETE, DROP, and TRUNCATE?

### AI/ML-Based Questions

29. How are databases used in machine learning?
30. What is a vector database?
31. What is a feature store?
32. How are vector databases used in RAG systems?
33. What is the purpose of a model registry?

---

## Further Reading

### Books

- **Database System Concepts** — Abraham Silberschatz, Henry F. Korth, and S. Sudarshan.
- **Fundamentals of Database Systems** — Ramez Elmasri and Shamkant B. Navathe.

### Official Documentation

#### Relational Databases

- [MySQL Documentation](https://dev.mysql.com/doc/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [SQLite Documentation](https://www.sqlite.org/docs.html)

#### Non-Relational Databases

- [MongoDB Documentation](https://www.mongodb.com/docs/)
- [Redis Documentation](https://redis.io/docs/latest/)
- [Neo4j Documentation](https://neo4j.com/docs/)
- [Apache Cassandra Documentation](https://cassandra.apache.org/doc/latest/)

#### AI/ML Data Infrastructure

- [Qdrant Documentation](https://qdrant.tech/documentation/)
- [Feast Documentation](https://docs.feast.dev/)
- [MLflow Documentation](https://mlflow.org/docs/latest/)

### Additional Learning Resources

- [CMU Database Systems](https://15445.courses.cs.cmu.edu/)
- [Database System Concepts — Official Book Website](https://www.db-book.com/)
- [Mermaid Flowchart Documentation](https://mermaid.js.org/syntax/flowchart.html)
=======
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


