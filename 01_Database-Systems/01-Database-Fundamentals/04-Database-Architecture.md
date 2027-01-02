# 04 — Database Architecture

## Table of Contents

- Introduction to Database Architecture
- Database Abstraction
- Levels of Data Abstraction
- Database Schema
- Database Instance
- Schema vs Instance
- ANSI/SPARC Three-Schema Architecture
- Schema Mappings
- Introduction to Data Independence
- Application Deployment Architecture
- One-Tier Architecture
- Two-Tier Architecture
- Three-Tier Architecture
- N-Tier Architecture
- Layers vs Tiers
- Client-Server Architecture
- Centralized Database Architecture
- Distributed Database Architecture
- Comparison of Deployment Architectures
- Three-Schema vs Three-Tier Architecture
- Real-World Architecture Examples
- Practical: Spring Boot Database Architecture
- Applications in AI/ML
- Quick Revision Notes
- Interview Questions and Answers
- Learning Outcomes
- References

---

## 1. Introduction to Database Architecture

Database architecture describes how a database system is organized, how its components interact, how information is represented, and how applications communicate with the database.

It helps explain:

- How data is represented internally.
- How users access information.
- How storage details are hidden from users.
- How applications communicate with a DBMS.
- How database components are organized.
- How databases can be deployed across computing systems.

Database architecture can be studied from different perspectives.

| Perspective | Main Focus |
|---|---|
| Data abstraction | How database details are hidden |
| Three-schema architecture | Separation of database descriptions |
| Application deployment | Organization of application and database tiers |
| Client-server architecture | Communication between clients and servers |
| Database distribution | Placement and management of data across systems |

```mermaid
flowchart TD
    A["Database Architecture"]

    A --> B["Data Abstraction"]
    A --> C["Three-Schema Architecture"]
    A --> D["Application Deployment"]
    A --> E["Database Distribution"]

    B --> B1["Physical Level"]
    B --> B2["Logical Level"]
    B --> B3["View Level"]

    C --> C1["External Schema"]
    C --> C2["Conceptual Schema"]
    C --> C3["Internal Schema"]

    D --> D1["One-Tier"]
    D --> D2["Two-Tier"]
    D --> D3["Three-Tier"]
    D --> D4["N-Tier"]

    E --> E1["Centralized"]
    E --> E2["Distributed"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef category fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef detail fill:#334155,color:#ffffff,stroke:#64748b

    class A main
    class B,C,D,E category
    class B1,B2,B3,C1,C2,C3,D1,D2,D3,D4,E1,E2 detail
```

These perspectives describe different aspects of a database system and can coexist within the same application.

---

## 2. Database Abstraction

Data abstraction is the process of hiding unnecessary implementation details while presenting information at an appropriate level.

Database systems involve complex operations such as:

- File management.
- Storage allocation.
- Index management.
- Query processing.
- Memory management.
- Transaction processing.
- Concurrency control.

Users do not normally need to understand these internal operations to retrieve or modify information.

A DBMS provides abstractions that allow users and applications to interact with data without directly managing its physical representation.

### Example

Consider the following SQL query:

```sql
SELECT student_id, name
FROM students
WHERE student_id = 101;
```

The user specifies which information is required.

The user does not normally specify:

- The exact storage location of the record.
- Which storage page contains the record.
- How the record is encoded.
- Whether an index should be used.
- How the DBMS manages its memory buffers.

The DBMS determines an appropriate execution strategy.

```mermaid
flowchart TD
    A["User or Application"]
    A --> B["SQL Query"]
    B --> C["DBMS"]

    C --> D["Query Processing"]
    D --> E["Storage and Access Operations"]
    E --> F[("Stored Data")]

    F -->|"Retrieved Data"| E
    E --> D
    D --> C
    C -->|"Query Result"| A

    classDef user fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef dbms fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,B user
    class C,D,E dbms
    class F storage
```

---

### 2.1 Need for Data Abstraction

#### 1. Reduces Complexity

Users can work with meaningful database structures without understanding every internal implementation detail.

#### 2. Supports Data Independence

Certain changes at one abstraction level can be made without requiring changes at higher levels.

#### 3. Improves Usability

Users can retrieve information using database interfaces and query languages.

#### 4. Supports Different User Requirements

Different users may require different representations of the same database.

For example:

- Students need academic results.
- Teachers need attendance and marks.
- Administrators need registration and fee information.

#### 5. Supports Security

User-specific views and appropriate access privileges can restrict access to sensitive information.

Abstraction alone does not guarantee security. Proper authorization must also be configured.

#### 6. Improves Maintainability

Applications can depend on stable interfaces rather than internal storage details.

#### 7. Supports Performance Improvements

Database administrators may modify indexes or storage organization without changing the logical meaning of application queries.

---

## 3. Levels of Data Abstraction

Database abstraction is commonly explained using three levels:

1. Physical level.
2. Logical level.
3. View level.

```mermaid
flowchart TD
    A["View Level"]

    A --> B["Logical Level"]

    B --> C["Physical Level"]

    C --> D[("Physical Storage")]

    A --- E["User-Specific Representation"]
    B --- F["Overall Database Structure"]
    C --- G["Storage and Access Details"]

    classDef view fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef logical fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef physical fill:#334155,color:#ffffff,stroke:#64748b
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,E view
    class B,F logical
    class C,G physical
    class D storage
```

---

### 3.1 Physical Level

The physical level is the lowest level of database abstraction.

It describes how information is represented and accessed in storage.

It deals with implementation details such as:

- Storage files.
- Record formats.
- Pages and blocks.
- Index structures.
- File organization.
- Access paths.
- Compression techniques.
- Partitioning strategies.

### Example

A student table may be stored using:

- Database storage files.
- Data pages containing records.
- An index supporting searches by student ID.

```mermaid
flowchart TD
    A["Student Table"]
    A --> B["Database Storage Organization"]

    B --> C["Data Pages"]
    B --> D["Index Structures"]

    C --> E["Page 1"]
    C --> F["Page 2"]
    C --> G["Page 3"]

    E --> H[("Storage Device")]
    F --> H
    G --> H
    D --> H
```

This is a simplified illustration. Actual storage organization depends on the DBMS and its storage engine.

### SQL Example

```sql
CREATE INDEX idx_students_name
ON students(name);
```

The index provides an additional access path that the DBMS may use.

The logical structure of the students table remains unchanged.

However, the index may affect:

- Query execution performance.
- Storage consumption.
- Insert, update, and delete costs.

### Characteristics

- Lowest abstraction level.
- Implementation-oriented.
- Often database-engine-specific.
- Important for database performance.
- Usually hidden from ordinary users.

---

### 3.2 Logical Level

The logical level describes what information is stored and how different data elements are related.

It hides most physical storage details.

It includes:

- Tables or relations.
- Attributes.
- Data types.
- Keys.
- Relationships.
- Integrity constraints.

### Example

Consider a university database containing two tables.

**DEPARTMENTS**

| department_id | department_name |
|---|---|
| 1 | AIML |
| 2 | CSE |

**STUDENTS**

| student_id | name | department_id |
|---|---|---|
| 101 | Meenakshi | 1 |
| 102 | Asha | 2 |
| 103 | Riya | 1 |

The department_id attribute establishes a relationship between the tables.

```mermaid
erDiagram
    DEPARTMENTS ||--o{ STUDENTS : contains

    DEPARTMENTS {
        int department_id PK
        string department_name
    }

    STUDENTS {
        int student_id PK
        string name
        int department_id FK
    }
```

### SQL Example

```sql
CREATE TABLE departments (
    department_id INTEGER PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    department_id INTEGER NOT NULL,

    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

The SQL statements describe the logical structure and integrity requirements.

They do not specify the exact storage location of each record.

### Characteristics

- Intermediate abstraction level.
- Describes the overall logical database structure.
- Defines relationships and constraints.
- Hides many storage implementation details.
- Important for database designers and developers.

---

### 3.3 View Level

The view level is the highest level of database abstraction.

It describes the database representation required by particular users or applications.

Different users may access different subsets or representations of the same underlying information.

### Example

Consider a student database containing:

| student_id | name | branch | marks | fees |
|---|---|---|---|---|
| 101 | Meenakshi | AIML | 92 | 85000 |
| 102 | Asha | CSE | 85 | 85000 |
| 103 | Riya | AIML | 88 | 85000 |

Different users may require different information.

| User | Required Information |
|---|---|
| Student | Own academic information |
| Teacher | Student names and marks |
| Accounts Department | Student IDs and fee information |
| Administrator | Information required for administration |

```mermaid
flowchart TD
    A["Teacher View"]
    B["Student View"]
    C["Accounts View"]
    D["Administrator View"]

    A --> E["Logical Database"]
    B --> E
    C --> E
    D --> E

    E --> F["Physical Storage Organization"]
    F --> G[("Database Storage")]

    classDef view fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef logical fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef physical fill:#334155,color:#ffffff,stroke:#64748b
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,B,C,D view
    class E logical
    class F physical
    class G storage
```

### SQL View Example

Assume that the students table contains marks and fees.

```sql
CREATE VIEW teacher_view AS
SELECT student_id, name, marks
FROM students;
```

Retrieve information through the view.

```sql
SELECT *
FROM teacher_view
ORDER BY student_id;
```

### Expected Output

| student_id | name | marks |
|---|---|---|
| 101 | Meenakshi | 92 |
| 102 | Asha | 85 |
| 103 | Riya | 88 |

The view does not expose the fees column.

### Important Clarifications

- A regular SQL view is generally defined by a stored query.
- A regular view does not normally store a separate copy of its result rows.
- Materialized views are different because they store query results.
- Creating a view alone does not prevent users from accessing the underlying table.
- Appropriate permissions must be configured.
- Restricting students to their own records requires additional authorization or row-level filtering.

An SQL view is one mechanism for implementing a user-specific representation. The theoretical view level is broader than SQL views alone.

### Characteristics

- Highest abstraction level.
- User-oriented.
- Hides unnecessary database details.
- Supports multiple representations.
- Can contribute to access control when combined with permissions.

---

### 3.4 Comparison of Abstraction Levels

| Feature | Physical Level | Logical Level | View Level |
|---|---|---|---|
| Abstraction | Lowest | Intermediate | Highest |
| Main Question | How is data stored? | What data is stored and related? | What information does a user need? |
| Focus | Storage and access | Database structure | User-specific representation |
| Components | Files, pages, indexes | Tables, attributes, constraints | Views and application representations |
| Storage Details | Described | Mostly hidden | Hidden |
| Example | Index structure | Students table | Teacher view |

---

## 4. Database Schema

A database schema is a description of the structure of a database.

It defines how information is organized and what rules apply to it.

Depending on the abstraction level, a schema may describe:

- Tables.
- Attributes.
- Data types.
- Relationships.
- Constraints.
- User-specific representations.
- Physical storage structures.

### Example

```text
STUDENTS(
    student_id,
    name,
    branch,
    marks
)
```

This represents a simplified logical schema for student information.

A schema describes the structure rather than the actual collection of student records.

### Characteristics

- Represents a database definition.
- Usually changes less frequently than stored data.
- Can be modified when requirements change.
- May exist at different abstraction levels.

### Schema Definition Using SQL

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    branch VARCHAR(50) NOT NULL,

    marks INTEGER NOT NULL
        CHECK (marks BETWEEN 0 AND 100)
);
```

The statement defines the table structure and constraints.

It does not insert student records.

---

### 4.1 Physical Schema

The physical schema describes the database at the physical abstraction level.

It may describe:

- File organization.
- Record layouts.
- Index structures.
- Storage allocation.
- Access paths.

### Example

```sql
CREATE INDEX idx_students_branch
ON students(branch);
```

The index changes the available physical access structures without changing the attributes of the students table.

---

### 4.2 Logical Schema

The logical schema describes the overall logical structure of the database.

It includes:

- Relations.
- Attributes.
- Data types.
- Relationships.
- Integrity constraints.

### Example

```text
DEPARTMENTS(
    department_id PRIMARY KEY,
    department_name
)

STUDENTS(
    student_id PRIMARY KEY,
    name,
    department_id FOREIGN KEY
)
```

The logical schema describes the relationship between students and departments without specifying how their records are physically stored.

---

### 4.3 View Schema

A view schema describes the representation of information required by a particular user or application.

In the three-schema architecture, this is associated with an external schema.

A database can have multiple external schemas.

### Example

```text
TeacherView(
    student_id,
    name,
    marks
)

AccountsView(
    student_id,
    fees
)
```

Both representations may be derived from the same underlying database.

---

### 4.4 Types of Database Schemas

```mermaid
flowchart TD
    A["Database Schemas"]

    A --> B["View or External Schema"]
    A --> C["Logical or Conceptual Schema"]
    A --> D["Physical or Internal Schema"]

    B --> E["User-Specific Information"]
    C --> F["Overall Logical Structure"]
    D --> G["Storage Representation"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef schema fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef detail fill:#334155,color:#ffffff,stroke:#64748b

    class A main
    class B,C,D schema
    class E,F,G detail
```

### Important Terminology

The term schema has different meanings depending on context.

In database theory, a schema describes a database at a particular abstraction level.

In PostgreSQL, a schema also refers to a named namespace containing database objects such as tables, views, and functions.

For example:

```sql
CREATE SCHEMA university;
```

This creates a PostgreSQL namespace.

It does not create a new ANSI/SPARC abstraction level.

---

## 5. Database Instance

In database theory, a database instance is the actual collection of information stored in a database at a particular moment.

It is also called a database state or snapshot in this context.

### Example

Consider the following schema:

```text
STUDENTS(student_id, name, branch)
```

### Database State at Time T1

| student_id | name | branch |
|---|---|---|
| 101 | Meenakshi | AIML |
| 102 | Asha | CSE |

Insert another student.

```sql
INSERT INTO students
(student_id, name, branch)
VALUES (103, 'Riya', 'AIML');
```

### Database State at Time T2

| student_id | name | branch |
|---|---|---|
| 101 | Meenakshi | AIML |
| 102 | Asha | CSE |
| 103 | Riya | AIML |

The schema remains unchanged, but the database instance changes.

```mermaid
flowchart TD
    A["Database Schema"]

    A --> B["Database State at T1"]
    A --> C["Database State at T2"]

    B --> D["Two Student Records"]
    C --> E["Three Student Records"]

    B -->|"INSERT Operation"| C
```

### Characteristics

- Represents actual stored information.
- Can change through data modification operations.
- Must satisfy applicable schema constraints to represent a valid state.
- May change frequently.

### Important Terminology

Some database products use the term database instance differently.

For example, an Oracle Database instance refers to memory structures and background processes used to manage database files.

In this chapter, database instance refers to the theoretical database state unless otherwise specified.

---

## 6. Schema vs Instance

| Feature | Schema | Instance |
|---|---|---|
| Meaning | Database description | Actual database state |
| Represents | Structure and rules | Stored information |
| Frequency of Change | Usually less frequent | Potentially frequent |
| Example | Table definition | Current table records |
| Common Operations | CREATE, ALTER, DROP | INSERT, UPDATE, DELETE |
| Analogy | Blueprint | Current contents |

### Example

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    name VARCHAR(100)
);
```

This defines a logical schema.

```sql
INSERT INTO students
VALUES (101, 'Meenakshi');
```

This changes the database state.

```sql
ALTER TABLE students
ADD COLUMN email VARCHAR(100);
```

This changes the schema and may also affect the representation of existing records.

### Programming Analogy

A class definition in Java provides a useful introductory analogy for a schema.

Objects created from that class illustrate individual data instances.

However, a database instance refers to the complete database state, not simply one Java object.

---

## 7. ANSI/SPARC Three-Schema Architecture

The ANSI/SPARC three-schema architecture is a reference architecture for separating database descriptions at different levels.

ANSI stands for American National Standards Institute.

SPARC stands for Standards Planning and Requirements Committee.

The architecture was proposed during the 1970s.

Its major purpose is to separate user-specific representations and the overall logical database description from internal storage details.

It supports the principle of data independence.

### Three Levels

1. External level.
2. Conceptual level.
3. Internal level.

```mermaid
flowchart TD
    U1["User Group A"]
    U2["User Group B"]
    U3["User Group C"]

    U1 --> E1["External Schema A"]
    U2 --> E2["External Schema B"]
    U3 --> E3["External Schema C"]

    E1 <-->|"External-Conceptual Mapping"| C["Conceptual Schema"]
    E2 <-->|"External-Conceptual Mapping"| C
    E3 <-->|"External-Conceptual Mapping"| C

    C <-->|"Conceptual-Internal Mapping"| I["Internal Schema"]

    I --> D[("Stored Database")]

    classDef user fill:#475569,color:#ffffff,stroke:#64748b
    classDef external fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef conceptual fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef internal fill:#334155,color:#ffffff,stroke:#64748b
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class U1,U2,U3 user
    class E1,E2,E3 external
    class C conceptual
    class I internal
    class D storage
```

### Important Characteristics

- Multiple external schemas may exist.
- The reference architecture contains one overall conceptual schema.
- It contains an internal schema describing storage representation.
- Mappings connect adjacent schema levels.
- Changes at one level may be hidden from higher levels.

Modern DBMS products do not necessarily implement the complete reference architecture as three explicitly named components.

However, its principles remain important in database design.

---

### 7.1 External Level

The external level describes database representations for particular users or user groups.

It is associated with the highest level of data abstraction.

Each external schema may describe:

- A subset of database information.
- Renamed attributes.
- Derived information.
- User-specific relationships or representations.

### Example

A university database may provide:

```text
Student External Schema:
    Student ID
    Name
    Academic Results

Teacher External Schema:
    Student ID
    Name
    Attendance
    Marks

Accounts External Schema:
    Student ID
    Fee Amount
    Payment Status
```

Different external schemas can be derived from the same conceptual schema.

### Purpose

- Hide unnecessary information.
- Support different application requirements.
- Provide stable user-facing representations.
- Assist access control when combined with authorization.

---

### 7.2 Conceptual Level

The conceptual level describes the overall logical structure of the database.

It represents the information and relationships of interest to the organization.

It includes:

- Entities or relations.
- Attributes.
- Relationships.
- Data types.
- Integrity constraints.

It does not normally describe detailed physical storage mechanisms.

### Example

A university conceptual schema may contain:

```text
STUDENTS
DEPARTMENTS
COURSES
TEACHERS
ENROLLMENTS
RESULTS
FEES
```

```mermaid
erDiagram
    DEPARTMENTS ||--o{ STUDENTS : contains
    STUDENTS ||--o{ ENROLLMENTS : makes
    COURSES ||--o{ ENROLLMENTS : receives

    DEPARTMENTS {
        int department_id PK
        string department_name
    }

    STUDENTS {
        int student_id PK
        string name
        int department_id FK
    }

    COURSES {
        int course_id PK
        string course_name
    }

    ENROLLMENTS {
        int enrollment_id PK
        int student_id FK
        int course_id FK
    }
```

### Purpose

- Provide a unified logical database description.
- Represent relationships.
- Define integrity requirements.
- Hide internal storage details from higher levels.

### Important Distinction

The conceptual schema in ANSI/SPARC describes the overall logical database structure.

The term conceptual data model, studied in Day 03, commonly refers to a high-level modeling approach such as the ER model.

The terms are related, but they are not always used identically in database design methodologies.

---

### 7.3 Internal Level

The internal level describes the physical representation of the database and its access structures.

It may include:

- Record formats.
- Storage files.
- Page organization.
- Index structures.
- Access paths.
- Storage allocation.

### Example

A DBMS may maintain:

```text
Student Records:
    Stored in database pages

Student ID Access:
    Supported by an index

Department Records:
    Stored in database-managed files
```

```mermaid
flowchart TD
    A["Conceptual Students Relation"]

    A --> B["Internal Representation"]

    B --> C["Record Format"]
    B --> D["Data Pages"]
    B --> E["Index Structure"]

    C --> F[("Database Storage")]
    D --> F
    E --> F
```

### Purpose

- Describe storage implementation.
- Support efficient data access.
- Manage physical representation.
- Hide storage details from external applications.

---

### 7.4 Comparison of Three-Schema Levels

| Feature | External | Conceptual | Internal |
|---|---|---|---|
| Abstraction | Highest | Intermediate | Lowest |
| Focus | User-specific representation | Overall logical structure | Storage representation |
| Number in Reference Architecture | Multiple possible | One | One |
| Example | Teacher view | University database schema | Index and file organization |
| Storage Details | Hidden | Mostly hidden | Described |

### Relationship with Abstraction Levels

| Data Abstraction | ANSI/SPARC Level |
|---|---|
| View level | External level |
| Logical level | Conceptual level |
| Physical level | Internal level |

These are broadly corresponding concepts.

The three-schema architecture additionally emphasizes schema descriptions, mappings, and data independence.

---

## 8. Schema Mappings

Mappings describe how information represented at one schema level corresponds to information at another level.

The three-schema architecture includes:

1. External-conceptual mapping.
2. Conceptual-internal mapping.

Mappings allow requests and results to be translated between levels.

```mermaid
flowchart TD
    A["External Schema"]

    A <-->|"External-Conceptual Mapping"| B["Conceptual Schema"]

    B <-->|"Conceptual-Internal Mapping"| C["Internal Schema"]

    C <--> D[("Stored Data")]
```

---

### 8.1 External-Conceptual Mapping

External-conceptual mapping describes the correspondence between an external schema and the conceptual schema.

It explains how user-specific information is derived from the overall logical database.

### Example

The conceptual schema contains:

```text
STUDENTS(
    student_id,
    name,
    branch,
    marks,
    fees
)
```

The teacher external schema contains:

```text
TeacherView(
    student_id,
    name,
    marks
)
```

The external representation is derived from selected attributes of the conceptual schema.

An SQL view can illustrate this mapping.

```sql
CREATE VIEW teacher_view AS
SELECT student_id, name, marks
FROM students;
```

```mermaid
flowchart TD
    A["Teacher External Schema"]

    A --> B["External-Conceptual Mapping"]

    B --> C["Students Logical Schema"]

    C --> D["student_id"]
    C --> E["name"]
    C --> F["branch"]
    C --> G["marks"]
    C --> H["fees"]

    D -.-> I["Teacher Representation"]
    E -.-> I
    G -.-> I
```

### Purpose

- Translate external requests into logical database operations.
- Derive user-specific information.
- Hide irrelevant attributes.
- Support logical data independence where possible.

---

### 8.2 Conceptual-Internal Mapping

Conceptual-internal mapping describes how the conceptual schema corresponds to the internal representation.

It connects logical database structures with storage and access mechanisms.

### Example

An application executes:

```sql
SELECT name
FROM students
WHERE student_id = 101;
```

The DBMS may use an index to locate the corresponding record.

```mermaid
flowchart TD
    A["Logical Query"]

    A --> B["Conceptual Schema"]

    B --> C["Conceptual-Internal Mapping"]

    C --> D["Physical Access Strategy"]

    D --> E["Index Lookup"]
    D --> F["Table Scan"]

    E --> G[("Stored Records")]
    F --> G
```

The actual access strategy is selected by the DBMS.

The conceptual-internal mapping should not be confused with the query optimizer itself. The mapping describes the correspondence between representations, while query optimization selects an execution strategy.

### Purpose

- Connect logical structures with physical representation.
- Hide storage details from applications.
- Support physical data independence.
- Enable access to stored records.

---

### 8.3 Simplified Request and Response Flow

```mermaid
sequenceDiagram
    participant U as User
    participant E as External Representation
    participant C as Conceptual Representation
    participant I as Internal Representation
    participant D as Stored Data

    U->>E: Request information
    E->>C: Translate external request
    C->>I: Determine required stored information
    I->>D: Perform storage access
    D-->>I: Return stored data
    I-->>C: Produce logical result
    C-->>E: Produce external representation
    E-->>U: Return requested information
```

This is a conceptual illustration of the architecture, not an exact execution pipeline for every DBMS.

---

## 9. Introduction to Data Independence

Data independence is the ability to change a schema at one level without requiring changes to the schema at the next higher level.

The three-schema architecture supports two major forms of data independence.

1. Physical data independence.
2. Logical data independence.

### Physical Data Independence

The ability to modify the internal schema without requiring changes to the conceptual schema.

Example:

Creating an index without changing the logical table definition.

### Logical Data Independence

The ability to modify the conceptual schema without requiring changes to existing external schemas or application programs that depend on them.

Example:

Reorganizing logical tables while preserving an existing compatible view.

```mermaid
flowchart TD
    A["External Schema"]

    B["Conceptual Schema"]

    C["Internal Schema"]

    A <-->|"Logical Data Independence"| B
    B <-->|"Physical Data Independence"| C
```

Logical data independence is generally more difficult to achieve than physical data independence.

Not every schema change can be hidden from applications.

Detailed data independence concepts will be studied in Day 05.

---

## 10. Application Deployment Architecture

Application deployment architecture describes how application responsibilities are distributed across runtime environments or computing infrastructure.

Common responsibilities include:

- Presentation.
- Business logic.
- Data access.
- Data storage.

Depending on the deployment design, these responsibilities may be combined or separated into different tiers.

Common deployment architectures include:

- One-tier architecture.
- Two-tier architecture.
- Three-tier architecture.
- N-tier architecture.

```mermaid
flowchart TD
    A["Application Deployment Architecture"]

    A --> B["One-Tier"]
    A --> C["Two-Tier"]
    A --> D["Three-Tier"]
    A --> E["N-Tier"]

    B --> B1["Local Application and Data"]
    C --> C1["Client and Database Server"]
    D --> D1["Client, Application Server, Database Server"]
    E --> E1["Additional Deployment Tiers"]
```

A tier is not necessarily a single physical machine.

A tier may run across multiple servers, virtual machines, or containers.

---

## 11. One-Tier Architecture

In one-tier architecture, application functionality and database access are deployed together in a local environment.

The application may contain separate software layers, but it does not depend on a separately deployed database server.

### Structure

```mermaid
flowchart TD
    U["User"]

    subgraph T1["Single Deployment Tier"]
        A["User Interface"]
        B["Application Logic"]
        C["Embedded Database Engine"]
        D[("Local Database File")]

        A --> B
        B --> C
        C --> D
    end

    U --> A
```

### Example

A local Python application using SQLite.

```python
import sqlite3

connection = sqlite3.connect("university.db")

cursor = connection.cursor()

cursor.execute("""
    CREATE TABLE IF NOT EXISTS students (
        student_id INTEGER PRIMARY KEY,
        name TEXT NOT NULL
    )
""")

cursor.execute("""
    INSERT OR IGNORE INTO students
    VALUES (101, 'Meenakshi')
""")

connection.commit()

cursor.execute("""
    SELECT student_id, name
    FROM students
    ORDER BY student_id
""")

for row in cursor.fetchall():
    print(row)

connection.close()
```

### Expected Output

For a fresh database:

```text
(101, 'Meenakshi')
```

SQLite runs as an embedded database engine within the application process.

The database is stored locally in this example.

### Advantages

- Simple deployment.
- No separate database server required.
- Low infrastructure requirements.
- Suitable for local and offline applications.
- Convenient for learning and prototyping.

### Limitations

- May be unsuitable for large multi-user workloads.
- Application and storage may share the same failure environment.
- Independent scaling is limited.
- Centralized remote access requires additional design.

### Real-World Applications

- Local desktop applications.
- Offline mobile applications.
- Personal record management.
- Embedded systems.
- Local prototypes.

### Database Example

SQLite is commonly used for embedded database applications.

---

## 12. Two-Tier Architecture

Two-tier architecture separates a client application from a database server.

The client communicates directly with the database server.

The application logic may exist in the client, the database server, or both.

### Structure

```mermaid
flowchart LR
    subgraph T1["Tier 1 — Client"]
        A["User Interface"]
        B["Application Logic"]
        C["Database Driver"]

        A --> B
        B --> C
    end

    subgraph T2["Tier 2 — Database Server"]
        D["DBMS"]
        E[("Database")]

        D --> E
    end

    C <-->|"Database Protocol"| D

    classDef client fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef server fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,B,C client
    class D server
    class E storage
```

### Working

1. The user interacts with the client application.
2. The client prepares a database operation.
3. A database driver communicates with the database server.
4. The DBMS processes the request.
5. The database server returns the result.
6. The client displays the information.

### Java JDBC Example

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class StudentDatabase {

    public static void main(String[] args)
            throws SQLException {

        String url =
            "jdbc:mysql://localhost:3306/university";

        String username =
            System.getenv("DB_USERNAME");

        String password =
            System.getenv("DB_PASSWORD");

        String sql = """
            SELECT student_id, name
            FROM students
            WHERE student_id = ?
            """;

        try (
            Connection connection =
                DriverManager.getConnection(
                    url,
                    username,
                    password
                );

            PreparedStatement statement =
                connection.prepareStatement(sql)
        ) {

            statement.setInt(1, 101);

            try (
                ResultSet result =
                    statement.executeQuery()
            ) {

                while (result.next()) {

                    System.out.println(
                        result.getInt("student_id")
                    );

                    System.out.println(
                        result.getString("name")
                    );
                }
            }
        }
    }
}
```

### Requirements

- Java with support for text blocks.
- MySQL Server.
- MySQL Connector/J dependency.
- A university database.
- A students table containing suitable records.
- Valid DB_USERNAME and DB_PASSWORD environment variables.

The Java application communicates directly with MySQL through JDBC.

Although localhost is used for development, the client and database are separate runtime components.

They can also be deployed on different machines.

### Advantages

- Relatively simple architecture.
- Direct database communication.
- Suitable for controlled client environments.
- No separate application server required.
- Can be effective for small internal applications.

### Limitations

- Client applications require database connectivity.
- Database credentials must be managed securely.
- Client applications may become tightly coupled to the database.
- Updating business logic across clients may be difficult.
- Large numbers of direct database connections may create management challenges.

### Real-World Applications

- Internal desktop management systems.
- Database administration tools.
- Java Swing applications communicating with MySQL.
- Small enterprise applications.

---

## 13. Three-Tier Architecture

Three-tier architecture separates application responsibilities into three deployment tiers.

1. Presentation tier.
2. Application tier.
3. Data tier.

The presentation tier communicates with the application tier.

The application tier communicates with the data tier.

The presentation tier does not directly access the database in this architecture.

```mermaid
flowchart TD
    subgraph T1["Tier 1 — Presentation"]
        A["Web Browser or Mobile Application"]
    end

    subgraph T2["Tier 2 — Application"]
        B["Application Server"]
        C["Business Logic"]
        D["Data Access Components"]

        B --> C
        C --> D
    end

    subgraph T3["Tier 3 — Data"]
        E["Database Server"]
        F[("Database")]

        E --> F
    end

    A <-->|"HTTP or HTTPS"| B

    D <-->|"Database Protocol"| E

    classDef presentation fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef application fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef database fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A presentation
    class B,C,D application
    class E,F database
```

---

### 13.1 Presentation Tier

The presentation tier provides the interface through which users interact with an application.

Responsibilities may include:

- Displaying information.
- Collecting user input.
- Sending requests.
- Displaying application responses.
- Providing user interaction.

### Technologies

- HTML.
- CSS.
- JavaScript.
- React.
- Angular.
- Mobile application interfaces.

The presentation tier should not be trusted to enforce all business or security rules.

Important validation and authorization must also occur on trusted server-side components.

---

### 13.2 Application Tier

The application tier processes requests and implements application behavior.

Responsibilities may include:

- Business rules.
- Request validation.
- Authentication.
- Authorization.
- Transaction coordination.
- Database access.
- Response generation.

### Technologies

- Java Spring Boot.
- Python Django.
- Python FastAPI.
- Node.js.
- ASP.NET Core.

### Example

A Spring Boot application receives a request to retrieve student information.

It validates the request, checks applicable permissions, accesses the database, and returns an appropriate response.

---

### 13.3 Data Tier

The data tier stores and manages application information.

Responsibilities may include:

- Persistent storage.
- Query processing.
- Integrity enforcement.
- Transaction processing.
- Concurrency control.
- Recovery mechanisms.

### Technologies

- MySQL.
- PostgreSQL.
- Oracle Database.
- Microsoft SQL Server.
- MongoDB.

The data tier may contain relational or non-relational database systems.

---

### 13.4 Working of Three-Tier Architecture

Consider a student requesting academic information.

```mermaid
sequenceDiagram
    participant U as User Interface
    participant A as Application Server
    participant D as Database Server

    U->>A: GET /api/students/101

    A->>A: Validate request and permissions

    A->>D: Retrieve student record

    D->>D: Execute database query

    D-->>A: Return matching record

    A->>A: Prepare application response

    A-->>U: Return HTTP response

    U->>U: Display student information
```

### Advantages

- Separates application responsibilities.
- Centralizes business logic.
- Supports independent deployment of tiers.
- Can support independent scaling.
- Reduces the need for direct client access to the database.
- Can simplify client-side application updates.
- Supports centralized authorization and validation.

### Limitations

- Greater deployment complexity.
- Additional network communication.
- Increased infrastructure requirements.
- Requires monitoring across tiers.
- Application tier failures can affect database access.
- Security and reliability still require appropriate implementation.

### Real-World Applications

- E-commerce websites.
- University management portals.
- Online banking applications.
- Hospital management systems.
- Enterprise web applications.
- REST API-based applications.

---

## 14. N-Tier Architecture

N-tier architecture is a general term for applications organized into multiple deployment tiers.

In this introductory discussion, architectures with more than three tiers are considered extended N-tier designs.

Additional tiers may be introduced to separate specialized responsibilities.

Examples include:

- Web serving.
- API gateway.
- Application processing.
- Specialized services.
- Data access.
- Database management.

### Example

```mermaid
flowchart TD
    A["Client Application"]

    A <-->|"HTTPS"| B["Web or Gateway Tier"]

    B <--> C["Application Services Tier"]

    C <--> D["Specialized Data Access Service Tier"]

    D <--> E["Database Tier"]

    E --> F[("Persistent Data")]

    classDef client fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef service fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef data fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A client
    class B,C,D service
    class E,F data
```

This is one possible deployment design.

Not every N-tier application contains these exact components.

### Advantages

- Supports separation of specialized responsibilities.
- Allows independent deployment where appropriate.
- Can improve scalability for specific workloads.
- Can isolate certain operational concerns.

### Limitations

- Greater operational complexity.
- Additional network communication.
- More potential failure points.
- More difficult debugging and monitoring.
- Higher infrastructure and maintenance costs.

### Important Clarifications

- Adding a Java class does not create a new deployment tier.
- Adding a repository layer does not automatically create a new tier.
- A cache or message broker is not necessarily a new tier.
- N-tier architecture is not synonymous with microservices.
- Microservices describe a different architectural approach involving independently deployable services.

---

## 15. Software Layers vs Deployment Tiers

The terms layer and tier are related but should be distinguished.

### Software Layer

A layer is a logical division of software responsibilities.

Examples:

- Controller layer.
- Service layer.
- Repository layer.

### Deployment Tier

A tier is a deployment division involving separately deployed runtime components or infrastructure.

Examples:

- Browser or client environment.
- Application server environment.
- Database server environment.

### Example: Spring Boot

```mermaid
flowchart TD
    A["Client Tier"]

    subgraph T2["Application Tier — Spring Boot"]
        B["Controller Layer"]
        C["Service Layer"]
        D["Repository Layer"]

        B --> C
        C --> D
    end

    subgraph T3["Data Tier"]
        E["MySQL Server"]
        F[("University Database")]

        E --> F
    end

    A <--> B
    D <--> E
```

The controller, service, and repository are three software layers inside the same application tier.

They do not automatically constitute three deployment tiers.

### Comparison

| Feature | Layer | Tier |
|---|---|---|
| Meaning | Logical software division | Deployment division |
| Focus | Responsibility separation | Runtime and infrastructure separation |
| Communication | Often method calls | Often network communication |
| Example | Service layer | Application server tier |
| Independent Deployment | Not necessarily | Typically possible |
| Physical Separation | Not required | Separate deployment environments |

---

## 16. Client-Server Architecture

Client-server architecture is a computing model in which clients request services and servers provide those services.

In database systems, a client may request operations such as:

- Retrieving records.
- Inserting records.
- Updating records.
- Deleting records.
- Executing transactions.

A database server processes supported requests and returns results.

### Components

#### Client

A client is an application or process that requests a service.

Examples:

- Java application.
- Database administration tool.
- Application server.
- Command-line SQL client.

#### Server

A server is an application or process that provides a service.

A database server may manage:

- Database connections.
- Query execution.
- Transactions.
- Authorization.
- Storage operations.

#### Communication Mechanism

Clients and servers communicate using supported protocols and interfaces.

Examples:

- Database-specific network protocols.
- TCP/IP connections.
- Local inter-process communication.

JDBC provides a Java programming interface for database access.

A JDBC driver handles communication with the corresponding database system.

JDBC itself is not a database network protocol.

### Multiple Database Clients

```mermaid
flowchart TD
    A["Java Application"]
    B["Database Administration Tool"]
    C["Spring Boot Application"]
    D["SQL Command-Line Client"]

    A <--> E["Database Server"]
    B <--> E
    C <--> E
    D <--> E

    E --> F[("Database")]

    classDef client fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef server fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,B,C,D client
    class E server
    class F storage
```

### Client-Server in Three-Tier Architecture

A Spring Boot application can have two roles:

- It acts as a server when receiving HTTP requests from a browser.
- It acts as a database client when communicating with MySQL.

```mermaid
flowchart LR
    A["Browser"]

    A <-->|"HTTP"| B["Spring Boot Server"]

    B <-->|"Database Protocol"| C["MySQL Server"]

    B --- D["HTTP Server Role"]
    B --- E["Database Client Role"]
```

The client and server roles depend on the communication relationship.

### Advantages

- Centralized service management.
- Shared access to database resources.
- Supports multiple clients.
- Separates service requests from service execution.
- Supports centralized database administration.

### Limitations

- Network availability may affect communication.
- Server capacity may limit performance.
- Server failures may affect multiple clients.
- Requires secure authentication and communication.

---

## 17. Centralized Database Architecture

A centralized database architecture maintains the operational database under a central database system rather than distributing it across independently managed database sites.

Multiple applications or users may access the centralized database.

The defining characteristic is centralized database management and placement, not the physical location of every client.

### Structure

```mermaid
flowchart TD
    A["University Administration"]
    B["Faculty Application"]
    C["Student Portal"]
    D["Accounts Application"]

    A <--> E["Central Database System"]
    B <--> E
    C <--> E
    D <--> E

    E --> F[("University Database")]

    classDef client fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef central fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,B,C,D client
    class E central
    class F storage
```

### Example

A university maintains a central relational database containing:

- Student information.
- Faculty information.
- Course registrations.
- Examination records.
- Fee records.

Different departments access the database through authorized applications.

### Advantages

- Simpler centralized administration.
- Centralized integrity management.
- Easier coordination of database updates.
- Centralized security policies.
- Potentially simpler backup management.

### Limitations

- A central database may become a bottleneck.
- Central failures may affect many users.
- Remote users may experience network latency.
- Scaling may require additional infrastructure.

### Important Clarification

A centralized database system does not necessarily have only one physical storage device.

It may use redundant storage, backups, or high-availability mechanisms.

A single point of failure is a possible design limitation, not an unavoidable property of every centralized system.

---

## 18. Distributed Database Architecture

A distributed database architecture manages logically related data across multiple network-connected database sites or nodes.

A distributed database management system coordinates access to distributed information.

The goal may include:

- Scalability.
- Availability.
- Geographic distribution.
- Data locality.
- Workload distribution.

### Structure

```mermaid
flowchart TD
    A["Client Applications"]

    A <--> B["Distributed Database Access"]

    B <--> C["Database Node A"]
    B <--> D["Database Node B"]
    B <--> E["Database Node C"]

    C <--> D
    D <--> E

    C --> F[("Local Data A")]
    D --> G[("Local Data B")]
    E --> H[("Local Data C")]

    classDef client fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef coordination fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef node fill:#334155,color:#ffffff,stroke:#64748b
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A client
    class B coordination
    class C,D,E node
    class F,G,H storage
```

This is a conceptual diagram.

Actual distributed database systems may use centralized coordination, decentralized coordination, or other designs.

---

### 18.1 Data Fragmentation

Fragmentation divides database information into smaller parts that may be stored at different sites.

#### Horizontal Fragmentation

Divides a relation by rows.

Example:

| Database Site | Student Records |
|---|---|
| Site A | Student IDs 1–1000 |
| Site B | Student IDs 1001–2000 |

#### Vertical Fragmentation

Divides a relation by attributes.

Example:

| Fragment | Attributes |
|---|---|
| Fragment A | student_id, name, branch |
| Fragment B | student_id, fees, payment_status |

The identifier can be retained in both fragments to support reconstruction.

```mermaid
flowchart TD
    A["Student Relation"]

    A --> B["Horizontal Fragmentation"]
    A --> C["Vertical Fragmentation"]

    B --> D["Subset of Rows A"]
    B --> E["Subset of Rows B"]

    C --> F["Subset of Attributes A"]
    C --> G["Subset of Attributes B"]
```

Sharding commonly refers to distributing data partitions across database nodes, often using horizontal partitioning.

---

### 18.2 Data Replication

Replication maintains copies of database information at multiple locations or nodes.

```mermaid
flowchart TD
    A["Database Data"]

    A --> B[("Replica A")]
    A --> C[("Replica B")]
    A --> D[("Replica C")]
```

Replication may support:

- Availability.
- Fault tolerance.
- Read workload distribution.
- Geographic access.

Its effectiveness depends on the replication protocol, consistency guarantees, and failure-handling mechanisms.

Replication does not replace backups.

---

### 18.3 Advantages of Distributed Databases

- Supports data distribution across multiple locations.
- Can improve scalability.
- Can improve availability through appropriate replication.
- Can support geographically distributed applications.
- May improve access latency through data locality.

### 18.4 Limitations of Distributed Databases

- Increased coordination complexity.
- Network communication overhead.
- Distributed transaction challenges.
- Replication and consistency challenges.
- More complex failure recovery.
- Increased monitoring and operational requirements.

### Real-World Database Examples

- Google Cloud Spanner.
- Apache Cassandra.
- CockroachDB.

These systems use different data models, transaction mechanisms, and distributed architectures.

---

### 18.5 Centralized vs Distributed Database

| Feature | Centralized | Distributed |
|---|---|---|
| Data Placement | Central database system | Multiple network-connected nodes |
| Administration | Generally simpler | Generally more complex |
| Coordination | Primarily centralized | May require distributed coordination |
| Scalability | Depends on central infrastructure | May support horizontal scaling |
| Availability | Depends on redundancy and recovery | May benefit from replication |
| Network Dependency | Clients may require network access | Nodes also depend on network communication |
| Consistency Management | Often simpler | May require distributed protocols |
| Example | Central university database | Multi-region distributed database |

### Important Distinction

Database distribution and application tier organization are independent design dimensions.

A three-tier application can communicate with either a centralized database or a distributed database.

---

## 19. Comparison of One-Tier, Two-Tier and Three-Tier Architectures

| Feature | One-Tier | Two-Tier | Three-Tier |
|---|---|---|---|
| Deployment Structure | Local application and data | Client and database server | Client, application server, database server |
| Database Access | Local or embedded | Direct client access | Through application tier |
| Business Logic | Local application | Client, database, or both | Primarily application tier |
| Deployment Complexity | Low | Moderate | Higher |
| Independent Scaling | Limited | Partial | Greater flexibility |
| Network Requirement | Not necessarily required | Often required | Typically required |
| Client Database Credentials | May not require server credentials | Commonly required | Usually not exposed to presentation clients |
| Maintenance | Suitable for local systems | May require client updates | Business logic can be updated centrally |
| Example | Python with SQLite | Java JDBC with MySQL | Browser with Spring Boot and MySQL |

### Architecture Comparison Diagram

```mermaid
flowchart TD
    subgraph A["One-Tier"]
        A1["Local Application"]
        A2[("Embedded Database")]

        A1 <--> A2
    end

    subgraph B["Two-Tier"]
        B1["Client Application"]
        B2[("Database Server")]

        B1 <--> B2
    end

    subgraph C["Three-Tier"]
        C1["Presentation Client"]
        C2["Application Server"]
        C3[("Database Server")]

        C1 <--> C2
        C2 <--> C3
    end
```

### Which Architecture Should Be Used?

The appropriate architecture depends on:

- Number of users.
- Application complexity.
- Security requirements.
- Deployment requirements.
- Scalability requirements.
- Available infrastructure.
- Maintenance costs.
- Network availability.

Three-tier architecture is not automatically the best choice for every application.

A local offline application may be better served by an embedded database.

---

## 20. Three-Schema Architecture vs Three-Tier Architecture

Three-schema architecture and three-tier architecture are different concepts.

Three-schema architecture describes database abstraction and schema separation.

Three-tier architecture describes application deployment and responsibility separation.

### Three-Schema Architecture

```mermaid
flowchart TD
    A["External Schemas"]

    A <-->|"External-Conceptual Mapping"| B["Conceptual Schema"]

    B <-->|"Conceptual-Internal Mapping"| C["Internal Schema"]

    C --> D[("Stored Database")]
```

### Three-Tier Architecture

```mermaid
flowchart TD
    A["Presentation Tier"]

    A <-->|"Application Requests"| B["Application Tier"]

    B <-->|"Database Requests"| C["Data Tier"]
```

### Comparison

| Feature | Three-Schema Architecture | Three-Tier Architecture |
|---|---|---|
| Main Focus | Database abstraction | Application deployment |
| Levels or Tiers | External, conceptual, internal | Presentation, application, data |
| Purpose | Data independence and abstraction | Responsibility and deployment separation |
| Concern | Database representations | Application communication |
| Mappings | Schema mappings | Application and database interfaces |
| Physical Deployment | Not specified by the model | Describes deployment separation |
| Example | User view, logical schema, storage schema | Browser, Spring Boot, MySQL |

### Can Both Architectures Exist Together?

Yes.

A three-tier web application can use a DBMS that provides abstractions corresponding to the three-schema architecture.

```mermaid
flowchart TD
    subgraph T1["Presentation Tier"]
        A["Web Browser"]
    end

    subgraph T2["Application Tier"]
        B["Spring Boot Application"]
    end

    subgraph T3["Data Tier"]
        C["External Representations"]
        D["Conceptual Schema"]
        E["Internal Schema"]
        F[("Stored Database")]

        C <--> D
        D <--> E
        E --> F
    end

    A <-->|"HTTPS"| B

    B <-->|"Database Access"| C
```

The data tier can itself provide multiple levels of database abstraction.

The presentation tier is not the same as the external schema.

The application tier is not the same as the conceptual schema.

The data tier is not the same as the internal schema.

---

## 21. Real-World Architecture Examples

The following are illustrative application designs rather than claims about the exact internal architecture of specific companies.

| Application | Possible Architecture |
|---|---|
| Local notes application | One-tier with SQLite |
| Offline desktop inventory tool | One-tier |
| Java desktop application using MySQL | Two-tier |
| Database administration client | Two-tier |
| University web portal | Three-tier |
| E-commerce web application | Three-tier or N-tier |
| Large enterprise application | N-tier |
| Multi-region application | Distributed database with suitable application tiers |

### Example 1: University Management System

```mermaid
flowchart TD
    A["Student Portal"]
    B["Faculty Portal"]
    C["Administrator Portal"]

    A <--> D["University Application Server"]
    B <--> D
    C <--> D

    D --> E["Authentication"]
    D --> F["Academic Management"]
    D --> G["Fee Management"]

    E <--> H["Database Server"]
    F <--> H
    G <--> H

    H --> I[("University Database")]
```

The application server manages requests and business rules.

The database server manages persistent information.

### Example 2: E-Commerce Application

```mermaid
flowchart TD
    A["Customer Web Application"]

    A <--> B["Backend Application"]

    B --> C["Product Management"]
    B --> D["Order Management"]
    B --> E["User Management"]

    C <--> F["Database Server"]
    D <--> F
    E <--> F

    F --> G[("Application Database")]
```

The product, order, and user components may exist as modules within one application.

They are not necessarily separate microservices or deployment tiers.

---

## 22. Practical — Spring Boot Database Architecture

### Objective

Design and understand the architecture of a Spring Boot application communicating with a relational database.

The practical demonstrates:

- Three-tier application architecture.
- Controller, service, and repository layers.
- Client-server communication.
- Database connectivity.
- Logical database schemas.
- Request and response flow.

### Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Java |
| Backend Framework | Spring Boot |
| API Interface | Spring Web |
| Persistence Framework | Spring Data JPA |
| JPA Provider | Hibernate |
| Database Access | JDBC |
| Database Driver | MySQL Connector/J |
| Relational Database | MySQL |
| Build Tool | Maven |
| API Testing | Postman or curl |

---

### 22.1 Complete Architecture Diagram

```mermaid
flowchart TD
    subgraph T1["Tier 1 — Presentation"]
        A["Browser or API Client"]
    end

    subgraph T2["Tier 2 — Spring Boot Application"]
        B["REST Controller"]
        C["Service Layer"]
        D["Spring Data JPA Repository"]
        E["JPA Provider — Hibernate"]
        F["JDBC and DataSource"]
        G["MySQL JDBC Driver"]

        B --> C
        C --> D
        D --> E
        E --> F
        F --> G
    end

    subgraph T3["Tier 3 — Database"]
        H["MySQL Database Server"]
        I["Query Processing and Storage Engine"]
        J[("University Database")]

        H --> I
        I --> J
    end

    A <-->|"HTTP or HTTPS / JSON"| B

    G <-->|"MySQL Protocol"| H

    classDef presentation fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef application fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef persistence fill:#334155,color:#ffffff,stroke:#64748b
    classDef database fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A presentation
    class B,C,D application
    class E,F,G persistence
    class H,I,J database
```

The diagram is a simplified representation of the common Spring Data JPA and Hibernate access path.

Actual internal interactions depend on framework configuration.

---

### 22.2 Component Responsibilities

| Component | Responsibility |
|---|---|
| Browser or API Client | Sends HTTP requests and receives responses |
| REST Controller | Handles HTTP endpoints |
| Service | Implements application business logic |
| Repository | Provides data access operations |
| JPA | Defines standard Java persistence interfaces |
| Hibernate | Implements JPA and manages object-relational persistence |
| JDBC | Provides Java database access interfaces |
| DataSource | Provides database connections |
| MySQL Driver | Communicates with MySQL |
| MySQL Server | Processes database operations |
| Database | Contains persistent application information |

### Important Clarifications

- Spring Boot simplifies application configuration and execution.
- Spring Data JPA provides repository abstractions.
- JPA is a specification, not a database.
- Hibernate is a JPA implementation.
- JDBC provides database access interfaces.
- MySQL Connector/J is a JDBC driver.
- MySQL is a relational database management system.
- Controller, service, and repository are software layers.
- The service layer is a design choice, not a mandatory Spring Boot requirement.

---

### 22.3 Suggested Project Structure

```text
student-management/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/studentmanagement/
│   │   │       ├── StudentManagementApplication.java
│   │   │       ├── controller/
│   │   │       │   └── StudentController.java
│   │   │       ├── service/
│   │   │       │   └── StudentService.java
│   │   │       ├── repository/
│   │   │       │   └── StudentRepository.java
│   │   │       └── entity/
│   │   │           └── Student.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
└── README.md
```

---

### 22.4 Database Setup

Execute the following SQL in MySQL Workbench.

```sql
CREATE DATABASE IF NOT EXISTS university;

USE university;

CREATE TABLE students (
    student_id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    branch VARCHAR(50) NOT NULL
);

INSERT INTO students
(student_id, name, branch)
VALUES
    (101, 'Meenakshi', 'AIML'),
    (102, 'Asha', 'CSE'),
    (103, 'Riya', 'AIML');

SELECT *
FROM students
ORDER BY student_id;
```

The CREATE TABLE statement defines the logical schema.

The INSERT statements create a database state containing three records.

---

### 22.5 Spring Boot Dependencies

Create a project using Spring Initializr.

Website:

https://start.spring.io/

Select the following dependencies:

- Spring Web.
- Spring Data JPA.
- MySQL Driver.

Choose a supported Spring Boot and Java version combination.

The following example assumes a modern Spring Boot version using Jakarta Persistence.

---

### 22.6 Entity Layer

File: `Student.java`

```java
package com.example.studentmanagement.entity;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @Column(name = "student_id")
    private Long studentId;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(nullable = false, length = 50)
    private String branch;

    protected Student() {
    }

    public Long getStudentId() {
        return studentId;
    }

    public String getName() {
        return name;
    }

    public String getBranch() {
        return branch;
    }
}
```

### Explanation

- `@Entity` identifies a persistent entity class.
- `@Table` specifies the associated database table.
- `@Id` identifies the entity's primary key.
- `@Column` describes column mapping information.
- The no-argument constructor supports JPA entity construction.
- Getters provide access to entity attributes.

The Java entity represents application-side persistent data.

It is not the physical database schema.

---

### 22.7 Repository Layer

File: `StudentRepository.java`

```java
package com.example.studentmanagement.repository;

import com.example.studentmanagement.entity.Student;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository
        extends JpaRepository<Student, Long> {
}
```

### Explanation

Spring Data JPA provides implementations for common repository operations.

Examples include:

- `findAll()`
- `findById()`
- `save()`
- `deleteById()`

The repository hides much of the repetitive database access implementation.

---

### 22.8 Service Layer

File: `StudentService.java`

```java
package com.example.studentmanagement.service;

import com.example.studentmanagement.entity.Student;
import com.example.studentmanagement.repository.StudentRepository;

import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public class StudentService {

    private final StudentRepository repository;

    public StudentService(
            StudentRepository repository
    ) {
        this.repository = repository;
    }

    public List<Student> getAllStudents() {

        return repository.findAll(
            Sort.by("studentId")
        );
    }

    public Optional<Student> getStudentById(
            Long studentId
    ) {

        return repository.findById(studentId);
    }
}
```

### Explanation

The service coordinates application operations.

In this simple read-only example, it delegates database access to the repository.

In larger applications, the service may contain business rules, validation, and transaction boundaries.

Sorting is specified explicitly because database results do not inherently have a guaranteed row order.

---

### 22.9 Controller Layer

File: `StudentController.java`

```java
package com.example.studentmanagement.controller;

import com.example.studentmanagement.entity.Student;
import com.example.studentmanagement.service.StudentService;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/students")
public class StudentController {

    private final StudentService service;

    public StudentController(
            StudentService service
    ) {
        this.service = service;
    }

    @GetMapping
    public List<Student> getAllStudents() {

        return service.getAllStudents();
    }

    @GetMapping("/{id}")
    public ResponseEntity<Student> getStudent(
            @PathVariable("id") Long id
    ) {

        return service.getStudentById(id)
                .map(ResponseEntity::ok)
                .orElseGet(
                    () -> ResponseEntity
                        .notFound()
                        .build()
                );
    }
}
```

### Explanation

- `@RestController` identifies a REST controller.
- `@RequestMapping` defines the base request path.
- `@GetMapping` maps HTTP GET requests.
- `@PathVariable` obtains the student ID from the request path.
- `ResponseEntity` represents an HTTP response.

If a student exists, the endpoint returns HTTP 200.

If the student does not exist, the endpoint returns HTTP 404.

This educational example returns entities directly. Larger applications commonly use DTOs to control API response representations.

---

### 22.10 Application Configuration

File: `application.properties`

```properties
spring.application.name=student-management

spring.datasource.url=jdbc:mysql://localhost:3306/university

spring.datasource.username=${DB_USERNAME}

spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=validate

spring.jpa.show-sql=true
```

### Explanation

| Property | Purpose |
|---|---|
| spring.datasource.url | Database connection URL |
| spring.datasource.username | Database account name |
| spring.datasource.password | Database account password |
| spring.jpa.hibernate.ddl-auto | Hibernate schema management behavior |
| spring.jpa.show-sql | Displays generated SQL for development |

The validate option checks the existing database schema against entity mappings.

It does not create the students table automatically.

The table must already exist.

Database credentials are supplied through environment variables rather than committed to GitHub.

SQL logging should be reviewed before enabling it in production.

---

### 22.11 Main Application Class

File: `StudentManagementApplication.java`

```java
package com.example.studentmanagement;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class StudentManagementApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            StudentManagementApplication.class,
            args
        );
    }
}
```

---

### 22.12 Request and Response Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant CT as Controller
    participant S as Service
    participant R as Repository
    participant H as Hibernate
    participant D as MySQL

    C->>CT: GET /api/students/101

    CT->>S: getStudentById(101)

    S->>R: findById(101)

    R->>H: Retrieve persistent entity

    H->>D: Execute SQL through JDBC

    D-->>H: Return matching row

    H-->>R: Return Student entity

    R-->>S: Return Optional of Student

    S-->>CT: Return result

    CT-->>C: HTTP 200 with JSON
```

---

### 22.13 Expected API Response

Request:

```http
GET /api/students/101
```

Expected response for the sample data:

```json
{
    "studentId": 101,
    "name": "Meenakshi",
    "branch": "AIML"
}
```

Request:

```http
GET /api/students
```

Expected response:

```json
[
    {
        "studentId": 101,
        "name": "Meenakshi",
        "branch": "AIML"
    },
    {
        "studentId": 102,
        "name": "Asha",
        "branch": "CSE"
    },
    {
        "studentId": 103,
        "name": "Riya",
        "branch": "AIML"
    }
]
```

The student list is explicitly sorted by student ID.

JSON object property order should not be treated as semantically significant.

---

### 22.14 Mapping Practical Concepts to DBMS Theory

| Practical Component | Related DBMS Concept |
|---|---|
| CREATE TABLE students | Logical schema definition |
| Current student records | Database instance or state |
| SQL view | Possible external representation |
| MySQL storage structures | Physical or internal representation |
| Browser | Presentation tier |
| Spring Boot | Application tier |
| MySQL Server | Data tier |
| Controller, Service, Repository | Software layers |
| JDBC connection | Database client-server communication |

### Practical Observations

- The client does not directly communicate with MySQL.
- Spring Boot acts as an HTTP server and database client.
- The repository provides database access abstractions.
- Hibernate manages object-relational persistence.
- The database schema defines stored information.
- MySQL manages database operations and physical storage.
- Application deployment and database abstraction are separate concepts.

### Practical Scope

The primary Day 04 outcome is to draw and explain this architecture.

The code is an optional implementation exercise.

This example is not a production-ready application. It does not include authentication, authorization, DTO validation, or comprehensive error handling.

---

## 23. Applications of Database Architecture in AI/ML

AI/ML applications also require database architecture and application deployment design.

A machine learning application may include:

- User interface.
- Backend API.
- Model inference component.
- Metadata database.
- File or object storage.
- Monitoring and logging components.

### Example: AI-Based Disease Classification Application

```mermaid
flowchart TD
    A["User Interface"]

    A <-->|"Image and Prediction Response"| B["Backend API"]

    B --> C["Image Preprocessing"]

    C --> D["Model Inference"]

    D --> E["Prediction Result"]

    E --> B

    B <--> F[("Relational Database")]

    B <--> G[("Image or Object Storage")]

    B --> H["Monitoring and Logging"]

    classDef client fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef application fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef ml fill:#334155,color:#ffffff,stroke:#64748b
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A client
    class B application
    class C,D,E,H ml
    class F,G storage
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| User Interface | Accepts input and displays predictions |
| Backend API | Coordinates application requests |
| Preprocessing | Transforms input into model-compatible data |
| Model Inference | Generates predictions |
| Relational Database | Stores structured metadata |
| Object Storage | Stores images and model artifacts |
| Monitoring System | Collects operational metrics and logs |

The model inference component may run inside the backend application or as a separately deployed service.

The number of deployment tiers depends on the actual deployment design.

---

## 24. Quick Revision Notes

| Term | Meaning |
|---|---|
| Database Architecture | Organization and interaction of database system components |
| Data Abstraction | Hiding unnecessary implementation details |
| Physical Level | Storage and access representation |
| Logical Level | Overall logical database structure |
| View Level | User-specific representation |
| Schema | Database description |
| Instance | Database state at a particular moment |
| ANSI/SPARC | Three-schema database reference architecture |
| External Schema | User-specific database description |
| Conceptual Schema | Overall logical database description |
| Internal Schema | Physical database representation |
| Schema Mapping | Correspondence between schema levels |
| Physical Data Independence | Internal changes without conceptual schema changes |
| Logical Data Independence | Conceptual changes without required external changes |
| One-Tier | Local application and data deployment |
| Two-Tier | Direct client and database server communication |
| Three-Tier | Presentation, application, and data tiers |
| N-Tier | Multiple deployment tiers |
| Layer | Logical software responsibility division |
| Tier | Deployment division |
| Client | Service-requesting component |
| Server | Service-providing component |
| Centralized Database | Database managed under a central system |
| Distributed Database | Logically related data distributed across nodes |
| Fragmentation | Division of database information into parts |
| Replication | Maintenance of multiple data copies |
| JDBC | Java database access API |
| JPA | Java persistence specification |
| Hibernate | Object-relational persistence framework and JPA provider |

### Key Takeaways

- Data abstraction hides unnecessary database details.
- Physical, logical, and view levels describe abstraction.
- A schema describes database structure.
- An instance represents the current database state.
- ANSI/SPARC separates external, conceptual, and internal schemas.
- Schema mappings connect different database representations.
- Three-schema architecture supports data independence.
- Three-tier architecture describes application deployment.
- Layers and tiers are not identical.
- JDBC applications may communicate directly with database servers.
- Spring Boot applications can act as database clients.
- Centralized and distributed databases describe data placement and management.
- A three-tier application can use either centralized or distributed databases.

---

## 25. Interview Questions and Answers

### Q1. What is database architecture?

Database architecture describes how database components, representations, and access mechanisms are organized and interact.

### Q2. What is data abstraction?

Data abstraction hides unnecessary implementation details and provides information at an appropriate level.

### Q3. What are the three levels of data abstraction?

Physical level, logical level, and view level.

### Q4. What is the physical level?

The physical level describes how data is represented and accessed in storage.

### Q5. What is the logical level?

The logical level describes the overall database structure, relationships, and constraints.

### Q6. What is the view level?

The view level describes information as required by particular users or applications.

### Q7. Why is data abstraction important?

It reduces complexity, supports data independence, and provides suitable user-facing representations.

### Q8. What is a database schema?

A database schema describes the structure and applicable rules of a database.

### Q9. What is a database instance?

In database theory, an instance is the actual database state at a particular moment.

### Q10. What is the difference between schema and instance?

A schema describes database structure, while an instance represents actual stored information.

### Q11. Does inserting a record change the schema?

Normally, no. It changes the database state without changing the table definition.

### Q12. Does ALTER TABLE change the schema?

Yes. ALTER TABLE modifies the definition of an existing table.

### Q13. What is ANSI/SPARC architecture?

It is a reference architecture that separates database descriptions into external, conceptual, and internal schemas.

### Q14. What is the purpose of three-schema architecture?

Its major purpose is to support abstraction and data independence by separating database descriptions.

### Q15. Can a database have multiple external schemas?

Yes. Different users and applications may require different external representations.

### Q16. What is a conceptual schema?

It is the overall logical description of the database.

### Q17. What is an internal schema?

It describes the physical database representation and access structures.

### Q18. What is external-conceptual mapping?

It describes how external representations correspond to the conceptual schema.

### Q19. What is conceptual-internal mapping?

It describes how the conceptual schema corresponds to the internal representation.

### Q20. What is data independence?

It is the ability to modify a schema at one level without requiring changes to the schema at the next higher level.

### Q21. What is physical data independence?

It is the ability to modify internal storage representation without changing the conceptual schema.

### Q22. What is logical data independence?

It is the ability to modify the conceptual schema without requiring changes to existing external schemas or dependent applications.

### Q23. What is one-tier architecture?

An architecture in which application functionality and database access are deployed together in a local environment.

### Q24. What is two-tier architecture?

An architecture in which a client application communicates directly with a database server.

### Q25. What is three-tier architecture?

An architecture that separates presentation, application processing, and data management into three deployment tiers.

### Q26. What is the difference between two-tier and three-tier architecture?

In two-tier architecture, the client accesses the database directly.

In three-tier architecture, the client accesses database-backed services through an intermediate application tier.

### Q27. What is N-tier architecture?

It is an application architecture organized into multiple deployment tiers.

### Q28. Are layers and tiers the same?

No. Layers describe logical software responsibilities, while tiers describe deployment divisions.

### Q29. Are controller, service, and repository three deployment tiers?

Not necessarily. They are commonly three software layers within the same application tier.

### Q30. What is client-server architecture?

It is a computing model in which clients request services and servers provide them.

### Q31. Can Spring Boot be both a client and a server?

Yes. It can act as an HTTP server for incoming requests and as a database client when accessing a DBMS.

### Q32. What is a centralized database?

A database managed under a central database system.

### Q33. What is a distributed database?

A database whose logically related information is distributed across multiple network-connected sites or nodes.

### Q34. What is data fragmentation?

It is the division of database information into smaller parts that may be stored separately.

### Q35. What is data replication?

It is the maintenance of multiple copies of database information.

### Q36. Are replication and backup identical?

No. Replication maintains additional data copies for operational purposes, while backups support recovery from data loss and other failures.

### Q37. Is three-schema architecture the same as three-tier architecture?

No.

Three-schema architecture describes database abstraction.

Three-tier architecture describes application deployment.

### Q38. Can a three-tier application use a distributed database?

Yes. Database distribution and application tier organization are independent design decisions.

### Q39. What is the role of JDBC?

JDBC provides Java interfaces for accessing databases through appropriate drivers.

### Q40. What is the difference between JPA and Hibernate?

JPA is a persistence specification. Hibernate is a framework that implements JPA and provides additional persistence capabilities.

### Q41. Does creating an SQL view automatically secure the underlying table?

No. Appropriate privileges and authorization must also be configured.

### Q42. Does creating an index necessarily change the logical table schema?

No. An ordinary index can change available access structures without changing the table's logical attributes.

---

## 26. Learning Outcomes

After completing this chapter, I should be able to:

### Database Fundamentals

- [ ] Explain database architecture.
- [ ] Explain the need for data abstraction.
- [ ] Understand the physical level.
- [ ] Understand the logical level.
- [ ] Understand the view level.
- [ ] Compare all three abstraction levels.
- [ ] Define database schema.
- [ ] Define database instance.
- [ ] Differentiate schema and instance.

### Three-Schema Architecture

- [ ] Explain ANSI/SPARC architecture.
- [ ] Draw the three-schema architecture.
- [ ] Explain external schemas.
- [ ] Explain the conceptual schema.
- [ ] Explain the internal schema.
- [ ] Understand external-conceptual mapping.
- [ ] Understand conceptual-internal mapping.
- [ ] Understand basic data independence.

### Application Architecture

- [ ] Explain one-tier architecture.
- [ ] Explain two-tier architecture.
- [ ] Explain three-tier architecture.
- [ ] Understand N-tier architecture.
- [ ] Compare deployment architectures.
- [ ] Differentiate software layers and deployment tiers.
- [ ] Differentiate three-schema and three-tier architecture.

### Database Deployment

- [ ] Explain client-server architecture.
- [ ] Understand centralized databases.
- [ ] Understand distributed databases.
- [ ] Understand fragmentation.
- [ ] Understand replication.

### Practical Understanding

- [ ] Draw Spring Boot database architecture.
- [ ] Identify presentation, application, and data tiers.
- [ ] Explain controller, service, and repository layers.
- [ ] Understand JDBC communication.
- [ ] Understand the role of JPA and Hibernate.
- [ ] Explain API request and response flow.
- [ ] Optionally implement a read-only Spring Boot API.

### Interview Preparation

- [ ] Explain schema vs instance.
- [ ] Explain all levels of abstraction.
- [ ] Draw ANSI/SPARC architecture without notes.
- [ ] Compare two-tier and three-tier architectures.
- [ ] Explain the difference between layers and tiers.
- [ ] Explain three-schema vs three-tier architecture.
- [ ] Answer the important interview questions.

---

## 27. References

### Primary Textbooks

#### Database System Concepts — Seventh Edition

Authors:

- Abraham Silberschatz
- Henry F. Korth
- S. Sudarshan

Recommended chapters:

- Chapter 1 — Introduction.
- Chapter 9 — Application Development.
- Chapter 20 — Database System Architectures.
- Chapter 23 — Distributed Transaction Processing.

Resources:

- [Official Book Website](https://www.db-book.com/)
- [Official Seventh Edition Chapter Slides](https://codex.cs.yale.edu/avi/db-book/slides-dir/index.html)

#### Fundamentals of Database Systems — Seventh Edition

Authors:

- Ramez Elmasri
- Shamkant B. Navathe

Recommended reading:

- Chapter 2 — Database System Concepts and Architecture.
- Data models, schemas, and instances.
- Three-schema architecture and data independence.
- Centralized and client-server architectures.

---

### PostgreSQL Official Documentation

- [Architectural Fundamentals](https://www.postgresql.org/docs/current/tutorial-arch.html)
- [Database Schemas](https://www.postgresql.org/docs/current/ddl-schemas.html)
- [SQL Views](https://www.postgresql.org/docs/current/tutorial-views.html)
- [CREATE VIEW](https://www.postgresql.org/docs/current/sql-createview.html)
- [Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [Database Privileges](https://www.postgresql.org/docs/current/ddl-priv.html)

---

### Application Deployment Architecture

- [IBM — Three-Tier Architecture](https://www.ibm.com/think/topics/three-tier-architecture)
- [IBM — Distributed Systems](https://www.ibm.com/think/topics/distributed-systems)
- [Oracle — JDBC Architecture](https://docs.oracle.com/javase/tutorial/jdbc/overview/architecture.html)

---

### Java and JDBC

- [Oracle Java JDBC Tutorial](https://docs.oracle.com/javase/tutorial/jdbc/)
- [JDBC API — java.sql](https://docs.oracle.com/en/java/javase/25/docs/api/java.sql/java/sql/package-summary.html)
- [MySQL Connector/J Documentation](https://dev.mysql.com/doc/connector-j/en/)

---

### Spring Boot and Persistence

- [Spring Initializr](https://start.spring.io/)
- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/reference/)
- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)
- [Spring Guide — Accessing Data with MySQL](https://spring.io/guides/gs/accessing-data-mysql)
- [Spring Guide — Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa)
- [Spring Guide — Building a RESTful Web Service](https://spring.io/guides/gs/rest-service)
- [Hibernate ORM Documentation](https://hibernate.org/orm/documentation/)
- [Jakarta Persistence](https://jakarta.ee/specifications/persistence/)

---

### SQLite

- [SQLite — Serverless Architecture](https://www.sqlite.org/serverless.html)
- [Appropriate Uses for SQLite](https://www.sqlite.org/whentouse.html)
- [Python sqlite3 Documentation](https://docs.python.org/3/library/sqlite3.html)

---

### Distributed Databases

- [Google Cloud Spanner Documentation](https://cloud.google.com/spanner/docs)
- [Apache Cassandra Documentation](https://cassandra.apache.org/doc/stable/)
- [CockroachDB Documentation](https://www.cockroachlabs.com/docs/)

---

### Mermaid Documentation

- [Flowchart Syntax](https://mermaid.js.org/syntax/flowchart.html)
- [Sequence Diagram Syntax](https://mermaid.js.org/syntax/sequenceDiagram.html)
- [Entity Relationship Diagram Syntax](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)

### Content Attribution

The theoretical explanations follow standard database architecture concepts described in Database System Concepts and Fundamentals of Database Systems.

Database and application examples are informed by the official documentation of the corresponding technologies.

The explanations, student management examples, comparison tables, practical exercises, interview questions, and Mermaid diagrams are original educational illustrations.

**Previous Chapter:** [03 — Data Models](./03-Data-Models.md)

**Next Chapter:** [05 — Data Independence](./05-Data-Independence.md)