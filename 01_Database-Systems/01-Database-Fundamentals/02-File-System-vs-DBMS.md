# 02 — File System vs DBMS

## Table of Contents

- Introduction to Traditional File Processing Systems
- Working of File-Based Systems
- Characteristics of File Processing Systems
- Limitations of Traditional File Processing Systems
- How DBMS Solves File Processing Problems
- Advantages of DBMS
- Disadvantages of DBMS
- File System vs DBMS
- When to Use Direct File Storage
- When to Use a DBMS
- Case Study: Student Management System
- Practical Implementation
- Applications in AI/ML
- Quick Revision Notes
- Interview Questions
- Learning Outcomes
- References

---

## 1. Introduction to Traditional File Processing Systems

Before database management systems became widely used, applications commonly stored and managed data directly in files.

A **traditional file processing system** is an approach to data management in which application programs directly create, read, update, and maintain data files without relying on a general-purpose Database Management System (DBMS).

Each application is responsible for managing its data, understanding the file structure, and implementing the required processing logic.

### Common File Formats

| File Format | Extension | Common Use |
|---|---|---|
| Text File | .txt | Plain text and simple records |
| CSV | .csv | Tabular data |
| JSON | .json | Structured and semi-structured records |
| XML | .xml | Hierarchical data representation |
| Binary File | .dat, .bin | Application-specific binary data |
| Spreadsheet | .xlsx | Tabular records and calculations |

### File System vs File Processing System

A file system and a file processing system are related but different concepts.

| Feature | File System | File Processing System |
|---|---|---|
| Definition | Operating system mechanism for organizing and managing files | Application-level approach to managing data directly in files |
| Responsibility | Manages files, directories, and storage | Manages application records |
| Operations | File creation, reading, writing, and deletion | Record searching, insertion, modification, and deletion |
| Examples | NTFS, FAT32, ext4 | Student management using CSV files |
| Level | Operating system level | Application level |

**Important:** A DBMS can also use operating system files to store its data. The difference is that a DBMS provides an additional layer for managing data, queries, constraints, and transactions.

For example, SQLite can store a relational database in a single disk file.

---

## 2. Working of File-Based Systems

In a traditional file processing system, application programs directly interact with their respective data files.

Consider a university where different departments maintain separate records.

```text
University/
├── Admission/
│   └── students.csv
├── Examination/
│   └── marks.csv
├── Accounts/
│   └── fees.csv
└── Library/
    └── library.csv
```

Each department has its own application and data files.

### Architecture of a Traditional File Processing System

```mermaid
flowchart TD
    A["University"]

    A --> B["Admission Department"]
    A --> C["Examination Department"]
    A --> D["Accounts Department"]
    A --> E["Library Department"]

    B --> F["Admission Application"]
    C --> G["Examination Application"]
    D --> H["Accounts Application"]
    E --> I["Library Application"]

    F <-->|"Read and Write"| J[("students.csv")]
    G <-->|"Read and Write"| K[("marks.csv")]
    H <-->|"Read and Write"| L[("fees.csv")]
    I <-->|"Read and Write"| M[("library.csv")]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef department fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef application fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef storage fill:#334155,color:#ffffff,stroke:#64748b

    class A main
    class B,C,D,E department
    class F,G,H,I application
    class J,K,L,M storage
```

### Working Process

1. The user sends a request to an application.
2. The application identifies the required data file.
3. The application opens and reads the file.
4. The application parses the stored records.
5. The application performs the required operation.
6. Modified records are written back when necessary.
7. The application returns the result to the user.

```mermaid
flowchart TD
    A["User Request"]
    B["Application Program"]
    C["Open Data File"]
    D["Read and Parse Records"]
    E["Perform Required Operation"]
    F{"Data Modified?"}
    G["Write Changes"]
    H["Return Result"]

    A --> B --> C --> D --> E --> F
    F -->|"Yes"| G --> H
    F -->|"No"| H

    classDef process fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef decision fill:#b45309,color:#ffffff,stroke:#d97706
    classDef result fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,B,C,D,E,G process
    class F decision
    class H result
```

### Example

Consider a file named `students.csv`.

```csv
student_id,name,branch,marks
101,Meenakshi,AIML,92
102,Asha,CSE,85
103,Riya,IT,78
104,Priya,AIML,88
```

If a user wants to retrieve all AIML students, the application must read the file, interpret the records, and apply the required filtering condition.

A plain CSV file does not provide a built-in query engine.

---

## 3. Characteristics of File Processing Systems

### 3.1 Direct File Access

Application programs directly interact with files using file-handling operations provided by the operating system or programming language.

### 3.2 Application-Specific Design

Files are often designed according to the requirements of a particular application.

For example, an examination application may maintain marks in a different format from an admission application.

### 3.3 Program-Data Dependence

Application programs depend on the structure and representation of stored records.

Changes in file structure may require changes in application code.

### 3.4 Separate Data Storage

Different applications or departments may maintain independent files containing related information.

### 3.5 Application-Managed Validation

The application is responsible for checking whether the data satisfies required rules.

For example, a student ID must be unique and marks must be between 0 and 100.

### 3.6 Limited Built-In Querying

Plain files do not provide general-purpose query processing capabilities.

Searching, filtering, sorting, and combining records require application logic or external tools.

### 3.7 Application-Managed Concurrency

Simultaneous access and modification require coordination through mechanisms such as file locking or custom synchronization.

### 3.8 File-Level Security

Security commonly depends on operating system permissions and application-level access controls.

### 3.9 Simple Deployment

Basic file-based applications may operate without installing or configuring database software.

### 3.10 Application-Managed Backup and Recovery

Backup and recovery require external tools, operating system facilities, or custom application logic.

### Summary of Characteristics

| Characteristic | Description |
|---|---|
| Data Access | Direct access through application programs |
| Data Organization | Application-defined file formats |
| Data Validation | Implemented by application code |
| Data Sharing | Requires coordination between applications |
| Query Processing | Custom logic or external tools |
| Concurrency | File locks or custom synchronization |
| Security | File permissions and application controls |
| Data Dependence | Often dependent on file structure |
| Backup and Recovery | External or application-managed mechanisms |

**Note:** These characteristics describe a basic traditional file processing approach. Advanced file-based applications can implement additional capabilities, but doing so requires appropriate engineering effort.

---

## 4. Limitations of Traditional File Processing Systems

Traditional file processing applications may face several difficulties when managing large amounts of related data or supporting multiple users.

The major limitations are:

1. Data redundancy
2. Data inconsistency
3. Data isolation
4. Difficulty in accessing data
5. Integrity problems
6. Atomicity problems
7. Concurrent access anomalies
8. Security problems
9. Program-data dependence
10. Backup and recovery difficulties

```mermaid
flowchart TD
    A["Limitations of Traditional File Processing"]

    A --> B["Data Organization"]
    A --> C["Data Access"]
    A --> D["Reliability"]
    A --> E["Management"]

    B --> B1["Data Redundancy"]
    B --> B2["Data Inconsistency"]
    B --> B3["Data Isolation"]

    C --> C1["Difficulty in Accessing Data"]
    C --> C2["Program-Data Dependence"]

    D --> D1["Integrity Problems"]
    D --> D2["Atomicity Problems"]
    D --> D3["Concurrent Access Anomalies"]

    E --> E1["Security Problems"]
    E --> E2["Backup and Recovery Difficulties"]

    classDef main fill:#991b1b,color:#ffffff,stroke:#dc2626
    classDef category fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef issue fill:#334155,color:#ffffff,stroke:#64748b

    class A main
    class B,C,D,E category
    class B1,B2,B3,C1,C2,D1,D2,D3,E1,E2 issue
```

---

### 4.1 Data Redundancy

Data redundancy refers to the duplication of the same information across multiple records or storage locations.

In traditional file processing systems, different applications may independently store the same information.

#### Example

Consider a university where the admission, library, and accounts departments maintain separate student records.

**Admission Records**

| Student ID | Name | Branch |
|---|---|---|
| 101 | Meenakshi | AIML |

**Library Records**

| Student ID | Name | Branch | Books Issued |
|---|---|---|---|
| 101 | Meenakshi | AIML | 3 |

**Accounts Records**

| Student ID | Name | Branch | Fees Paid |
|---|---|---|---|
| 101 | Meenakshi | AIML | 50000 |

The student's name and branch are repeated across three different files.

```mermaid
flowchart TD
    A["Student Information"]

    A --> B[("Admission File")]
    A --> C[("Library File")]
    A --> D[("Accounts File")]

    B --> E["Repeated Name and Branch"]
    C --> E
    D --> E

    E --> F["Data Redundancy"]

    classDef main fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef storage fill:#334155,color:#ffffff,stroke:#64748b
    classDef problem fill:#991b1b,color:#ffffff,stroke:#dc2626

    class A main
    class B,C,D storage
    class E,F problem
```

#### Problems Caused by Uncontrolled Redundancy

- Increased storage requirements.
- Additional maintenance effort.
- Increased possibility of conflicting updates.
- Update anomalies.
- Difficulty maintaining consistent records.

**Note:** Not all redundancy is undesirable. Replication, backups, and certain performance optimizations intentionally maintain additional copies of data.

---

### 4.2 Data Inconsistency

Data inconsistency occurs when different copies or representations of the same information contain conflicting values.

#### Example

Suppose student 101 changes their branch from AIML to CSE.

The admission department updates its file, but the library and accounts departments do not update their records.

| Department | Student ID | Branch |
|---|---|---|
| Admission | 101 | CSE |
| Library | 101 | AIML |
| Accounts | 101 | AIML |

The same student now has different branch values across different files.

```mermaid
flowchart TD
    A["Original Branch: AIML"]

    A --> B["Admission File"]
    A --> C["Library File"]
    A --> D["Accounts File"]

    B --> E["Updated Branch: CSE"]
    C --> F["Old Branch: AIML"]
    D --> G["Old Branch: AIML"]

    E --> H["Conflicting Information"]
    F --> H
    G --> H

    H --> I["Data Inconsistency"]

    classDef main fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef file fill:#334155,color:#ffffff,stroke:#64748b
    classDef updated fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef outdated fill:#b45309,color:#ffffff,stroke:#d97706
    classDef error fill:#991b1b,color:#ffffff,stroke:#dc2626

    class A main
    class B,C,D file
    class E updated
    class F,G outdated
    class H,I error
```

#### Consequences

- Incorrect reports.
- Unreliable information.
- Incorrect decision-making.
- Additional effort to identify and correct conflicting records.

#### Data Redundancy vs Data Inconsistency

| Feature | Data Redundancy | Data Inconsistency |
|---|---|---|
| Meaning | Duplication of information | Conflicting information |
| Cause | Multiple copies of data | Copies contain different values |
| Impact | Increased storage and maintenance | Unreliable or incorrect information |
| Example | Same branch stored in multiple files | Different branches for the same student |
| Control | Appropriate database design | Coordinated updates and integrity mechanisms |

**Important:** Redundancy increases the possibility of inconsistency, but redundancy does not automatically imply inconsistency.

---

### 4.3 Data Isolation

Data isolation in traditional file processing refers to information being scattered across separate files, formats, or applications, making integrated access difficult.

#### Example

Different university departments store information in different formats.

| Department | File | Format |
|---|---|---|
| Admission | students.csv | CSV |
| Examination | marks.json | JSON |
| Accounts | fees.xlsx | Excel |
| Library | library.txt | Text |

Suppose the university wants to identify students who:

- Scored above 85 marks.
- Have paid their fees.
- Have no pending library books.

The application must read multiple files, understand their formats, match corresponding student records, and combine the information.

```mermaid
flowchart TD
    A["Generate Combined Student Report"]

    A --> B["Read students.csv"]
    A --> C["Parse marks.json"]
    A --> D["Read fees.xlsx"]
    A --> E["Parse library.txt"]

    B --> F["Match Student IDs"]
    C --> F
    D --> F
    E --> F

    F --> G["Combine Records"]
    G --> H["Apply Conditions"]
    H --> I["Final Report"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef source fill:#334155,color:#ffffff,stroke:#64748b
    classDef process fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef result fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A main
    class B,C,D,E source
    class F,G,H process
    class I result
```

#### Problems

- Difficulty combining related information.
- Different file formats require different processing logic.
- Increased application complexity.
- Additional effort to maintain integrated reports.

**Important:** Data isolation in file processing is different from the Isolation property of ACID transactions. ACID isolation concerns interactions between concurrent transactions.

---

### 4.4 Difficulty in Accessing Data

Traditional file processing applications may require additional program logic whenever a new data retrieval requirement arises.

#### Example

Initially, a student management application supports:

- Displaying all students.
- Searching students by ID.

Later, the university requests:

> Display all AIML students who scored above 85 marks, sorted by marks in descending order.

If the application does not already support this operation, the developer must implement the required filtering and sorting logic.

#### Traditional File Processing Using Python

```python
import csv

with open(
    "students.csv",
    "r",
    newline="",
    encoding="utf-8"
) as file:

    reader = csv.DictReader(file)

    students = [
        row for row in reader
        if row["branch"] == "AIML"
        and int(row["marks"]) > 85
    ]

    students.sort(
        key=lambda row: (
            -int(row["marks"]),
            int(row["student_id"])
        )
    )

    for student in students:
        print(student["name"], student["marks"])
```

#### Using SQL

```sql
SELECT name, marks
FROM students
WHERE branch = 'AIML'
  AND marks > 85
ORDER BY marks DESC, student_id;
```

#### Expected Output

| name | marks |
|---|---|
| Meenakshi | 92 |
| Priya | 88 |

Both approaches can produce the same result.

However, SQL allows the developer to specify the required result without manually implementing record traversal and sorting.

#### Problems

- Additional development effort for new requirements.
- Increased application complexity.
- Difficulty supporting flexible or ad hoc queries.
- Repeated implementation of common data-processing operations.

---

### 4.5 Integrity Problems

Data integrity refers to maintaining the accuracy and validity of data according to applicable rules and constraints.

#### Example

A student management system may require the following rules:

| Field | Integrity Rule |
|---|---|
| Student ID | Must be unique |
| Name | Must not be missing or empty |
| Marks | Must be between 0 and 100 |
| Department ID | Must reference an existing department |
| Fees | Must not be negative |

Consider the following CSV file.

```csv
student_id,name,marks
101,Meenakshi,92
101,Asha,85
103,Riya,150
104,,78
```

The file contains several integrity violations.

| Record | Problem |
|---|---|
| Student 101 | Duplicate student ID |
| Student 103 | Marks outside the valid range |
| Student 104 | Missing student name |

A plain CSV file does not automatically enforce these application-specific rules.

The developer must implement validation in application code.

#### DBMS Solution

A relational DBMS can enforce integrity constraints.

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
        CHECK (TRIM(name) <> ''),
    marks INTEGER NOT NULL
        CHECK (marks BETWEEN 0 AND 100)
);
```

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies each record |
| NOT NULL | Prevents NULL values |
| CHECK | Enforces a specified condition |
| UNIQUE | Prevents duplicate values according to the constraint |
| FOREIGN KEY | Enforces referential integrity |

```mermaid
flowchart TD
    A["Insert or Update Record"]

    A --> B{"Satisfies Defined Constraints?"}

    B -->|"Yes"| C["Accept Record"]
    B -->|"No"| D["Reject Operation"]

    C --> E[("Database")]
    D --> F["Constraint Violation Error"]

    classDef main fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef decision fill:#b45309,color:#ffffff,stroke:#d97706
    classDef success fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef error fill:#991b1b,color:#ffffff,stroke:#dc2626

    class A main
    class B decision
    class C,E success
    class D,F error
```

**Important:** NOT NULL prevents NULL values but does not necessarily prevent empty strings. An additional CHECK constraint can enforce non-empty names.

A DBMS enforces defined rules, but it cannot automatically guarantee that every stored value is factually correct.

---

### 4.6 Atomicity Problems

Atomicity is one of the ACID properties of database transactions.

Atomicity ensures that the operations belonging to a transaction either complete together or have their effects undone together.

A transaction is a logical unit of work that may contain multiple database operations.

#### Example: Student Fee Payment

Suppose a student has a wallet balance of 10000 and needs to pay college fees of 5000.

Two operations are required:

1. Deduct 5000 from the student's wallet.
2. Add 5000 to the student's fee-payment record.

#### Initial State

| Record | Amount |
|---|---|
| Wallet Balance | 10000 |
| Fees Paid | 0 |

Suppose the first operation succeeds, but the system fails before the second operation.

#### Incorrect State

| Record | Amount |
|---|---|
| Wallet Balance | 5000 |
| Fees Paid | 0 |

The money has been deducted, but the fee payment has not been recorded.

This is an atomicity problem.

```mermaid
flowchart TD
    A["Initial State: Wallet 10000, Fees Paid 0"]

    A --> B["Deduct 5000 from Wallet"]
    B --> C{"System Failure?"}

    C -->|"Yes"| D["Payment Record Not Updated"]
    D --> E["Incorrect State: Wallet 5000, Fees Paid 0"]

    C -->|"No"| F["Record Fee Payment"]
    F --> G["Correct State: Wallet 5000, Fees Paid 5000"]

    classDef main fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef process fill:#334155,color:#ffffff,stroke:#64748b
    classDef decision fill:#b45309,color:#ffffff,stroke:#d97706
    classDef error fill:#991b1b,color:#ffffff,stroke:#dc2626
    classDef success fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A main
    class B,F process
    class C decision
    class D,E error
    class G success
```

#### DBMS Solution

A transactional DBMS allows related operations to be grouped into a transaction.

```sql
BEGIN;

UPDATE wallets
SET balance = balance - 5000
WHERE student_id = 101;

UPDATE fee_records
SET amount_paid = amount_paid + 5000
WHERE student_id = 101;

COMMIT;
```

If the transaction cannot be completed successfully, its uncommitted changes can be rolled back.

```sql
ROLLBACK;
```

```mermaid
flowchart TD
    A["BEGIN Transaction"]

    A --> B["Deduct Wallet Balance"]
    B --> C["Update Fee Record"]

    C --> D{"All Operations Successful?"}

    D -->|"Yes"| E["COMMIT"]
    D -->|"No"| F["ROLLBACK"]

    E --> G["All Changes Saved"]
    F --> H["Uncommitted Changes Undone"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef process fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef decision fill:#b45309,color:#ffffff,stroke:#d97706
    classDef success fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef rollback fill:#991b1b,color:#ffffff,stroke:#dc2626

    class A main
    class B,C process
    class D decision
    class E,G success
    class F,H rollback
```

**Note:** The SQL example assumes that the required tables and records exist, sufficient funds have been validated, and the application checks that both updates succeed before committing.

A production payment system requires additional validation and error-handling mechanisms.

---

### 4.7 Concurrent Access Anomalies

Concurrency refers to multiple users or processes accessing or modifying data during overlapping periods.

Without appropriate coordination, concurrent operations may produce incorrect results.

#### Example: Lost Update Problem

Suppose a university course has 10 available seats.

Two students register for the course simultaneously.

| Step | Student A | Student B |
|---|---|---|
| 1 | Reads available seats = 10 | |
| 2 | | Reads available seats = 10 |
| 3 | Calculates 10 - 1 = 9 | |
| 4 | | Calculates 10 - 1 = 9 |
| 5 | Writes available seats = 9 | |
| 6 | | Writes available seats = 9 |

Two students have registered, but the final available-seat count is 9 instead of 8.

One update has effectively been lost.

```mermaid
sequenceDiagram
    participant A as Student A
    participant F as Course Data
    participant B as Student B

    Note over F: Available Seats = 10

    A->>F: Read available seats
    F-->>A: 10

    B->>F: Read available seats
    F-->>B: 10

    Note over A: Calculate 10 - 1 = 9
    Note over B: Calculate 10 - 1 = 9

    A->>F: Write 9
    B->>F: Write 9

    Note over F: Actual seats = 9
    Note over F: Expected seats = 8
```

#### Common Concurrency Anomalies

| Anomaly | Description |
|---|---|
| Lost Update | One operation overwrites the effect of another update |
| Dirty Read | A transaction reads another transaction's uncommitted changes |
| Non-Repeatable Read | Re-reading a record returns a different value after another transaction commits a modification |
| Phantom Read | Repeating a query returns a different set of matching rows due to another committed transaction |

#### DBMS Solution

Database management systems may provide concurrency-control mechanisms such as:

- Locking.
- Transaction isolation levels.
- Multiversion Concurrency Control (MVCC).
- Atomic update operations.
- Transaction scheduling and conflict handling.

For example:

```sql
UPDATE courses
SET available_seats = available_seats - 1
WHERE course_id = 1
  AND available_seats > 0;
```

This statement updates the available-seat count using its current value rather than writing a previously calculated value.

The application must also verify that a row was updated and create the corresponding registration record within the same transaction.

**Important:** A DBMS does not automatically prevent every concurrency anomaly under every isolation level. Correct transaction design and suitable concurrency controls are necessary.

---

### 4.8 Security Problems

Data security involves protecting information against unauthorized access, modification, disclosure, and destruction.

Traditional file processing systems commonly rely on operating system permissions and application-level authorization.

These mechanisms can be sufficient for simple applications, but implementing detailed access rules becomes more complex as the application grows.

#### Example

A university has different types of users.

| User | Required Access |
|---|---|
| Student | View their own marks |
| Teacher | Update marks for assigned students |
| Accountant | Manage fee records |
| Administrator | Manage authorized system operations |

If all records are stored in a single CSV file, granting direct read access to the file may expose more information than a user requires.

#### DBMS Solution

Some database management systems provide:

- Authentication.
- Authorization.
- User roles.
- Table-level privileges.
- Column-level privileges.
- Row-level security.
- Views.
- Auditing capabilities.

```mermaid
flowchart TD
    A["User Request"]

    A --> B["Authentication"]
    B --> C{"Identity Verified?"}

    C -->|"No"| D["Access Denied"]
    C -->|"Yes"| E["Authorization"]

    E --> F{"Required Permission Available?"}

    F -->|"Yes"| G["Allow Authorized Operation"]
    F -->|"No"| D

    G --> H[("Database")]

    classDef main fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef decision fill:#b45309,color:#ffffff,stroke:#d97706
    classDef success fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef error fill:#991b1b,color:#ffffff,stroke:#dc2626

    class A,B,E main
    class C,F decision
    class G,H success
    class D error
```

#### PostgreSQL Example

Grant read access to a teacher role.

```sql
GRANT SELECT ON students TO teacher;
```

Grant permission to update the marks column.

```sql
GRANT UPDATE (marks) ON students TO teacher;
```

Remove the permission to update marks.

```sql
REVOKE UPDATE (marks) ON students FROM teacher;
```

These statements assume that the table and teacher role already exist.

Additional restrictions, such as allowing teachers to update only their assigned students, require row-level security or appropriate application authorization.

**Important:** These examples use PostgreSQL. SQLite does not provide the same built-in user and GRANT-based privilege system.

A DBMS provides security mechanisms, but they must be configured correctly.

---

### 4.9 Program-Data Dependence

Program-data dependence occurs when application code is tightly coupled to the structure or representation of stored data.

Changes in the file structure may require changes in application programs.

#### Original File Structure

```csv
student_id,name,branch
101,Meenakshi,AIML
```

The application reads the fields according to their positions.

```python
student_id = row[0]
name = row[1]
branch = row[2]
```

#### Modified File Structure

Suppose a new email column is added.

```csv
student_id,email,name,branch
101,student@example.com,Meenakshi,AIML
```

The original application now interprets the fields incorrectly.

| Variable | Expected Value | Actual Value |
|---|---|---|
| student_id | 101 | 101 |
| name | Meenakshi | student@example.com |
| branch | AIML | Meenakshi |

The application must be modified to match the new file structure.

#### DBMS Solution

A relational DBMS maintains schema information and allows applications to retrieve explicitly named columns.

```sql
SELECT student_id, name, branch
FROM students;
```

Adding an unrelated email column does not necessarily affect this query.

```mermaid
flowchart TD
    subgraph FILE["Traditional File Processing"]
        A["Application Program"]
        B["File Structure"]
        C["File Structure Changes"]
        D["Application May Require Modification"]

        A --> B --> C --> D
    end

    subgraph DB["Database Approach"]
        E["Application Program"]
        F["SQL Interface"]
        G["DBMS"]
        H["Physical Storage"]
        I["Physical Storage Changes"]
        J["Application May Remain Unchanged"]

        E --> F --> G --> H --> I --> J
    end

    classDef application fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef storage fill:#334155,color:#ffffff,stroke:#64748b
    classDef warning fill:#b45309,color:#ffffff,stroke:#d97706
    classDef success fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,E,F,G application
    class B,H storage
    class C,D,I warning
    class J success
```

This introduces the concept of **data independence**.

Data independence reduces the impact of certain changes in data organization or storage on application programs.

**Note:** File-based applications can also reduce dependence by using named fields and abstraction layers. Similarly, a DBMS cannot prevent every schema change from affecting applications.

Data independence will be studied in detail in Chapter 05.

---

### 4.10 Backup and Recovery Difficulties

Backup and recovery are essential for protecting data against failures, accidental deletion, corruption, and other forms of data loss.

#### Backup

A backup is a recoverable copy of data maintained to protect against data loss.

#### Recovery

Recovery is the process of restoring data or a usable system state after a failure.

#### Backup vs Recovery

| Feature | Backup | Recovery |
|---|---|---|
| Purpose | Protects against data loss | Restores data or system state |
| Operation | Creates a recoverable copy | Restores data using available recovery mechanisms |
| Timing | Normally performed before data loss | Performed after failure or data loss |
| Examples | File copies, snapshots, database dumps | Restore operations, crash recovery, point-in-time recovery |

#### Problem in Traditional File Processing

Suppose the university maintains the following files:

```text
students.csv
fees.csv
marks.csv
library.csv
```

The files are backed up at different times.

| File | Backup Time |
|---|---|
| students.csv | 10:00 AM |
| fees.csv | 11:00 AM |
| marks.csv | 12:00 PM |

If the system fails at 1:00 PM, restoring these files may produce an inconsistent application state because the files represent different moments in time.

#### DBMS Solution

Depending on the database system, recovery mechanisms may include:

- Transaction logs.
- Crash recovery.
- Checkpoints.
- Consistent backups.
- Database restore utilities.
- Continuous log archiving.
- Point-in-time recovery.

```mermaid
flowchart LR
    A[("Database")]

    A --> B["Consistent Backup"]
    A --> C["Transaction Logs"]

    B --> D["Recovery Process"]
    C --> D

    E["System Failure"] --> D

    D --> F[("Recovered Database")]

    classDef database fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef storage fill:#334155,color:#ffffff,stroke:#64748b
    classDef process fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef error fill:#991b1b,color:#ffffff,stroke:#dc2626
    classDef success fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A database
    class B,C storage
    class D process
    class E error
    class F success
```

For example, PostgreSQL supports several backup approaches:

- SQL dumps.
- File-system-level backups.
- Continuous archiving and point-in-time recovery.

**Important:** Crash recovery is not a replacement for backups. A DBMS still requires an appropriate backup strategy, secure backup storage, and tested recovery procedures.

---

## 5. How DBMS Solves File Processing Problems

A Database Management System provides a common layer between applications and stored data.

Instead of requiring each application to independently implement common data-management operations, applications can use the capabilities provided by the DBMS.

### Database Approach

```mermaid
flowchart TD
    A["Admission Application"]
    B["Examination Application"]
    C["Accounts Application"]
    D["Library Application"]

    A <-->|"Queries"| E["Database Management System"]
    B <-->|"Queries"| E
    C <-->|"Queries"| E
    D <-->|"Queries"| E

    E <--> F[("University Database")]

    F --- G["Students Table"]
    F --- H["Marks Table"]
    F --- I["Fees Table"]
    F --- J["Library Table"]

    classDef application fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef dbms fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef database fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef table fill:#334155,color:#ffffff,stroke:#64748b

    class A,B,C,D application
    class E dbms
    class F database
    class G,H,I,J table
```

### Problems and DBMS Solutions

| File Processing Problem | DBMS Mechanism |
|---|---|
| Data Redundancy | Normalization and appropriate schema design |
| Data Inconsistency | Constraints and coordinated updates |
| Data Isolation | Integrated schemas and query operations |
| Difficulty in Accessing Data | Query languages and query engines |
| Integrity Problems | Primary keys, foreign keys, and other constraints |
| Atomicity Problems | Transaction management |
| Concurrent Access Anomalies | Concurrency-control mechanisms |
| Security Problems | Roles, privileges, and access controls |
| Program-Data Dependence | Data abstraction and data independence |
| Backup and Recovery Difficulties | Database-aware backup and recovery mechanisms |

These mechanisms help address traditional file processing problems.

However, correct database design, configuration, and application implementation are still necessary.

---

## 6. Advantages of DBMS

### 6.1 Controlled Data Redundancy

Appropriate database design and normalization help reduce unnecessary duplication of information.

### 6.2 Improved Data Consistency

Coordinated updates and integrity constraints help maintain consistent information.

### 6.3 Improved Data Sharing

Multiple authorized applications and users can access shared data.

### 6.4 Improved Data Integrity

Database constraints help prevent operations that violate defined rules.

### 6.5 Improved Security

Database systems may provide authentication, authorization, roles, privileges, and other access-control mechanisms.

### 6.6 Data Independence

Data abstraction reduces dependencies between application programs and certain aspects of data organization or physical storage.

### 6.7 Efficient Data Access

Query languages, indexes, and query optimization can improve data retrieval and processing.

### 6.8 Transaction Management

Related operations can be grouped into transactions to maintain reliable updates.

### 6.9 Concurrency Control

A DBMS provides mechanisms to coordinate simultaneous data access and modification.

### 6.10 Backup and Recovery

Database systems may provide backup utilities, transaction logs, and recovery mechanisms.

### 6.11 Multiple Views

Different users and applications can access customized representations of the same underlying data.

### 6.12 Improved Maintainability

Common data-management responsibilities can be handled by the DBMS rather than repeatedly implemented in every application.

### Summary of Advantages

| Advantage | Benefit |
|---|---|
| Controlled Redundancy | Reduces unnecessary duplication |
| Data Consistency | Reduces conflicting information |
| Data Sharing | Supports authorized shared access |
| Data Integrity | Enforces defined rules |
| Security | Controls access to information |
| Data Independence | Reduces application-storage dependence |
| Query Processing | Supports flexible data retrieval |
| Transaction Management | Supports reliable multi-step operations |
| Concurrency Control | Coordinates simultaneous operations |
| Backup and Recovery | Supports protection and restoration of data |
| Multiple Views | Provides customized data representations |

---

## 7. Disadvantages of DBMS

Although a DBMS provides several benefits, it may introduce additional costs and complexity.

### 7.1 Complexity

Database design, configuration, and administration require appropriate technical knowledge.

### 7.2 Cost

Some database systems involve software licensing, hosting, infrastructure, and maintenance expenses.

Open-source and embedded databases can reduce some of these costs.

### 7.3 Resource Requirements

Database engines consume processing power, memory, and storage resources.

### 7.4 Administration and Maintenance

Larger database systems may require specialized administration, monitoring, and maintenance.

### 7.5 Migration Complexity

Migrating existing files, applications, and records to a database may require considerable effort.

### 7.6 Performance Overhead

For simple sequential file operations, a database engine may introduce unnecessary processing overhead.

### 7.7 Security Configuration

Incorrect access-control settings may expose sensitive information.

### 7.8 Shared Failure Impact

Failure of a shared database may affect multiple applications that depend on it.

Replication, backups, and high-availability mechanisms can help reduce this risk.

### 7.9 Learning Curve

Developers may need to learn database design, query languages, transactions, and database-specific behavior.

### Summary of Disadvantages

| Disadvantage | Explanation |
|---|---|
| Complexity | Requires database knowledge |
| Cost | May involve licensing and infrastructure expenses |
| Resource Requirements | Consumes memory, CPU, and storage |
| Maintenance | May require specialized administration |
| Migration | Existing data and applications may need modification |
| Performance Overhead | May be unnecessary for simple tasks |
| Security Risks | Incorrect configuration can expose data |
| Shared Failure Impact | Database failures may affect dependent applications |
| Learning Curve | Requires additional technical skills |

**Note:** These disadvantages depend on the selected DBMS and deployment architecture. SQLite, for example, is lightweight and does not require a separate database server.

---

## 8. File System vs DBMS

In this comparison, the term file system refers to the traditional application-managed file processing approach rather than the operating system's file system itself.

| Feature | Traditional File Processing | DBMS Approach |
|---|---|---|
| Data Storage | Application-managed files | Database-managed storage |
| Data Organization | Application-defined formats | Defined data models |
| Data Redundancy | Controlled by application design | Controlled through database design |
| Data Consistency | Application responsibility | Constraints and transaction mechanisms |
| Data Isolation | Information may be scattered across files | Supports integrated data access |
| Data Access | Custom programs or external tools | Built-in query interfaces |
| Data Integrity | Application-level validation | Database constraints and application validation |
| Atomicity | Requires custom mechanisms | Supported by transactional DBMSs |
| Concurrency | File locks or custom synchronization | Built-in concurrency mechanisms |
| Security | File permissions and application logic | Database-specific access-control mechanisms |
| Backup | External tools or custom procedures | Database-aware backup mechanisms |
| Recovery | Custom or external recovery logic | Database recovery mechanisms |
| Data Independence | Often dependent on file structure | Supports data abstraction |
| Relationships | Application-managed | Supported according to the data model |
| Query Optimization | Application or external tool responsibility | Query optimization capabilities |
| Performance | Efficient for certain simple operations | Can optimize complex database workloads |
| Cost | Often low for basic applications | Depends on product and deployment |
| Complexity | Relatively simple initially | May require additional configuration |
| Scalability | Depends on application architecture | Depends on DBMS architecture and design |
| Examples | CSV, TXT, and JSON-based applications | MySQL, PostgreSQL, SQLite |

### Architecture Comparison

```mermaid
flowchart TD
    subgraph FILE["Traditional File Processing"]
        A["Application 1"] <--> D[("File 1")]
        B["Application 2"] <--> E[("File 2")]
        C["Application 3"] <--> F[("File 3")]
    end

    subgraph DB["Database Approach"]
        G["Application 1"] <--> J["DBMS"]
        H["Application 2"] <--> J
        I["Application 3"] <--> J

        J <--> K[("Shared Logical Database")]
    end

    classDef application fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef file fill:#334155,color:#ffffff,stroke:#64748b
    classDef dbms fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef database fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,B,C,G,H,I application
    class D,E,F file
    class J dbms
    class K database
```

**Important:** A shared logical database does not necessarily mean that all data is physically stored in one file or on one machine. Database systems can also use distributed storage architectures.

---

## 9. When to Use Direct File Storage

Direct file storage may be appropriate when the data is relatively simple and advanced database capabilities are unnecessary.

### Suitable Conditions

- Data has a simple structure.
- Access patterns are straightforward.
- Complex relationships are unnecessary.
- Frequent concurrent updates are not required.
- Multi-step transactions are unnecessary or handled separately.
- Portability is important.
- Database configuration would introduce unnecessary complexity.

### Common Use Cases

| Use Case | Suitable File Format |
|---|---|
| Application Configuration | JSON, YAML, TOML |
| Small Tabular Datasets | CSV |
| Documentation | Markdown, TXT |
| Images | PNG, JPEG |
| Videos | MP4 |
| Dataset Exchange | CSV, Parquet |
| Sequential Logs | TXT, JSONL |
| Static Website Content | HTML, CSS, JavaScript |
| Machine Learning Model Artifacts | ONNX, Safetensors |

### Example

A Python application stores configuration settings in a JSON file.

```json
{
    "application_name": "Student Management",
    "theme": "dark",
    "language": "English",
    "debug": false
}
```

If the configuration is small and rarely modified, introducing a database may be unnecessary.

---

## 10. When to Use a DBMS

A DBMS is generally useful when applications require reliable data management, flexible queries, relationships, constraints, or coordinated updates.

### Suitable Conditions

- Multiple applications need to access shared data.
- Records have complex relationships.
- Data must satisfy integrity constraints.
- Applications require frequent searching and filtering.
- Multi-step transactions must be reliable.
- Multiple users access or modify records concurrently.
- Detailed access controls are required.
- Database-aware backup and recovery mechanisms are needed.

### Common Use Cases

| Application | Reason for Using a DBMS |
|---|---|
| Banking System | Reliable financial transactions |
| Railway Reservation | Concurrent booking management |
| Student Management | Related academic and personal records |
| E-Commerce | Orders, customers, payments, and inventory |
| Hospital Management | Data integrity and controlled access |
| Social Media | Interconnected user and content records |
| Inventory Management | Coordinated stock updates |
| Feature Stores | Consistent feature management and retrieval |
| RAG Applications | Embedding storage and similarity retrieval |

### Choosing Between File Storage and DBMS

```mermaid
flowchart TD
    A["Choose a Data Storage Approach"]

    A --> B{"Need Complex Queries or Relationships?"}

    B -->|"Yes"| C["Consider a DBMS"]
    B -->|"No"| D{"Need Multi-Step Transactions?"}

    D -->|"Yes"| C
    D -->|"No"| E{"Frequent Concurrent Updates?"}

    E -->|"Yes"| C
    E -->|"No"| F{"Simple Static or Sequential Data?"}

    F -->|"Yes"| G["Direct File Storage May Be Suitable"]
    F -->|"No"| C

    C --> H{"Local Embedded Application?"}

    H -->|"Yes"| I["Consider SQLite"]
    H -->|"No"| J["Evaluate a Server-Based DBMS"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef decision fill:#b45309,color:#ffffff,stroke:#d97706
    classDef database fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef file fill:#334155,color:#ffffff,stroke:#64748b

    class A main
    class B,D,E,F,H decision
    class C,I,J database
    class G file
```

This flowchart is a general decision guide rather than an absolute rule.

The final choice depends on workload, application requirements, reliability, performance, deployment architecture, and maintenance costs.

---

## 11. Real-World Case Study — Student Management System

Consider a university that needs to manage:

- Student personal information.
- Examination marks.
- Fee payments.
- Library records.

### 11.1 Traditional File Processing Approach

Each department maintains its own files.

#### students.csv

| student_id | name | branch |
|---|---|---|
| 101 | Meenakshi | AIML |
| 102 | Asha | CSE |

#### marks.csv

| student_id | name | branch | subject | marks |
|---|---|---|---|---|
| 101 | Meenakshi | AIML | DBMS | 92 |
| 102 | Asha | CSE | DBMS | 85 |

#### fees.csv

| student_id | name | branch | amount_paid |
|---|---|---|---|
| 101 | Meenakshi | AIML | 50000 |
| 102 | Asha | CSE | 45000 |

#### Problems

- Student names and branches are duplicated.
- Updating personal information requires coordinated changes across files.
- Combining marks and fee records requires additional application logic.
- Integrity constraints must be implemented by applications.
- Concurrent updates require synchronization.

### 11.2 Relational Database Approach

Instead of repeating student information in every department's records, related data can be organized into separate tables connected through student IDs.

#### Students Table

| student_id (PK) | name | branch |
|---|---|---|
| 101 | Meenakshi | AIML |
| 102 | Asha | CSE |

#### Marks Table

| mark_id (PK) | student_id (FK) | subject | marks |
|---|---|---|---|
| 1 | 101 | DBMS | 92 |
| 2 | 102 | DBMS | 85 |

#### Fees Table

| payment_id (PK) | student_id (FK) | amount_paid |
|---|---|---|
| 1 | 101 | 50000 |
| 2 | 102 | 45000 |

### Entity Relationship Diagram

```mermaid
erDiagram
    STUDENTS ||--o{ MARKS : receives
    STUDENTS ||--o{ FEES : makes
    STUDENTS ||--o{ LIBRARY_RECORDS : has

    STUDENTS {
        int student_id PK
        string name
        string branch
    }

    MARKS {
        int mark_id PK
        int student_id FK
        string subject
        int marks
    }

    FEES {
        int payment_id PK
        int student_id FK
        int amount_paid
    }

    LIBRARY_RECORDS {
        int record_id PK
        int student_id FK
        string book_name
        string issue_date
    }
```

### Understanding the Relationships

- One student may have multiple marks records.
- One student may have multiple fee-payment records.
- One student may have multiple library records.
- Each marks, fee-payment, or library record belongs to one student.

### Updating Student Information

If student 101 changes their branch, the application updates the students table.

```sql
UPDATE students
SET branch = 'CSE'
WHERE student_id = 101;
```

The branch does not need to be updated in the marks and fees tables because those tables reference the student ID rather than storing separate copies of the branch.

### Retrieving Related Information

```sql
SELECT
    s.student_id,
    s.name,
    s.branch,
    m.subject,
    m.marks
FROM students AS s
JOIN marks AS m
    ON s.student_id = m.student_id
ORDER BY s.student_id, m.mark_id;
```

### Expected Output

| student_id | name | branch | subject | marks |
|---|---|---|---|---|
| 101 | Meenakshi | CSE | DBMS | 92 |
| 102 | Asha | CSE | DBMS | 85 |

### Benefits of the Relational Approach

- Reduced unnecessary duplication.
- Easier coordinated updates.
- Improved integrity through constraints.
- Easier retrieval of related records.
- Better separation of different types of information.

**Note:** Primary keys, foreign keys, joins, ER diagrams, and normalization will be studied in detail in later chapters.

---

## 12. Practical Implementation — CSV vs Relational Database

### Objective

Implement a simple student record system using:

1. Traditional CSV file processing.
2. A relational database using SQLite.

Compare data storage, retrieval, filtering, validation, and transaction support.

### Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application programming |
| CSV Module | Reading and writing CSV files |
| SQLite3 Module | Connecting Python with SQLite |
| SQLite | Embedded relational database |
| SQL | Database operations |

SQLite is suitable for this beginner-level practical because it does not require a separate database server.

The Python `csv` module is part of the standard library. The `sqlite3` module is included in most standard Python installations, although some distributions may omit it.

### Suggested Folder Structure

```text
practicals/
└── 01-File-System-vs-DBMS/
    ├── students.csv
    ├── file_based_system.py
    ├── dbms_based_system.py
    ├── integrity_demo.py
    ├── student_database.sql
    └── observations.md
```

---

### 12.1 Practical 1 — Traditional File Processing

#### File: students.csv

```csv
student_id,name,branch,marks
101,Meenakshi,AIML,92
102,Asha,CSE,85
103,Riya,IT,78
104,Priya,AIML,88
```

#### File: file_based_system.py

```python
import csv
from pathlib import Path

FILE_NAME = Path(__file__).with_name("students.csv")


def display_students():
    with open(
        FILE_NAME,
        "r",
        newline="",
        encoding="utf-8"
    ) as file:

        reader = csv.DictReader(file)

        for row in reader:
            print(row)


def search_student(student_id):
    with open(
        FILE_NAME,
        "r",
        newline="",
        encoding="utf-8"
    ) as file:

        reader = csv.DictReader(file)

        for row in reader:
            if int(row["student_id"]) == student_id:
                return row

    return None


def filter_students(minimum_marks):
    with open(
        FILE_NAME,
        "r",
        newline="",
        encoding="utf-8"
    ) as file:

        reader = csv.DictReader(file)

        students = [
            row for row in reader
            if int(row["marks"]) > minimum_marks
        ]

    return sorted(
        students,
        key=lambda row: int(row["student_id"])
    )


if __name__ == "__main__":

    print("All Students:")
    display_students()

    print("\nSearch Student:")
    print(search_student(101))

    print("\nStudents scoring above 85:")

    for student in filter_students(85):
        print(student)
```

### Understanding the Code

| Code | Purpose |
|---|---|
| import csv | Imports CSV processing functionality |
| Path(__file__) | Identifies the script's location |
| open() | Opens the data file |
| newline="" | Allows the CSV module to handle newlines correctly |
| csv.DictReader() | Represents each CSV record as a dictionary |
| for row in reader | Iterates over stored records |
| int(row["marks"]) | Converts a string value into an integer |
| sorted() | Sorts the filtered records |
| return None | Indicates that a matching record was not found |

### Expected Output

```text
All Students:
{'student_id': '101', 'name': 'Meenakshi', 'branch': 'AIML', 'marks': '92'}
{'student_id': '102', 'name': 'Asha', 'branch': 'CSE', 'marks': '85'}
{'student_id': '103', 'name': 'Riya', 'branch': 'IT', 'marks': '78'}
{'student_id': '104', 'name': 'Priya', 'branch': 'AIML', 'marks': '88'}

Search Student:
{'student_id': '101', 'name': 'Meenakshi', 'branch': 'AIML', 'marks': '92'}

Students scoring above 85:
{'student_id': '101', 'name': 'Meenakshi', 'branch': 'AIML', 'marks': '92'}
{'student_id': '104', 'name': 'Priya', 'branch': 'AIML', 'marks': '88'}
```

By default, the CSV reader returns field values as strings. Numeric conversion must be performed when required.

---

### 12.2 Practical 2 — Relational Database Using SQLite

#### File: dbms_based_system.py

```python
import sqlite3
from pathlib import Path

DATABASE_NAME = Path(__file__).with_name("students.db")


def main():

    connection = sqlite3.connect(DATABASE_NAME)

    try:

        cursor = connection.cursor()

        cursor.execute("""
            CREATE TABLE IF NOT EXISTS students (
                student_id INTEGER PRIMARY KEY,

                name TEXT NOT NULL
                    CHECK (TRIM(name) <> ''),

                branch TEXT NOT NULL
                    CHECK (TRIM(branch) <> ''),

                marks INTEGER NOT NULL
                    CHECK (
                        typeof(marks) = 'integer'
                        AND marks BETWEEN 0 AND 100
                    )
            )
        """)

        students = [
            (101, "Meenakshi", "AIML", 92),
            (102, "Asha", "CSE", 85),
            (103, "Riya", "IT", 78),
            (104, "Priya", "AIML", 88)
        ]

        cursor.executemany("""
            INSERT INTO students
            (student_id, name, branch, marks)
            VALUES (?, ?, ?, ?)
            ON CONFLICT(student_id) DO NOTHING
        """, students)

        connection.commit()

        print("All Students:")

        cursor.execute("""
            SELECT *
            FROM students
            ORDER BY student_id
        """)

        for row in cursor.fetchall():
            print(row)

        print("\nSearch Student:")

        cursor.execute("""
            SELECT *
            FROM students
            WHERE student_id = ?
        """, (101,))

        print(cursor.fetchone())

        print("\nStudents scoring above 85:")

        cursor.execute("""
            SELECT *
            FROM students
            WHERE marks > ?
            ORDER BY student_id
        """, (85,))

        for row in cursor.fetchall():
            print(row)

    except sqlite3.Error as error:

        connection.rollback()

        print("Database error:", error)

    finally:

        connection.close()


if __name__ == "__main__":
    main()
```

### Understanding the Code

| Code | Purpose |
|---|---|
| sqlite3.connect() | Opens or creates a database |
| connection.cursor() | Creates a cursor for executing SQL |
| cursor.execute() | Executes a SQL statement |
| cursor.executemany() | Executes a parameterized statement for multiple records |
| PRIMARY KEY | Enforces unique student identifiers |
| NOT NULL | Prevents NULL values |
| CHECK | Enforces a specified condition |
| typeof() | Returns the SQLite storage class of a value |
| ? | Parameter placeholder |
| fetchall() | Retrieves all remaining result rows |
| fetchone() | Retrieves the next result row |
| commit() | Commits pending transaction changes |
| rollback() | Rolls back pending transaction changes |
| close() | Closes the database connection |

The parameter placeholders allow values to be supplied separately from the SQL statement, avoiding unsafe string concatenation for query values.

SQLite uses dynamic typing in ordinary tables. The additional `typeof(marks)` check ensures that the stored marks value has the integer storage class.

The `ON CONFLICT(student_id) DO NOTHING` clause prevents duplicate sample records from being inserted when the script is executed again.

### Expected Output

```text
All Students:
(101, 'Meenakshi', 'AIML', 92)
(102, 'Asha', 'CSE', 85)
(103, 'Riya', 'IT', 78)
(104, 'Priya', 'AIML', 88)

Search Student:
(101, 'Meenakshi', 'AIML', 92)

Students scoring above 85:
(101, 'Meenakshi', 'AIML', 92)
(104, 'Priya', 'AIML', 88)
```

The expected output assumes a fresh practice database.

Existing records are preserved on subsequent executions.

**Note:** SQL does not guarantee result ordering without an ORDER BY clause.

---

### 12.3 Practical 3 — Demonstrating Data Integrity

#### Experiment A: Invalid Marks in CSV

Add the following record to a copy of the CSV file.

```csv
105,Student E,CSE,150
```

The CSV file can contain this record because the file format itself does not enforce a marks-validation rule.

The application must implement validation to reject invalid marks.

#### Experiment B: Invalid Marks in SQLite

#### File: integrity_demo.py

Run this program after executing `dbms_based_system.py`.

```python
import sqlite3
from pathlib import Path

DATABASE_NAME = Path(__file__).with_name("students.db")

connection = sqlite3.connect(DATABASE_NAME)

try:

    connection.execute("""
        INSERT INTO students
        (student_id, name, branch, marks)
        VALUES (?, ?, ?, ?)
    """, (105, "Student E", "CSE", 150))

    connection.commit()

    print("Record inserted successfully.")

except sqlite3.IntegrityError as error:

    connection.rollback()

    print("Integrity error:", error)

finally:

    connection.close()
```

### Expected Result

```text
Integrity error: CHECK constraint failed
```

The exact error message may include additional details about the failed constraint.

#### Experiment C: Duplicate Student ID

```sql
INSERT INTO students
(student_id, name, branch, marks)
VALUES (101, 'Another Student', 'CSE', 80);
```

The database rejects the operation because student ID 101 already exists.

#### Experiment D: Missing Name

```sql
INSERT INTO students
(student_id, name, branch, marks)
VALUES (106, NULL, 'AIML', 90);
```

The database rejects the operation because the name column does not allow NULL values.

#### Experiment E: Empty Name

```sql
INSERT INTO students
(student_id, name, branch, marks)
VALUES (107, '', 'AIML', 90);
```

The database rejects the operation because the CHECK constraint prevents empty or whitespace-only names.

### Integrity Experiment Summary

| Experiment | Plain CSV | SQLite with Defined Constraints |
|---|---|---|
| Valid student record | Accepted | Accepted |
| Duplicate student ID | Accepted unless validated | Rejected |
| Marks greater than 100 | Accepted unless validated | Rejected |
| Negative marks | Accepted unless validated | Rejected |
| Missing name | Can be represented as an empty field | NULL rejected |
| Empty name | Accepted unless validated | Rejected by CHECK |
| Non-integer marks | Accepted as text unless validated | Rejected if stored as a non-integer value |

---

### 12.4 Practical 4 — SQL Practice File

#### File: student_database.sql

This file is intended to be executed in a separate, fresh SQLite practice database.

```sql
-- Create the students table.

CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,

    name TEXT NOT NULL
        CHECK (TRIM(name) <> ''),

    branch TEXT NOT NULL
        CHECK (TRIM(branch) <> ''),

    marks INTEGER NOT NULL
        CHECK (
            typeof(marks) = 'integer'
            AND marks BETWEEN 0 AND 100
        )
);


-- Insert sample records.

INSERT INTO students
(student_id, name, branch, marks)
VALUES
    (101, 'Meenakshi', 'AIML', 92),
    (102, 'Asha', 'CSE', 85),
    (103, 'Riya', 'IT', 78),
    (104, 'Priya', 'AIML', 88);


-- Display all students.

SELECT *
FROM students
ORDER BY student_id;


-- Search for a student.

SELECT *
FROM students
WHERE student_id = 101;


-- Retrieve AIML students.

SELECT *
FROM students
WHERE branch = 'AIML'
ORDER BY student_id;


-- Retrieve students scoring above 85.

SELECT *
FROM students
WHERE marks > 85
ORDER BY student_id;


-- Sort students by marks.

SELECT *
FROM students
ORDER BY marks DESC, student_id;


-- Demonstrate transaction rollback.

BEGIN;

UPDATE students
SET marks = 95
WHERE student_id = 101;

ROLLBACK;


-- Verify that the original marks remain unchanged.

SELECT student_id, name, marks
FROM students
WHERE student_id = 101;


-- Demonstrate transaction commit.

BEGIN;

UPDATE students
SET marks = 95
WHERE student_id = 101;

COMMIT;


-- Verify that the updated marks are saved.

SELECT student_id, name, marks
FROM students
WHERE student_id = 101;
```

### Expected Transaction Results

| Operation | Marks of Student 101 |
|---|---|
| Initial State | 92 |
| After UPDATE and ROLLBACK | 92 |
| After UPDATE and COMMIT | 95 |

---

### 12.5 Practical Observations

After executing the programs, record the actual observations in `observations.md`.

| Experiment | CSV Approach | SQLite Approach |
|---|---|---|
| Store Records | Text records in a file | Records managed in a database table |
| Retrieve All Records | File iteration | SELECT query |
| Search Student | Application filtering | WHERE clause |
| Filter Marks | Python conditions | SQL conditions |
| Sort Records | Python sorting logic | ORDER BY clause |
| Duplicate ID | Requires application validation | PRIMARY KEY constraint |
| Invalid Marks | Requires application validation | CHECK constraint |
| Missing Name | Requires application validation | NOT NULL constraint |
| Empty Name | Requires application validation | CHECK constraint |
| Data Types | Values parsed by application | Database type handling and constraints |
| Transactions | Requires custom mechanisms | Built-in transaction support |
| Relationships | Application-managed | Database relationships and constraints |

### Practical Conclusion

The CSV approach is simple and suitable for basic file-based storage.

The relational database approach provides additional capabilities such as:

- Query processing.
- Integrity constraints.
- Transaction management.
- Structured relationships.
- Database-managed storage.

The practical demonstrates differences in functionality rather than proving that one approach is always faster.

A meaningful performance comparison requires larger datasets, equivalent workloads, and controlled measurements.

---

## 13. Applications in Artificial Intelligence and Machine Learning

File storage and database systems are complementary components of modern AI/ML applications.

Machine learning engineers frequently work with both approaches.

### 13.1 File-Based Storage in AI/ML

Common applications include:

- Training datasets in CSV or Parquet format.
- Images and video datasets.
- Audio recordings.
- Model configuration files.
- Model artifacts and checkpoints.
- Experiment exports.
- Data exchange between applications.

### 13.2 Database-Based Storage in AI/ML

Common applications include:

- Dataset metadata management.
- User information management.
- Feature storage and retrieval.
- Vector similarity search.
- Prediction record storage.
- Experiment metadata.
- Model registry backing storage.
- Application monitoring data.

### AI/ML Data Pipeline

```mermaid
flowchart TD
    A["Data Sources"]

    A --> B["CSV and Parquet Files"]
    A --> C["Images and Audio"]
    A --> D[("Databases")]

    B --> E["Data Collection"]
    C --> E
    D --> E

    E --> F["Data Preprocessing"]
    F --> G["Feature Engineering"]
    G --> H["Model Training"]
    H --> I["Model Evaluation"]
    I --> J["Model Deployment"]

    J --> K["Prediction Logs and Monitoring"]
    J --> L["Application Database"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef source fill:#334155,color:#ffffff,stroke:#64748b
    classDef process fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef deployment fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A main
    class B,C,D source
    class E,F,G,H,I process
    class J,K,L deployment
```

### Storage Selection in AI/ML

| AI/ML Task | Common Storage Approach |
|---|---|
| Kaggle Tabular Datasets | CSV, Parquet |
| Image Classification Datasets | Files or object storage |
| Audio Datasets | Files or object storage |
| Training Configuration | JSON, YAML |
| Model Artifacts | File or object storage |
| Dataset Metadata | Relational or other suitable database |
| Feature Retrieval | Feature stores backed by storage systems |
| RAG Embeddings | Vector database or vector index |
| Model Metadata | Model registry and its backing storage |
| Prediction Logs | Logging and monitoring infrastructure |

### Example: Plant Disease Classification System

An AI-powered plant disease classification application may store:

- Leaf images as files or in object storage.
- Image labels in a relational database.
- Disease categories in a database table.
- Model artifacts in file or object storage.
- Prediction records in a database or logging system.

```mermaid
flowchart TD
    A["Plant Disease Classification System"]

    A --> B["Leaf Images"]
    A --> C["Image Labels"]
    A --> D["Disease Categories"]
    A --> E["Trained Model"]
    A --> F["Prediction Records"]

    B --> G[("File or Object Storage")]
    E --> G

    C --> H[("Relational Database")]
    D --> H

    F --> I[("Database or Logging System")]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef data fill:#334155,color:#ffffff,stroke:#64748b
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A main
    class B,C,D,E,F data
    class G,H,I storage
```

The objective is not to replace every file with a database but to select the appropriate storage mechanism for each requirement.

---

## 14. Quick Revision Notes

| Term | Meaning |
|---|---|
| File System | Operating system mechanism for organizing files and directories |
| File Processing System | Application-managed data storage using files |
| DBMS | Software used to manage databases |
| Data Redundancy | Duplication of information |
| Data Inconsistency | Conflicting representations of the same information |
| Data Isolation | Scattered data that is difficult to combine |
| Data Integrity | Accuracy and validity according to applicable rules |
| Atomicity | All-or-nothing transaction behavior |
| Transaction | Logical unit of database work |
| Concurrency | Overlapping access by multiple users or processes |
| Lost Update | One update overwrites the effect of another |
| Dirty Read | Reading another transaction's uncommitted changes |
| Non-Repeatable Read | Re-reading a record returns a changed value |
| Phantom Read | Repeating a query returns a changed set of matching rows |
| Authentication | Verifying identity |
| Authorization | Determining permitted operations |
| Program-Data Dependence | Application dependence on data structure or representation |
| Data Independence | Reduced dependence between applications and data organization |
| Backup | Recoverable copy of data |
| Recovery | Restoration of data or a usable system state |
| Normalization | Organizing relational data to reduce unnecessary redundancy and anomalies |
| Constraint | Rule enforced on stored data |
| COMMIT | Completes a transaction and saves its changes |
| ROLLBACK | Undoes uncommitted transaction changes |

### Key Takeaways

- Traditional file processing applications directly manage their data files.
- A file system and a file processing system are different concepts.
- Uncontrolled data redundancy can lead to data inconsistency.
- Separate files and formats can make integrated data access difficult.
- Plain files do not provide built-in application-specific integrity constraints.
- Transactions help prevent incomplete multi-step updates.
- Concurrent operations require appropriate coordination.
- A DBMS provides mechanisms for querying, integrity, transactions, and recovery.
- Database capabilities vary across different DBMS products.
- A DBMS does not automatically guarantee perfect data consistency or security.
- Direct file storage can be suitable for simple or sequential workloads.
- A DBMS is useful when applications require relationships, constraints, flexible queries, and reliable updates.
- File storage and databases are complementary components of modern software and AI/ML applications.

---

## 15. Interview Questions

### Beginner-Level Questions

1. What is a traditional file processing system?
2. How does a file-based system work?
3. What is the difference between a file system and a file processing system?
4. What are the characteristics of traditional file processing systems?
5. Why do we need a DBMS?
6. What are the limitations of traditional file processing systems?
7. What is data redundancy?
8. What is data inconsistency?
9. What is data isolation?
10. What is data integrity?

### Conceptual Questions

11. What is the difference between data redundancy and data inconsistency?
12. Can redundancy exist without inconsistency?
13. Is all data redundancy undesirable?
14. Why is accessing data difficult in traditional file processing?
15. What is program-data dependence?
16. How does a DBMS support data independence?
17. What is atomicity?
18. What is a transaction?
19. What are concurrent access anomalies?
20. What is the lost update problem?
21. What is the difference between authentication and authorization?
22. What is the difference between backup and recovery?
23. How does a DBMS maintain data integrity?
24. How does a DBMS address traditional file processing problems?

### Comparison-Based Questions

25. What is the difference between traditional file processing and DBMS?
26. What are the advantages of DBMS?
27. What are the disadvantages of DBMS?
28. Is a DBMS always faster than direct file processing?
29. Does a DBMS eliminate all data redundancy?
30. When should we use direct file storage?
31. When should we use a DBMS?
32. Can a database be stored inside an operating system file?

### Practical Questions

33. Why does a CSV file allow duplicate student IDs?
34. How does a primary key prevent duplicate records?
35. How can a CHECK constraint validate student marks?
36. What is the difference between NOT NULL and a non-empty string constraint?
37. Why is ORDER BY required for guaranteed SQL result ordering?
38. What happens when a transaction is rolled back?
39. What happens when a transaction is committed?
40. Why are parameterized SQL queries preferred over string concatenation?

### AI/ML-Based Questions

41. Why are CSV and Parquet commonly used for machine learning datasets?
42. Why might an image classification system use both files and databases?
43. When should model artifacts be stored in file or object storage?
44. How can databases support machine learning applications?
45. What is the role of vector databases in RAG applications?

---

## 16. Important Interview Questions with Answers

### Q1. Why do we need a DBMS?

A DBMS provides systematic mechanisms for storing, retrieving, securing, and managing data.

It helps address traditional file processing problems such as uncontrolled redundancy, inconsistent records, difficult querying, integrity violations, incomplete updates, and concurrent access anomalies.

### Q2. What is data redundancy?

Data redundancy is the duplication of the same information across multiple records or storage locations.

### Q3. What is data inconsistency?

Data inconsistency occurs when different copies or representations of the same information contain conflicting values.

### Q4. What is the difference between redundancy and inconsistency?

Redundancy refers to repeated information, whereas inconsistency refers to conflicting information.

Redundant copies may contain identical values without being inconsistent.

### Q5. What is data isolation?

In traditional file processing, data isolation refers to related information being scattered across separate files, formats, or applications, making integrated access difficult.

### Q6. What is atomicity?

Atomicity ensures that the operations belonging to a transaction either complete together or have their effects undone together.

### Q7. What is the lost update problem?

The lost update problem occurs when concurrent operations modify the same data and one operation overwrites the effect of another without appropriate coordination.

### Q8. What is program-data dependence?

Program-data dependence occurs when application code depends on the structure or representation of stored data.

Changes in that structure may require modifications to the application.

### Q9. Does a DBMS eliminate all redundancy?

No. A DBMS helps control unnecessary redundancy through appropriate database design.

Some redundancy may be intentionally maintained for availability, performance, replication, and other requirements.

### Q10. Is a DBMS always faster than file processing?

No. Performance depends on workload, data volume, indexing, hardware, and implementation.

Direct file processing may be more efficient for certain simple sequential operations.

### Q11. When should we not use a DBMS?

Direct file storage may be preferable when data is simple, access patterns are straightforward, advanced queries and transactions are unnecessary, and a DBMS would introduce avoidable complexity.

### Q12. Can a database be stored in a file?

Yes. SQLite is an example of a relational database engine that can store a database in a single disk file.

### Q13. What is the difference between backup and recovery?

Backup creates a recoverable copy of data.

Recovery restores data or a usable system state after a failure.

### Q14. How does a DBMS maintain data integrity?

A DBMS provides mechanisms such as primary keys, foreign keys, UNIQUE constraints, CHECK constraints, NOT NULL constraints, and transaction management.

Application-level validation may also be required.

### Q15. Does a DBMS automatically prevent every concurrency anomaly?

No. Concurrency behavior depends on the database system, transaction design, isolation level, and concurrency-control mechanisms.

---

## 18. References

### Primary Textbook

- **Database System Concepts — Seventh Edition**
  - Authors: Abraham Silberschatz, Henry F. Korth, and S. Sudarshan.
  - Chapter 1: Introduction.
  - Section 1.2: Purpose of Database Systems.
  - [Official Book Website](https://www.db-book.com/)
  - [Official Chapter Slides](https://www.db-book.com/slides-dir/)
  - [Chapter 1 — Introduction (PDF)](https://www.db-book.com/slides-dir/PDF-dir/ch1.pdf)

### Python Official Documentation

- [Python CSV Module](https://docs.python.org/3/library/csv.html)
  - Reading and writing CSV records.
  - CSV readers and writers.
  - Dictionary-based record processing.

- [Python SQLite3 Module](https://docs.python.org/3/library/sqlite3.html)
  - Database connections.
  - SQL execution.
  - Parameterized queries.
  - Transaction management.
  - Database exception handling.

### SQLite Official Documentation

- [Appropriate Uses for SQLite](https://www.sqlite.org/whentouse.html)
  - Choosing an appropriate database engine.
  - Embedded database use cases.
  - Comparison with direct file storage and client-server databases.

- [SQLite CREATE TABLE](https://www.sqlite.org/lang_createtable.html)
  - Primary keys.
  - UNIQUE constraints.
  - CHECK constraints.
  - NOT NULL constraints.
  - SQLite data type behavior.

### PostgreSQL Official Documentation

- [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
  - Data integrity.
  - Primary keys.
  - Foreign keys.
  - CHECK constraints.

- [PostgreSQL — Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
  - Transaction management.
  - Atomicity.
  - COMMIT and ROLLBACK.

- [PostgreSQL — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
  - Concurrency control.
  - Transaction isolation levels.
  - Concurrent access anomalies.

- [PostgreSQL — Privileges](https://www.postgresql.org/docs/current/ddl-priv.html)
  - Database privileges.
  - GRANT and REVOKE.
  - Access control.

- [PostgreSQL — Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
  - SQL dumps.
  - File-system-level backups.
  - Continuous archiving.
  - Point-in-time recovery.

### Diagram Documentation

- [Mermaid Flowchart Documentation](https://mermaid.js.org/syntax/flowchart.html)
- [Mermaid Sequence Diagram Documentation](https://mermaid.js.org/syntax/sequenceDiagram.html)
- [Mermaid Entity Relationship Diagram Documentation](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)

### Content Attribution

The theoretical foundation of these notes follows the introductory database concepts presented in Database System Concepts.

Database-specific explanations and practical implementations are supported by the official Python, SQLite, and PostgreSQL documentation listed above.

The student management examples, comparison tables, interview questions, practical exercises, and Mermaid diagrams are original educational illustrations developed to explain these concepts.

The AI/ML applications section provides additional domain-specific context rather than reproducing textbook material.



