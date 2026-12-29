# 03 — Data Models

## Table of Contents

- Introduction to Data Models
- Need for Data Models
- Components of a Data Model
- Classification of Data Models
- Data Model vs Schema vs Instance
- Hierarchical Data Model
- Network Data Model
- Relational Data Model
- Entity Relationship Model
- Object-Oriented Data Model
- Object-Relational Data Model
- Semi-Structured Data Model
- Modern Database Models
- Comparison of Data Models
- Real-World Applications
- Choosing an Appropriate Data Model
- Practical Implementation
- Applications in AI/ML
- Quick Revision Notes
- Interview Questions and Answers
- Learning Outcomes
- References

---

## 1. Introduction to Data Models

A data model provides a framework for describing how information is organized, connected, manipulated, and restricted within a database.

It helps database designers represent real-world information in a form that a database system can manage.

A data model describes:

- The organization of data.
- Relationships between data elements.
- Operations that can be performed on data.
- Rules that determine valid data.
- The level of abstraction used to represent information.

### Example

Consider a university that needs to manage:

- Students
- Teachers
- Departments
- Courses
- Examinations
- Enrollments

Before implementing the database, the designer must determine:

- What information needs to be stored?
- How are students related to departments?
- How are students enrolled in courses?
- Which values must be unique?
- How can information be retrieved and updated?

A data model provides the concepts required to answer these questions.

```mermaid
flowchart TD
    A["Real-World System"]
    A --> B["Identify Data Requirements"]
    B --> C["Data Model"]
    C --> D["Data Structure"]
    C --> E["Data Operations"]
    C --> F["Data Constraints"]
    D --> G["Database Design"]
    E --> G
    F --> G
    G --> H[("Database")]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef component fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef database fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,B,C,G main
    class D,E,F component
    class H database
```

### Data Model Examples

| Data Model | Representation |
|---|---|
| Hierarchical | Tree of records |
| Network | Interconnected records |
| Relational | Relations or tables |
| Entity Relationship | Entities and relationships |
| Object-Oriented | Objects and classes |
| Object-Relational | Relations with extended data types |
| Semi-Structured | Flexible and potentially nested structures |
| Key-Value | Keys associated with values |
| Document | Structured documents |
| Graph | Nodes and relationships |
| Wide-Column | Partitioned rows and columns |

**Important:** These models are not necessarily mutually exclusive. Modern database systems may support multiple data models.

---

## 2. Need for Data Models

Without an appropriate data model, organizing complex information and defining relationships becomes difficult.

### 2.1 Data Organization

A data model provides a systematic way to organize information.

For example, the relational model organizes information into relations commonly represented as tables.

### 2.2 Data Abstraction

Data abstraction hides unnecessary implementation details and presents information at an appropriate level.

Users do not normally need to know the exact disk location of every database record.

### 2.3 Representation of Relationships

A data model helps represent relationships between different pieces of information.

Examples:

- A student belongs to a department.
- A teacher teaches courses.
- A student enrolls in multiple courses.

### 2.4 Data Integrity

A data model provides concepts for defining restrictions on valid data.

Examples:

- Student IDs must be unique.
- Marks must be between 0 and 100.
- An enrollment must refer to an existing student.

### 2.5 Data Manipulation

Data models define or support operations for retrieving and modifying information.

### 2.6 Communication

Conceptual models help developers, database designers, and business stakeholders understand common data requirements.

### 2.7 Database Design

An appropriate model provides a foundation for designing database schemas.

### 2.8 Maintainability

A well-designed database can be easier to understand, extend, and maintain.

### Summary

| Requirement | Role of Data Model |
|---|---|
| Organization | Provides a structured representation |
| Abstraction | Hides unnecessary details |
| Relationships | Represents connections between data |
| Integrity | Defines restrictions on valid information |
| Operations | Supports retrieval and modification |
| Communication | Helps stakeholders understand requirements |
| Design | Provides a foundation for database schemas |

---

## 3. Components of a Data Model

A data model can be understood through three fundamental components:

1. Data structure
2. Data operations
3. Data constraints

```mermaid
flowchart TD
    A["Data Model"]

    A --> B["Data Structure"]
    A --> C["Data Operations"]
    A --> D["Data Constraints"]

    B --> B1["Records and Attributes"]
    B --> B2["Relationships"]

    C --> C1["Retrieval"]
    C --> C2["Insertion"]
    C --> C3["Modification"]
    C --> C4["Deletion"]

    D --> D1["Uniqueness"]
    D --> D2["Valid Values"]
    D --> D3["Relationship Rules"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef category fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef detail fill:#334155,color:#ffffff,stroke:#64748b

    class A main
    class B,C,D category
    class B1,B2,C1,C2,C3,C4,D1,D2,D3 detail
```

### 3.1 Data Structure

Data structure describes the organization of information and the relationships between its elements.

Depending on the model, structural concepts may include:

- Tables
- Rows
- Columns
- Records
- Entities
- Attributes
- Objects
- Documents
- Nodes
- Relationships

#### Example: Relational Structure

| student_id | name | branch |
|---|---|---|
| 101 | Meenakshi | AIML |
| 102 | Asha | CSE |
| 103 | Riya | IT |

In this example:

- Students are represented using a table.
- Each row represents a student record.
- Columns describe student attributes.

#### Structure Across Different Models

| Model | Structural Concepts |
|---|---|
| Hierarchical | Parent and child records |
| Network | Records and owner-member links |
| Relational | Relations, tuples, and attributes |
| ER | Entities, attributes, and relationships |
| Object-Oriented | Objects and classes |
| Document | Documents, fields, and arrays |
| Graph | Nodes, relationships, and properties |

---

### 3.2 Data Operations

Data operations describe how information can be retrieved and modified.

Common operations include CRUD.

| Operation | Meaning | SQL Example |
|---|---|---|
| Create | Add a record | INSERT |
| Read | Retrieve records | SELECT |
| Update | Modify records | UPDATE |
| Delete | Remove records | DELETE |

#### Example: Insert

```sql
INSERT INTO students
(student_id, name, branch)
VALUES (104, 'Priya', 'AIML');
```

#### Example: Read

```sql
SELECT *
FROM students
ORDER BY student_id;
```

#### Example: Update

```sql
UPDATE students
SET branch = 'CSE'
WHERE student_id = 104;
```

#### Example: Delete

```sql
DELETE FROM students
WHERE student_id = 104;
```

Different data models support different operations.

For example:

- Relational models support operations such as selection, projection, and joins.
- Graph models support relationship and path traversal.
- Key-value models support retrieval and modification using keys.
- Document models support querying and updating document fields.

**Note:** SQL is a language commonly used with relational database systems. SQL commands are not themselves the complete theoretical definition of relational operations.

---

### 3.3 Data Constraints

Data constraints specify restrictions that valid database information must satisfy.

Constraints help maintain data integrity.

#### Example

| Attribute | Constraint |
|---|---|
| Student ID | Must uniquely identify a student |
| Name | Must not be NULL |
| Marks | Must be between 0 and 100 |
| Department ID | Must reference an existing department |
| Email | May be required to be unique |

#### Common Relational Constraints

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies records |
| FOREIGN KEY | Enforces referential integrity |
| UNIQUE | Restricts duplicate values |
| NOT NULL | Prevents NULL values |
| CHECK | Enforces a specified condition |

#### SQL Example

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,

    name VARCHAR(100) NOT NULL,

    marks INTEGER NOT NULL
        CHECK (marks BETWEEN 0 AND 100)
);
```

The database rejects operations that violate these defined constraints.

```mermaid
flowchart TD
    A["New Student Record"]
    A --> B{"Satisfies Constraints?"}

    B -->|"Yes"| C["Accept Record"]
    B -->|"No"| D["Reject Operation"]

    C --> E[("Database")]
    D --> F["Constraint Violation"]

    classDef main fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef decision fill:#b45309,color:#ffffff,stroke:#d97706
    classDef success fill:#0f766e,color:#ffffff,stroke:#14b8a6
    classDef error fill:#991b1b,color:#ffffff,stroke:#dc2626

    class A main
    class B decision
    class C,E success
    class D,F error
```

---

## 4. Classification of Data Models

Data models can be classified according to their level of abstraction.

The major categories are:

1. Conceptual or high-level data models.
2. Logical, representational, or implementation data models.
3. Physical or low-level data models.

```mermaid
flowchart TD
    A["Data Models by Level of Abstraction"]

    A --> B["Conceptual Models"]
    A --> C["Logical Models"]
    A --> D["Physical Models"]

    B --> B1["Entities"]
    B --> B2["Attributes"]
    B --> B3["Relationships"]

    C --> C1["Relational"]
    C --> C2["Hierarchical"]
    C --> C3["Network"]

    D --> D1["File Organization"]
    D --> D2["Record Layout"]
    D --> D3["Access Paths"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef level fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef detail fill:#334155,color:#ffffff,stroke:#64748b

    class A main
    class B,C,D level
    class B1,B2,B3,C1,C2,C3,D1,D2,D3 detail
```

### 4.1 Conceptual Data Models

Conceptual data models describe information using concepts that are close to how people understand the real world.

They focus on:

- What information is required?
- What entities exist?
- What relationships exist?
- What business rules must be represented?

They do not normally describe detailed physical storage mechanisms.

#### Example

A university contains students and departments.

A department may have many students.

Each student belongs to one department in this example.

```mermaid
erDiagram
    DEPARTMENT ||--o{ STUDENT : contains

    DEPARTMENT {
        int department_id
        string department_name
    }

    STUDENT {
        int student_id
        string name
    }
```

The Entity Relationship model is a common conceptual modeling approach.

#### Characteristics

- High level of abstraction.
- Focuses on business requirements.
- Helps communicate database requirements.
- Usually independent of a particular DBMS product.
- Does not specify disk-level implementation.

---

### 4.2 Logical Data Models

Logical data models describe information using structures that can be implemented by database systems while hiding many physical storage details.

They focus on:

- Data organization.
- Attributes and data types.
- Relationships.
- Keys.
- Integrity rules.

#### Example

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

Here, the department_id attribute connects student records with department records.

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

#### Characteristics

- Describes the logical organization of data.
- Represents relationships and constraints.
- Hides many storage implementation details.
- Can be mapped to a database schema.

#### Examples

- Relational model.
- Hierarchical model.
- Network model.

---

### 4.3 Physical Data Models

Physical data models describe how data is represented and accessed at the storage level.

They focus on implementation details such as:

- Record formats.
- File organization.
- Storage pages and blocks.
- Index structures.
- Access paths.
- Partitioning and clustering strategies.

```mermaid
flowchart TD
    A["Logical Student Table"]
    A --> B["Physical Storage Organization"]

    B --> C["Data Pages"]
    B --> D["Index Structures"]
    B --> E["Storage Files"]

    C --> F[("Storage Device")]
    D --> F
    E --> F

    classDef logical fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef physical fill:#334155,color:#ffffff,stroke:#64748b
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A logical
    class B,C,D,E physical
    class F storage
```

#### Example: Index Creation

```sql
CREATE INDEX idx_students_name
ON students(name);
```

The index provides an additional access path that the DBMS may use to retrieve records efficiently.

The actual index implementation depends on the selected DBMS.

#### Characteristics

- Low level of abstraction.
- Implementation-oriented.
- Often DBMS-specific.
- Influences storage and query performance.

---

### 4.4 Conceptual vs Logical vs Physical Models

| Feature | Conceptual | Logical | Physical |
|---|---|---|---|
| Abstraction | High | Intermediate | Low |
| Main Focus | Business requirements | Data organization | Storage implementation |
| Audience | Stakeholders and designers | Database designers and developers | Database engineers and administrators |
| Entities | Yes | Represented through model structures | Implemented through storage structures |
| Relationships | Business relationships | Logical relationships | Physical access mechanisms |
| Keys | May identify entities | Defined explicitly where applicable | Implemented using database mechanisms |
| Storage Details | Not specified | Mostly hidden | Specified |
| Example | ER model | Relational schema | Index and page organization |

### Database Design Process

```mermaid
flowchart TD
    A["Requirement Analysis"]
    A --> B["Conceptual Design"]
    B --> C["Logical Design"]
    C --> D["Physical Design"]
    D --> E["Database Implementation"]

    B --- F["Entities and Relationships"]
    C --- G["Tables and Constraints"]
    D --- H["Indexes and Storage Organization"]

    classDef process fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef detail fill:#334155,color:#ffffff,stroke:#64748b
    classDef result fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,B,C,D process
    class F,G,H detail
    class E result
```

**Important:** The three categories of data models should not be confused with the external, conceptual, and internal levels of the three-schema database architecture.

These concepts are related, but they describe different aspects of database systems.

Database architecture will be studied in Chapter 04.

---

## 5. Data Model vs Schema vs Instance

These terms are related but have different meanings.

### 5.1 Data Model

A data model provides the general concepts used to describe a database.

Example:

The relational model provides concepts such as relations, attributes, tuples, and constraints.

### 5.2 Database Schema

A database schema describes the structure of a particular database using a selected data model.

Example:

```text
STUDENTS(student_id, name, branch)
```

### 5.3 Database Instance

A database instance, also called a database state in this context, represents the actual information stored at a particular moment.

| student_id | name | branch |
|---|---|---|
| 101 | Meenakshi | AIML |
| 102 | Asha | CSE |

### Comparison

| Feature | Data Model | Schema | Instance |
|---|---|---|---|
| Meaning | General modeling framework | Description of a particular database | Actual stored information |
| Example | Relational model | Students table definition | Student records |
| Purpose | Defines modeling concepts | Defines database structure | Represents current database state |
| Frequency of Change | Usually stable | Changes occasionally | Changes during data modifications |

```mermaid
flowchart TD
    A["Data Model: Relational"]
    A --> B["Schema: STUDENTS"]
    B --> C["Database Instance"]

    C --> D["101, Meenakshi, AIML"]
    C --> E["102, Asha, CSE"]
```

---

## 6. Hierarchical Data Model

The hierarchical data model organizes records into a tree-like structure.

Records are connected through parent-child relationships.

### Structure

- A tree contains a root.
- A parent record may have multiple child records.
- A non-root record has one parent within the basic hierarchy.
- Relationships are primarily represented through one-to-many structures.

### Example: University

```mermaid
flowchart TD
    A["University"]

    A --> B["AIML Department"]
    A --> C["CSE Department"]

    B --> D["Student 101"]
    B --> E["Student 104"]

    C --> F["Student 102"]
    C --> G["Student 103"]

    classDef root fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef parent fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef child fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A root
    class B,C parent
    class D,E,F,G child
```

### Terminology

| Term | Meaning |
|---|---|
| Root | Top-level record |
| Parent | Record containing subordinate records |
| Child | Record associated with a parent |
| Leaf | Record with no child records |
| Path | Sequence of connected records |

### Working

Data is commonly accessed by navigating predefined hierarchical paths.

For example:

```text
University
    → AIML Department
        → Student 101
```

### Advantages

- Natural representation of tree-shaped information.
- Clear parent-child organization.
- Efficient navigation when access follows known hierarchical paths.
- Suitable for stable hierarchical relationships.

### Limitations

- Complex many-to-many relationships are difficult to represent directly.
- Applications may depend on predefined navigation paths.
- Structural changes may require substantial redesign.
- Duplication may occur when information belongs to multiple branches.

### Real-World Applications

- Organizational hierarchies.
- Product category trees.
- Geographic classifications.
- Certain legacy enterprise databases.

### Database Example

IBM Information Management System (IMS) is a well-known hierarchical database system.

### Important Clarification

A file directory tree illustrates hierarchical organization, but an operating system file system is not automatically a hierarchical DBMS.

---

## 7. Network Data Model

The network data model organizes records using interconnected relationships.

Unlike a basic hierarchical model, a record can participate in multiple relationship sets and can be associated with more than one owner record.

The historical CODASYL network model represents connections using record types and owner-member set types.

### Structure

- Data is represented using records.
- Relationships connect records.
- Records may participate in multiple sets.
- Complex relationships can be represented through linked record structures.

### Example: Students and Courses

A student may enroll in multiple courses.

A course may contain multiple students.

```mermaid
flowchart TD
    S1["Student 101"]
    S2["Student 102"]

    E1["Enrollment 1"]
    E2["Enrollment 2"]
    E3["Enrollment 3"]

    C1["DBMS Course"]
    C2["AI Course"]

    S1 --> E1
    S1 --> E2
    S2 --> E3

    C1 --> E1
    C2 --> E2
    C1 --> E3

    classDef student fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef enrollment fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef course fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class S1,S2 student
    class E1,E2,E3 enrollment
    class C1,C2 course
```

The enrollment records connect students with courses.

This allows a many-to-many association to be represented using multiple owner-member relationships.

### Working

Applications commonly navigate from one record to another using predefined relationship paths.

For example:

```text
Student 101
    → Enrollment 1
        → DBMS Course
```

### Advantages

- More flexible than a strict hierarchical model.
- Supports complex interconnected records.
- Can represent many-to-many associations.
- Efficient navigation for known relationship paths.

### Limitations

- Complex database design.
- Navigation-oriented application logic.
- Structural changes can affect applications.
- Ad hoc queries may be more difficult than in relational systems.

### Real-World Applications

- Legacy manufacturing systems.
- Inventory and supply-chain systems.
- Complex record-based enterprise applications.

### Database Example

IDMS is a historical example of a network-model database system.

---

### 7.1 Hierarchical vs Network Model

| Feature | Hierarchical Model | Network Model |
|---|---|---|
| Structure | Tree | Network of connected records |
| Parent Association | One parent per non-root record in a basic tree | Records can participate in multiple owner-member sets |
| Relationships | Primarily one-to-many | Supports more complex associations |
| Navigation | Hierarchical paths | Multiple predefined relationship paths |
| Flexibility | Relatively limited | Greater relationship flexibility |
| Complexity | Simpler | More complex |
| Example | IBM IMS | IDMS |

```mermaid
flowchart TD
    subgraph H["Hierarchical Model"]
        A["Root"]
        A --> B["Parent A"]
        A --> C["Parent B"]
        B --> D["Child A"]
        C --> E["Child B"]
    end

    subgraph N["Network Model"]
        F["Owner A"]
        G["Owner B"]
        F --> I["Shared Member"]
        G --> I
        G --> J["Member B"]
    end
```

**Important:** The historical network database model and the modern graph database model are not identical.

Both represent connected information, but they differ in their modeling abstractions, query interfaces, and implementation approaches.

---

## 8. Relational Data Model

The relational data model was introduced by Edgar F. Codd in 1970.

It organizes information using relations, commonly represented as tables.

Each relation contains attributes and tuples.

The relational model has a mathematical foundation based on set theory and logic.

### Basic Structure

| student_id | name | branch |
|---|---|---|
| 101 | Meenakshi | AIML |
| 102 | Asha | CSE |
| 103 | Riya | IT |

### Relational Terminology

| Term | Meaning |
|---|---|
| Relation | A set of tuples defined over attributes |
| Tuple | A record or row |
| Attribute | A named property or column |
| Domain | Set of permitted values for an attribute |
| Degree | Number of attributes in a relation |
| Cardinality | Number of tuples in a relation |
| Primary Key | Selected key used to identify tuples |
| Foreign Key | Attribute or attribute group referencing a key in another or the same relation |

For the example relation:

- Degree = 3
- Cardinality = 3

**Note:** A mathematical relation is a set of tuples and therefore has no duplicate tuples or inherent row ordering. SQL tables may allow duplicate rows unless appropriate constraints are defined.

### Relationships Between Tables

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

### Basic SQL Query

```sql
SELECT student_id, name
FROM students
WHERE department_id = 1
ORDER BY student_id;
```

### Expected Output

| student_id | name |
|---|---|
| 101 | Meenakshi |
| 103 | Riya |

### Advantages

- Clear tabular representation.
- Strong mathematical foundation.
- Flexible declarative querying.
- Supports integrity constraints.
- Supports relationships between tables.
- Normalization can reduce unnecessary redundancy.
- Mature transaction and query-processing capabilities in many RDBMS products.

### Limitations

- Complex object structures may require additional mapping.
- Highly interconnected queries may require multiple joins.
- Schema changes may require migrations.
- Some distributed workloads require specialized design and scaling strategies.

### Real-World Applications

- Banking systems.
- Student management systems.
- E-commerce transactions.
- Inventory management.
- Enterprise resource planning.

### Database Examples

- MySQL
- PostgreSQL
- SQLite
- Oracle Database
- Microsoft SQL Server

### Why Is the Relational Model Widely Used?

- Standardized query language through SQL.
- Well-understood modeling principles.
- Mature database products and tooling.
- Support for integrity constraints.
- Flexible queries and relationships.
- Reliable transaction support in many implementations.

**Scope:** Relational algebra, relational keys, normalization, joins, and detailed relational design will be studied in later modules.

---

## 9. Entity Relationship Model

The Entity Relationship model, commonly called the ER model, is a conceptual approach to database design.

It was introduced by Peter Chen in 1976.

It represents real-world information using:

1. Entities
2. Attributes
3. Relationships

### 9.1 Entity

An entity is a distinguishable real-world object or concept about which information is maintained.

Examples:

- Student
- Teacher
- Department
- Course

### 9.2 Attribute

An attribute describes a property of an entity or relationship.

Examples of student attributes:

- Student ID
- Name
- Email
- Branch

### 9.3 Relationship

A relationship represents an association between entities.

Examples:

- A student enrolls in a course.
- A teacher teaches a course.
- A department contains students.

```mermaid
flowchart LR
    A["Student"]
    B{"Enrolls In"}
    C["Course"]

    A --- B --- C

    A --- D(["Student ID"])
    A --- E(["Name"])

    C --- F(["Course ID"])
    C --- G(["Course Name"])
```

The diagram is a simplified illustration of entity, relationship, and attribute concepts.

### 9.4 Relationship Cardinality

Cardinality constraints describe how many entity occurrences may participate in a relationship.

| Relationship | Meaning | Example |
|---|---|---|
| One-to-One | At most one related entity on each side | Person and assigned passport in a simplified model |
| One-to-Many | One entity may relate to multiple entities | Department and students |
| Many-to-Many | Multiple entities may relate to multiple entities | Students and courses |

### One-to-One

```mermaid
erDiagram
    PERSON ||--o| PASSPORT : holds
```

### One-to-Many

```mermaid
erDiagram
    DEPARTMENT ||--o{ STUDENT : contains
```

### Many-to-Many

```mermaid
erDiagram
    STUDENT }o--o{ COURSE : enrolls_in
```

### Advantages

- Easy to communicate database requirements.
- Provides a visual representation of information.
- Helps identify entities and relationships.
- Useful during conceptual database design.
- Can be transformed into a relational schema.

### Limitations

- Does not directly specify physical storage.
- Large ER diagrams may become difficult to understand.
- Some business rules require additional descriptions.
- Requires transformation into an implementation model.

### Real-World Applications

- Database requirement analysis.
- University database design.
- Hospital management system design.
- E-commerce database planning.
- Software system documentation.

**Important:** The ER model is primarily a conceptual design model. An ER diagram is not itself a database engine or storage system.

Detailed ER modeling will be studied in a later module.

---

## 10. Object-Oriented Data Model

The object-oriented data model represents information using objects, incorporating concepts associated with object-oriented programming.

An object may contain:

- Identity.
- State or attributes.
- Behavior or methods.

### Important Concepts

| Concept | Meaning |
|---|---|
| Object | Individual identifiable instance |
| Class | Definition of a category of objects |
| Object Identity | Identity independent of attribute values |
| Encapsulation | Combining state and behavior |
| Inheritance | Deriving characteristics from another class |
| Polymorphism | Supporting different behavior through common interfaces |

### Example

A student can be represented as an object.

```java
class Student {

    private int studentId;
    private String name;
    private String branch;

    public Student(
        int studentId,
        String name,
        String branch
    ) {
        this.studentId = studentId;
        this.name = name;
        this.branch = branch;
    }

    public void displayDetails() {

        System.out.println(studentId);
        System.out.println(name);
        System.out.println(branch);
    }
}
```

This Java example illustrates the structure of an object.

It does not persist the object in an object-oriented database.

### Class Representation

```mermaid
classDiagram
    class Person {
        +String name
        +displayDetails()
    }

    class Student {
        -int studentId
        -String branch
        +displayDetails()
    }

    class Course {
        -int courseId
        -String courseName
    }

    Person <|-- Student
    Student "0..*" -- "0..*" Course : enrolls in
```

### Working

An object-oriented database system can persist objects and maintain their identities and relationships.

This may reduce the need to transform complex application objects into separate relational tables.

### Advantages

- Natural representation of complex objects.
- Supports object identity and references.
- Can reduce object-relational mapping requirements.
- Useful for complex interconnected application structures.

### Limitations

- Smaller ecosystem than mainstream relational databases.
- Fewer universally adopted query standards.
- Product-specific implementation behavior.
- Complex object structures can be difficult to query and maintain.

### Real-World Applications

- Computer-aided design.
- Engineering systems.
- Scientific applications.
- Complex simulation data.

### Database Examples

- ObjectDB
- GemStone/S

---

## 11. Object-Relational Data Model

The object-relational data model extends relational database capabilities with richer data types and related features.

It retains relational tables and SQL-based access while allowing more complex representations of information.

Depending on the database system, extensions may include:

- User-defined types.
- Composite types.
- Arrays.
- Custom functions.
- Type-related inheritance mechanisms.

### Structure

```mermaid
flowchart TD
    A["Object-Relational Model"]

    A --> B["Relational Features"]
    A --> C["Extended Type Features"]

    B --> D["Tables"]
    B --> E["SQL"]
    B --> F["Constraints"]

    C --> G["Composite Types"]
    C --> H["Arrays"]
    C --> I["Custom Functions"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef category fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef detail fill:#334155,color:#ffffff,stroke:#64748b

    class A main
    class B,C category
    class D,E,F,G,H,I detail
```

### PostgreSQL Example

Define a composite address type.

```sql
CREATE TYPE address_type AS (
    city TEXT,
    state TEXT,
    postal_code TEXT
);
```

Create a table using that type.

```sql
CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    address address_type
);
```

Insert a record.

```sql
INSERT INTO students
VALUES (
    101,
    'Meenakshi',
    ROW(
        'Mathura',
        'Uttar Pradesh',
        '281001'
    )::address_type
);
```

Retrieve a field from the composite value.

```sql
SELECT
    student_id,
    name,
    (address).city AS city
FROM students
ORDER BY student_id;
```

### Expected Output

| student_id | name | city |
|---|---|---|
| 101 | Meenakshi | Mathura |

### Advantages

- Retains relational database capabilities.
- Supports richer data representations.
- Provides SQL-based access to extended types.
- Can reduce the need for some application-level transformations.

### Limitations

- Increased design complexity.
- Extended features may be vendor-specific.
- Portability between database products may be reduced.
- Requires knowledge of database-specific type behavior.

### Real-World Applications

- Geographic information systems.
- Scientific data management.
- Engineering applications.
- Applications with complex structured attributes.

### Database Example

PostgreSQL is commonly described as an object-relational database management system.

### Object-Oriented vs Object-Relational

| Feature | Object-Oriented | Object-Relational |
|---|---|---|
| Primary Structure | Objects | Relations with extended types |
| Object Identity | Fundamental concept | Usually relies on relational identifiers |
| Query Interface | Product-dependent | SQL and extensions |
| Relationships | Object references | Relational keys and extended structures |
| Example | ObjectDB | PostgreSQL |

---

## 12. Semi-Structured Data Model

The semi-structured data model represents information that does not necessarily follow a single uniform record structure.

Data may contain descriptive field names, nested structures, and optional attributes.

Different records can contain different fields.

### Common Representations

- JSON
- XML

### Example

```json
[
    {
        "student_id": 101,
        "name": "Meenakshi",
        "branch": "AIML",
        "skills": [
            "Java",
            "Python"
        ]
    },
    {
        "student_id": 102,
        "name": "Asha",
        "branch": "CSE",
        "email": "asha@example.com"
    }
]
```

The first record contains a skills array.

The second record contains an email field.

Both records can be represented without requiring identical fields.

### Nested Representation

```mermaid
flowchart TD
    A["Student Document"]

    A --> B["student_id: 101"]
    A --> C["name: Meenakshi"]
    A --> D["branch: AIML"]
    A --> E["skills"]

    E --> F["Java"]
    E --> G["Python"]
```

### Characteristics

- Flexible record structures.
- Supports nested information.
- Fields may be optional.
- Structure can be represented within the data.
- Validation rules can still be defined.

### Advantages

- Suitable for evolving information structures.
- Natural representation of nested data.
- Useful for exchanging data between applications.
- Can represent heterogeneous records.

### Limitations

- Inconsistent record structures may complicate processing.
- Validation requires appropriate schema or application rules.
- Complex relationships may require additional modeling.
- Repeated nested information may introduce redundancy.

### Real-World Applications

- REST API responses.
- Web application data.
- Configuration files.
- Product catalogs.
- Application events.
- Machine learning metadata.

**Important:** JSON and XML are data representation formats, not database management systems.

Semi-structured data can be stored in files, document databases, and relational databases that support suitable data types.

---

## 13. Modern Database Models

Modern database systems support different models to address different application requirements.

Several models are commonly associated with NoSQL databases.

Major categories include:

- Key-value.
- Document.
- Graph.
- Wide-column.

```mermaid
flowchart TD
    A["Common NoSQL Data Model Families"]

    A --> B["Key-Value"]
    A --> C["Document"]
    A --> D["Graph"]
    A --> E["Wide-Column"]

    B --> B1["Redis"]
    C --> C1["MongoDB"]
    D --> D1["Neo4j"]
    E --> E1["Apache Cassandra"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef model fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef example fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A main
    class B,C,D,E model
    class B1,C1,D1,E1 example
```

**Important:** NoSQL is an umbrella term rather than one specific data model.

NoSQL databases do not necessarily lack schemas, constraints, query languages, or transaction support. Capabilities depend on the database product.

---

## 14. Key-Value Data Model

The key-value model associates unique keys with corresponding values.

A key is used to identify and access its associated value.

### Structure

```text
Key → Value
```

### Example

| Key | Value |
|---|---|
| student:101:name | Meenakshi |
| student:101:branch | AIML |
| student:102:name | Asha |
| student:102:branch | CSE |

```mermaid
flowchart LR
    A["student:101:name"] --> B["Meenakshi"]
    C["student:101:branch"] --> D["AIML"]
    E["student:102:name"] --> F["Asha"]

    classDef key fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef value fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,C,E key
    class B,D,F value
```

### Common Operations

| Operation | Purpose |
|---|---|
| SET | Associate a value with a key |
| GET | Retrieve a value using its key |
| DEL | Remove a key and its associated value |

### Redis Example

```redis
SET student:101:name "Meenakshi"

GET student:101:name

DEL student:101:name
```

The GET operation returns the stored value before the key is deleted.

Redis supports additional data structures, including hashes, lists, sets, and sorted sets.

### Advantages

- Simple key-based access.
- Efficient retrieval for suitable workloads.
- Useful for frequently accessed information.
- Straightforward representation of independent values.

### Limitations

- Complex relationship queries may be difficult.
- Access patterns often depend heavily on keys.
- Secondary querying capabilities vary by product.
- Applications may need additional modeling logic.

### Real-World Applications

- Caching.
- Session management.
- Shopping carts.
- Rate-limiting counters.
- Temporary application state.

### Database Examples

- Redis
- Amazon DynamoDB, which also supports document-oriented features.

---

## 15. Document Data Model

The document model stores information in structured documents.

Documents can contain:

- Fields.
- Nested documents.
- Arrays.
- Scalar values.

Documents are commonly grouped into collections.

### Example

```json
{
    "student_id": 101,
    "name": "Meenakshi",
    "branch": "AIML",
    "skills": [
        "Java",
        "Python"
    ],
    "address": {
        "city": "Mathura",
        "state": "Uttar Pradesh"
    }
}
```

### Document Structure

```mermaid
flowchart TD
    A[("Students Collection")]

    A --> B["Student Document 101"]
    A --> C["Student Document 102"]

    B --> D["Name"]
    B --> E["Branch"]
    B --> F["Skills Array"]
    B --> G["Address Document"]

    F --> H["Java"]
    F --> I["Python"]

    G --> J["City"]
    G --> K["State"]

    classDef collection fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef document fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef field fill:#334155,color:#ffffff,stroke:#64748b

    class A collection
    class B,C,G document
    class D,E,F,H,I,J,K field
```

### MongoDB Example

```javascript
db.students.insertOne({
    student_id: 101,
    name: "Meenakshi",
    branch: "AIML",
    skills: ["Java", "Python"]
});
```

Retrieve matching documents.

```javascript
db.students.find({
    branch: "AIML"
});
```

### Embedding and Referencing

Document databases can represent related information using different approaches.

#### Embedding

Related information is stored inside a document.

```json
{
    "student_id": 101,
    "name": "Meenakshi",
    "department": {
        "department_id": 1,
        "name": "AIML"
    }
}
```

#### Referencing

Related information is stored separately and connected through identifiers.

```json
{
    "student_id": 101,
    "name": "Meenakshi",
    "department_id": 1
}
```

A separate department document stores department details.

The appropriate choice depends on access patterns, update frequency, relationships, and duplication requirements.

### Advantages

- Natural representation of nested information.
- Flexible document structures.
- Related information can be retrieved together.
- Suitable for many application-oriented data structures.

### Limitations

- Embedded data may introduce duplication.
- Updates to repeated information may require coordination.
- Complex relationships may be more difficult to model.
- Document size and query behavior depend on the database product.

### Real-World Applications

- Product catalogs.
- Content management systems.
- User profiles.
- Web application backends.
- Application metadata.

### Database Examples

- MongoDB
- CouchDB

**Note:** MongoDB stores documents using BSON, a binary document representation that supports additional types beyond standard JSON.

---

## 16. Graph Data Model

The graph data model represents information using connected entities.

In a property graph model, information is represented through:

- Nodes.
- Relationships.
- Properties.

### Components

| Component | Meaning |
|---|---|
| Node | Represents an entity |
| Relationship | Connects nodes |
| Property | Describes a node or relationship |
| Label | Categorizes nodes in systems such as Neo4j |

### Example: Student Knowledge Graph

```mermaid
flowchart LR
    A["Meenakshi"]
    B["Asha"]
    C["DBMS"]
    D["Machine Learning"]
    E["Python"]

    A -->|"ENROLLED_IN"| C
    A -->|"ENROLLED_IN"| D
    B -->|"ENROLLED_IN"| C
    A -->|"KNOWS"| E
    B -->|"KNOWS"| E

    classDef student fill:#1e40af,color:#ffffff,stroke:#2563eb
    classDef course fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef skill fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,B student
    class C,D course
    class E skill
```

### Neo4j Cypher Example

Create two nodes and a relationship.

```cypher
CREATE
    (s:Student {
        student_id: 101,
        name: 'Meenakshi'
    }),
    (c:Course {
        name: 'DBMS'
    }),
    (s)-[:ENROLLED_IN]->(c);
```

Retrieve the student's courses.

```cypher
MATCH
    (s:Student)-[:ENROLLED_IN]->(c:Course)
WHERE s.student_id = 101
RETURN s.name, c.name;
```

### Expected Output

| Student | Course |
|---|---|
| Meenakshi | DBMS |

### Advantages

- Natural representation of connected information.
- Supports relationship traversal.
- Useful for path-based queries.
- Suitable for complex relationship patterns.

### Limitations

- May be unnecessary for simple key-based workloads.
- Requires graph-oriented modeling knowledge.
- Performance depends on graph structure and query patterns.
- Distributed graph processing can be challenging.

### Real-World Applications

- Social networks.
- Recommendation systems.
- Fraud detection.
- Knowledge graphs.
- Dependency analysis.
- Network topology analysis.

### Database Examples

- Neo4j
- Amazon Neptune

**Note:** Property graphs are one graph modeling approach. RDF-based graph systems use a different representation based on triples.

---

## 17. Wide-Column Data Model

Wide-column databases organize information using rows, columns, and key-based grouping.

They are commonly associated with distributed storage and workloads that require large-scale data access.

Examples include Apache Cassandra and Apache HBase.

### Important Concepts in Cassandra

| Concept | Meaning |
|---|---|
| Table | Collection of rows |
| Partition Key | Determines the partition associated with a row |
| Clustering Column | Organizes rows within a partition |
| Partition | Group of rows sharing a partition key |
| Primary Key | Consists of the partition key and optional clustering columns |

### Example: Student Marks by Student

| student_id | subject | marks |
|---|---|---|
| 101 | DBMS | 92 |
| 101 | Python | 95 |
| 102 | DBMS | 85 |

The student_id can be used as the partition key.

The subject can be used as a clustering column.

```mermaid
flowchart TD
    A[("Student Marks Table")]

    A --> B["Partition: Student 101"]
    A --> C["Partition: Student 102"]

    B --> D["DBMS: 92"]
    B --> E["Python: 95"]

    C --> F["DBMS: 85"]

    classDef table fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef partition fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef row fill:#334155,color:#ffffff,stroke:#64748b

    class A table
    class B,C partition
    class D,E,F row
```

### Cassandra CQL Example

```sql
CREATE TABLE student_marks (
    student_id INT,
    subject TEXT,
    marks INT,
    PRIMARY KEY (student_id, subject)
);
```

Insert records.

```sql
INSERT INTO student_marks
(student_id, subject, marks)
VALUES (101, 'DBMS', 92);

INSERT INTO student_marks
(student_id, subject, marks)
VALUES (101, 'Python', 95);
```

Retrieve marks for one student.

```sql
SELECT subject, marks
FROM student_marks
WHERE student_id = 101
ORDER BY subject ASC;
```

### Expected Output

| subject | marks |
|---|---|
| DBMS | 92 |
| Python | 95 |

### Query-Driven Design

Cassandra database schemas are commonly designed around the queries that applications need to execute.

The partition key and clustering columns are important for efficient retrieval.

A table designed for retrieving marks by student may not be appropriate for retrieving every student by subject.

A separate query-oriented table may be required.

### Advantages

- Suitable for large distributed workloads.
- Supports partition-oriented data access.
- Can support high write throughput.
- Useful for predictable query patterns.

### Limitations

- Requires careful partition design.
- Flexible ad hoc querying may be limited.
- Data duplication may be introduced to support different queries.
- Cassandra does not support general relational joins.

### Real-World Applications

- IoT sensor data.
- Application event storage.
- Large-scale messaging data.
- Time-series workloads.
- High-volume operational data.

### Database Examples

- Apache Cassandra
- Apache HBase

**Important:** A wide-column database is not the same as a column-oriented analytical database.

Wide-column models emphasize key-based organization and distributed data access.

Column-oriented analytical databases emphasize storing and processing column values efficiently for analytical workloads.

Also, Cassandra CQL tables have declared columns and types. Wide-column databases should not universally be described as having no schema.

---

## 18. Comparison of Different Data Models

| Model | Main Structure | Relationship Representation | Suitable Workloads |
|---|---|---|---|
| Hierarchical | Tree | Parent-child links | Hierarchical records |
| Network | Linked records | Owner-member sets | Complex legacy record relationships |
| Relational | Relations | Keys and relational operations | Structured transactional data |
| ER | Entities and relationships | Conceptual associations | Database design |
| Object-Oriented | Objects | Object references | Complex application objects |
| Object-Relational | Extended relations | Keys and extended types | Relational data with richer types |
| Semi-Structured | Flexible nested structures | Nesting and references | Heterogeneous information |
| Key-Value | Key-value associations | Usually application-defined | Caching and key-based retrieval |
| Document | Documents | Embedding and references | Application-oriented records |
| Graph | Nodes and relationships | Explicit graph relationships | Connected data and traversal |
| Wide-Column | Partitioned rows and columns | Query-oriented organization | Distributed operational workloads |

### Advantages and Limitations

| Model | Major Advantage | Major Limitation |
|---|---|---|
| Hierarchical | Natural tree representation | Difficult complex associations |
| Network | Flexible record connections | Complex navigation |
| Relational | Flexible queries and integrity | Complex structures may require joins or mapping |
| ER | Clear conceptual design | Requires implementation mapping |
| Object-Oriented | Natural object representation | Smaller ecosystem |
| Object-Relational | Relational capabilities with richer types | Vendor-specific extensions |
| Semi-Structured | Flexible representation | Validation complexity |
| Key-Value | Simple key-based access | Limited relationship querying |
| Document | Nested application-oriented records | Potential duplication |
| Graph | Relationship traversal | Requires graph-specific design |
| Wide-Column | Distributed partition-based access | Query-driven design constraints |

---

### 18.1 Relational vs Document Model

| Feature | Relational Model | Document Model |
|---|---|---|
| Structure | Relations or tables | Documents |
| Record | Row or tuple | Document |
| Attributes | Columns | Fields |
| Schema | Typically explicitly defined | Often flexible, with optional validation |
| Relationships | Keys and joins | Embedding and references |
| Nested Data | Supported through product-specific types or related tables | Commonly represented directly |
| Normalization | Common design technique | Embedding and denormalization are common options |
| Query Language | Commonly SQL | Product-specific interfaces |
| Transactions | Supported by transactional RDBMSs | Product-dependent |
| Example | MySQL | MongoDB |

### Representation Comparison

```mermaid
flowchart TD
    A["Student Information"]

    A --> B["Relational Approach"]
    A --> C["Document Approach"]

    B --> D["Students Table"]
    B --> E["Skills Table"]
    B --> F["Student Skills Table"]

    C --> G["Student Document"]
    G --> H["Student Fields"]
    G --> I["Embedded Skills Array"]
```

**Important:** Relational databases can support JSON and nested data types.

Document databases can support validation, references, transactions, and join-like operations depending on the product.

The distinction concerns their primary modeling approach, not an absolute separation of capabilities.

---

### 18.2 Network Model vs Graph Model

| Feature | Network Model | Graph Model |
|---|---|---|
| Main Concepts | Records and sets | Nodes and relationships |
| Historical Context | Traditional navigational databases | Modern graph-oriented systems |
| Relationships | Owner-member structures | Explicit graph relationships |
| Access | Often predefined navigation | Graph patterns and traversals |
| Example | IDMS | Neo4j |

---

### 18.3 Key-Value vs Document Model

| Feature | Key-Value | Document |
|---|---|---|
| Primary Structure | Key associated with value | Structured document |
| Access | Primarily by key | By identifiers and document fields |
| Value Structure | Depends on database product | Explicit document fields and nesting |
| Query Flexibility | Often key-oriented | Field-oriented querying |
| Example | Redis | MongoDB |

---

## 19. Real-World Applications of Data Models

| Application | Suitable Model | Reason |
|---|---|---|
| Banking Transactions | Relational | Constraints and reliable transactions |
| Student Management | Relational | Structured academic relationships |
| Database Requirement Analysis | ER | Conceptual representation |
| Organizational Hierarchy | Hierarchical | Parent-child structure |
| Legacy Record Systems | Network | Navigational record associations |
| Engineering Objects | Object-Oriented | Complex object representation |
| Geographic Information | Object-Relational | Extended data types |
| API Data Exchange | Semi-Structured | Flexible JSON or XML representation |
| Session Management | Key-Value | Key-based retrieval |
| Product Catalog | Document | Flexible product attributes |
| Social Connections | Graph | Relationship traversal |
| Fraud Detection | Graph | Connected transaction patterns |
| IoT Event Storage | Wide-Column | Distributed partitioned access |

These are common use cases, not mandatory model choices.

A single application may use multiple storage systems.

### Example: E-Commerce Application

```mermaid
flowchart TD
    A["E-Commerce Platform"]

    A --> B["Orders and Payments"]
    A --> C["Product Catalog"]
    A --> D["User Sessions"]
    A --> E["Recommendations"]
    A --> F["Application Events"]

    B --> G[("Relational Database")]
    C --> H[("Document Database")]
    D --> I[("Key-Value Database")]
    E --> J[("Graph Database")]
    F --> K[("Wide-Column Database")]

    classDef application fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef service fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A application
    class B,C,D,E,F service
    class G,H,I,J,K storage
```

Using multiple storage technologies according to application requirements is commonly called polyglot persistence.

However, introducing multiple databases also increases operational complexity.

---

## 20. Choosing an Appropriate Data Model

The selection of a data model depends on application requirements.

### Important Factors

- Structure of information.
- Relationship complexity.
- Query patterns.
- Update frequency.
- Integrity requirements.
- Transaction requirements.
- Expected data volume.
- Scalability requirements.
- Operational complexity.
- Available development expertise.

```mermaid
flowchart TD
    A["Analyze Application Requirements"]

    A --> B{"Strong Relational Structure?"}
    B -->|"Yes"| C["Consider Relational Model"]

    B -->|"No"| D{"Relationship Traversal Is Central?"}
    D -->|"Yes"| E["Consider Graph Model"]

    D -->|"No"| F{"Nested Application Records?"}
    F -->|"Yes"| G["Consider Document Model"]

    F -->|"No"| H{"Primarily Key-Based Access?"}
    H -->|"Yes"| I["Consider Key-Value Model"]

    H -->|"No"| J{"Large Partition-Oriented Workload?"}
    J -->|"Yes"| K["Consider Wide-Column Model"]

    J -->|"No"| L["Evaluate Other Models"]

    C --> M["Validate Requirements and Tradeoffs"]
    E --> M
    G --> M
    I --> M
    K --> M
    L --> M

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef decision fill:#b45309,color:#ffffff,stroke:#d97706
    classDef model fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A,M main
    class B,D,F,H,J decision
    class C,E,G,I,K,L model
```

This flowchart provides introductory guidance.

Real database selection requires evaluating product capabilities, performance, reliability, and maintenance requirements.

---

## 21. Practical Implementation

### Objective

Represent the same student information using:

1. Relational tables.
2. A hierarchical structure.
3. JSON documents.

The purpose is to understand how different models represent the same real-world information.

### Sample Data

| student_id | name | department | marks |
|---|---|---|---|
| 101 | Meenakshi | AIML | 92 |
| 102 | Asha | CSE | 85 |
| 103 | Riya | AIML | 88 |

### Suggested Folder Structure

```text
practicals/
└── 02-Data-Models/
    ├── relational_model.sql
    ├── hierarchical_model.py
    ├── document_model.json
    ├── read_documents.py
    └── observations.md
```

---

### 21.1 Practical 1 — Relational Representation

#### File: relational_model.sql

The following SQL is intended for a fresh SQLite practice database.

```sql
PRAGMA foreign_keys = ON;


-- Create the departments table.

CREATE TABLE departments (
    department_id INTEGER PRIMARY KEY,
    department_name TEXT NOT NULL UNIQUE
);


-- Create the students table.

CREATE TABLE students (
    student_id INTEGER PRIMARY KEY,

    name TEXT NOT NULL,

    department_id INTEGER NOT NULL,

    marks INTEGER NOT NULL
        CHECK (
            typeof(marks) = 'integer'
            AND marks BETWEEN 0 AND 100
        ),

    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);


-- Insert departments.

INSERT INTO departments
(department_id, department_name)
VALUES
    (1, 'AIML'),
    (2, 'CSE');


-- Insert students.

INSERT INTO students
(student_id, name, department_id, marks)
VALUES
    (101, 'Meenakshi', 1, 92),
    (102, 'Asha', 2, 85),
    (103, 'Riya', 1, 88);


-- Display all students.

SELECT
    s.student_id,
    s.name,
    d.department_name,
    s.marks
FROM students AS s
JOIN departments AS d
    ON s.department_id = d.department_id
ORDER BY s.student_id;


-- Retrieve AIML students.

SELECT
    s.student_id,
    s.name,
    s.marks
FROM students AS s
JOIN departments AS d
    ON s.department_id = d.department_id
WHERE d.department_name = 'AIML'
ORDER BY s.student_id;
```

### Expected Output: All Students

| student_id | name | department_name | marks |
|---|---|---|---|
| 101 | Meenakshi | AIML | 92 |
| 102 | Asha | CSE | 85 |
| 103 | Riya | AIML | 88 |

### Expected Output: AIML Students

| student_id | name | marks |
|---|---|---|
| 101 | Meenakshi | 92 |
| 103 | Riya | 88 |

### Observations

- Information is organized into related tables.
- Department names are stored separately.
- Student records reference department identifiers.
- Constraints can reject invalid information.
- SQL queries can combine related records.

**Note:** SQLite foreign key enforcement must be enabled for the connection using PRAGMA foreign_keys = ON.

Detailed SQL joins and foreign keys will be studied in later modules.

---

### 21.2 Practical 2 — Hierarchical Representation

#### Hierarchical Structure

```mermaid
flowchart TD
    A["University"]

    A --> B["AIML"]
    A --> C["CSE"]

    B --> D["101: Meenakshi"]
    B --> E["103: Riya"]

    C --> F["102: Asha"]

    D --> G["Marks: 92"]
    E --> H["Marks: 88"]
    F --> I["Marks: 85"]
```

#### File: hierarchical_model.py

```python
university = {
    "departments": {
        "AIML": [
            {
                "student_id": 101,
                "name": "Meenakshi",
                "marks": 92
            },
            {
                "student_id": 103,
                "name": "Riya",
                "marks": 88
            }
        ],
        "CSE": [
            {
                "student_id": 102,
                "name": "Asha",
                "marks": 85
            }
        ]
    }
}


# Display all students department-wise.

for department, students in university[
    "departments"
].items():

    print(f"\nDepartment: {department}")

    for student in students:

        print(
            student["student_id"],
            student["name"],
            student["marks"]
        )


# Retrieve AIML students.

print("\nAIML Students:")

for student in university["departments"]["AIML"]:

    print(
        student["student_id"],
        student["name"],
        student["marks"]
    )
```

### Expected Output

```text
Department: AIML
101 Meenakshi 92
103 Riya 88

Department: CSE
102 Asha 85

AIML Students:
101 Meenakshi 92
103 Riya 88
```

### Observations

- Information is organized as a hierarchy.
- Departments contain student records.
- Department-specific retrieval follows a known path.
- Retrieving students across all departments requires traversing the structure.

**Important:** This Python dictionary demonstrates hierarchical data organization. It is not an implementation of a hierarchical DBMS.

---

### 21.3 Practical 3 — Document Representation

#### File: document_model.json

```json
[
    {
        "student_id": 101,
        "name": "Meenakshi",
        "department": "AIML",
        "marks": 92
    },
    {
        "student_id": 102,
        "name": "Asha",
        "department": "CSE",
        "marks": 85
    },
    {
        "student_id": 103,
        "name": "Riya",
        "department": "AIML",
        "marks": 88
    }
]
```

#### File: read_documents.py

```python
import json
from pathlib import Path


FILE_NAME = Path(__file__).with_name(
    "document_model.json"
)


with open(
    FILE_NAME,
    "r",
    encoding="utf-8"
) as file:

    students = json.load(file)


print("All Students:")

for student in students:

    print(
        student["student_id"],
        student["name"],
        student["department"],
        student["marks"]
    )


print("\nAIML Students:")

for student in students:

    if student["department"] == "AIML":

        print(
            student["student_id"],
            student["name"],
            student["marks"]
        )
```

### Expected Output

```text
All Students:
101 Meenakshi AIML 92
102 Asha CSE 85
103 Riya AIML 88

AIML Students:
101 Meenakshi 92
103 Riya 88
```

### Observations

- Each student is represented as a document-like object.
- Field names describe stored values.
- Additional fields can be represented when required.
- Department names are repeated in this design.
- Python performs filtering when the JSON data is stored in a plain file.

**Important:** A JSON file illustrates document-style representation but does not provide the query engine, indexes, validation, or transaction mechanisms of a document DBMS.

---

### 21.4 Practical Comparison

```mermaid
flowchart TD
    A["Same Student Information"]

    A --> B["Relational Representation"]
    A --> C["Hierarchical Representation"]
    A --> D["Document Representation"]

    B --> E["Students and Departments Tables"]
    C --> F["University Tree"]
    D --> G["JSON Student Documents"]

    E --> H["SQL Queries"]
    F --> I["Tree Navigation"]
    G --> J["Document Field Processing"]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef model fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef structure fill:#334155,color:#ffffff,stroke:#64748b
    classDef access fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A main
    class B,C,D model
    class E,F,G structure
    class H,I,J access
```

| Feature | Relational Practical | Hierarchical Practical | Document Practical |
|---|---|---|---|
| Representation | Related tables | Nested tree | JSON objects |
| Technology | SQLite | Python dictionary | JSON file |
| Data Access | SQL | Python traversal | Python filtering |
| Department Information | Separate table | Parent structure | Repeated document field |
| Constraints | Database-defined | Application-defined | Application-defined |
| Relationship Representation | Foreign keys | Parent-child nesting | Fields and potential references |
| Additional Fields | May require schema changes | Dictionary modification | JSON object modification |

### Practical Conclusion

The same real-world information can be represented using different data models.

The appropriate representation depends on the structure of the information, required operations, relationships, and integrity requirements.

This experiment compares representations and basic operations.

It does not benchmark the performance of complete relational, hierarchical, and document database systems.

---

## 22. Applications of Data Models in AI/ML

AI/ML applications often use multiple data representations and storage systems.

### 22.1 Relational Model

Common uses:

- Structured training data.
- User information.
- Dataset metadata.
- Experiment metadata.
- Business and transactional information.

### 22.2 Document Model

Common uses:

- Flexible dataset metadata.
- Model configuration records.
- User profiles.
- Application-generated structured records.

### 22.3 Graph Model

Common uses:

- Knowledge graphs.
- Relationship-based recommendations.
- Fraud detection.
- Graph-based information retrieval.
- Graph machine learning applications.

### 22.4 Key-Value Model

Common uses:

- Feature retrieval.
- Caching model responses.
- Session management.
- Frequently accessed application values.

### 22.5 Wide-Column Model

Common uses:

- High-volume event data.
- IoT sensor readings.
- Time-series observations.
- Large-scale operational records.

### 22.6 Vector-Based Data Representation

Modern AI applications frequently represent information as numerical vectors called embeddings.

These vectors may be stored and searched using vector databases, vector indexes, or existing database systems with vector-search capabilities.

Common applications include:

- Semantic search.
- Retrieval-Augmented Generation (RAG).
- Image similarity search.
- Recommendation systems.

Vector search is a specialized capability and can coexist with relational, document, or other database models.

### AI/ML Storage Architecture

```mermaid
flowchart TD
    A["AI/ML Application"]

    A --> B["Structured Records"]
    A --> C["Flexible Metadata"]
    A --> D["Connected Information"]
    A --> E["Cached Features"]
    A --> F["Embeddings"]
    A --> G["Images and Model Artifacts"]

    B --> H[("Relational Database")]
    C --> I[("Document Database")]
    D --> J[("Graph Database")]
    E --> K[("Key-Value Store")]
    F --> L[("Vector Search System")]
    G --> M[("File or Object Storage")]

    classDef main fill:#1e3a8a,color:#ffffff,stroke:#2563eb
    classDef data fill:#7c3aed,color:#ffffff,stroke:#8b5cf6
    classDef storage fill:#0f766e,color:#ffffff,stroke:#14b8a6

    class A main
    class B,C,D,E,F,G data
    class H,I,J,K,L,M storage
```

### Example: Plant Disease Classification System

| Information | Possible Storage Approach |
|---|---|
| Leaf Images | File or object storage |
| Disease Categories | Relational database |
| Image Labels | Relational database |
| Flexible Image Metadata | Document representation |
| Image Embeddings | Vector index or database |
| Frequently Used Predictions | Key-value cache |
| Prediction Logs | Logging system or suitable database |

A small application may not need all these storage technologies.

The choice should be based on actual requirements rather than the number of technologies available.

---

## 23. Quick Revision Notes

| Term | Meaning |
|---|---|
| Data Model | Framework for describing data structure, operations, and constraints |
| Data Structure | Organization of information |
| Data Operations | Retrieval and modification of information |
| Data Constraints | Restrictions on valid information |
| Conceptual Model | High-level representation of real-world information |
| Logical Model | Representation using implementable data structures |
| Physical Model | Storage-level representation |
| Schema | Description of a particular database |
| Instance | Actual database state at a particular time |
| Hierarchical Model | Tree-based record organization |
| Network Model | Interconnected records and relationship sets |
| Relational Model | Representation using relations |
| Relation | Set of tuples |
| Tuple | Record in a relation |
| Attribute | Named property |
| Domain | Permitted values for an attribute |
| Degree | Number of attributes |
| Cardinality of Relation | Number of tuples |
| ER Model | Conceptual entity-relationship representation |
| Object-Oriented Model | Representation using objects |
| Object-Relational Model | Relational model with extended features |
| Semi-Structured Model | Flexible and potentially nested information |
| Key-Value Model | Association between keys and values |
| Document Model | Representation using structured documents |
| Graph Model | Representation using connected entities |
| Wide-Column Model | Partition-oriented row and column organization |
| Partition Key | Key used to determine data partition |
| Polyglot Persistence | Use of multiple storage technologies |

### Key Takeaways

- A data model describes more than the storage format.
- Data structure, operations, and constraints are fundamental modeling concepts.
- Conceptual, logical, and physical models describe different abstraction levels.
- A schema describes a particular database.
- A database instance represents its current information.
- Hierarchical models use tree-shaped relationships.
- Network models support interconnected record structures.
- Relational models represent information using relations.
- ER models support conceptual database design.
- Object-oriented models represent persistent objects.
- Object-relational systems extend relational capabilities.
- Semi-structured data may have flexible and nested structures.
- JSON is a representation format, not a DBMS.
- NoSQL is an umbrella term for several database model families.
- Graph databases emphasize connected information.
- Wide-column databases emphasize partition-oriented access.
- No single model is best for every application.

---

## 24. Interview Questions and Answers

### Q1. What is a data model?

A data model provides concepts for describing how database information is organized, manipulated, and restricted.

### Q2. What are the components of a data model?

The fundamental components are data structure, data operations, and data constraints.

### Q3. Why do we need data models?

Data models help organize information, represent relationships, define integrity rules, support abstraction, and guide database design.

### Q4. What are the major categories of data models?

Based on abstraction, the major categories are conceptual, logical or representational, and physical data models.

### Q5. What is the difference between conceptual and logical models?

A conceptual model describes real-world information and business relationships.

A logical model describes information using structures that can be implemented by database systems.

### Q6. What is a physical data model?

A physical data model describes storage-level information such as record formats, file organization, and access paths.

### Q7. What is the difference between a data model and a schema?

A data model provides general modeling concepts.

A schema describes a particular database using those concepts.

### Q8. What is a database instance?

A database instance represents the actual information stored in a database at a particular moment.

### Q9. What is the hierarchical model?

The hierarchical model organizes records in a tree using parent-child relationships.

### Q10. What is the network model?

The network model represents records through interconnected relationship structures, allowing records to participate in multiple relationship sets.

### Q11. What is the difference between hierarchical and network models?

A basic hierarchical model gives each non-root record one parent.

The network model allows records to participate in multiple owner-member relationships.

### Q12. Who introduced the relational model?

Edgar F. Codd introduced the relational model in 1970.

### Q13. What is the relational model?

The relational model represents information using relations consisting of tuples and attributes.

### Q14. Why is the relational model widely used?

It provides a well-understood mathematical foundation, flexible querying, integrity mechanisms, and mature database implementations.

### Q15. What is the difference between a tuple and an attribute?

A tuple represents a record.

An attribute represents a named property of a relation.

### Q16. What is the degree of a relation?

The degree is the number of attributes in a relation.

### Q17. What is the cardinality of a relation?

The cardinality is the number of tuples in a relation.

### Q18. What is the ER model?

The ER model is a conceptual approach that describes information using entities, attributes, and relationships.

### Q19. Is the ER model a database management system?

No. It is primarily a conceptual modeling approach used during database design.

### Q20. What is the object-oriented data model?

It represents information using persistent objects and concepts such as object identity, classes, and inheritance.

### Q21. What is the object-relational model?

It extends relational database capabilities with richer data types and related features.

### Q22. What is semi-structured data?

Semi-structured data is information that may contain flexible fields and nested structures without requiring every record to have an identical structure.

### Q23. Is JSON a database?

No. JSON is a data representation and interchange format.

### Q24. What is the key-value model?

The key-value model associates unique keys with values and supports key-based access.

### Q25. What is the document model?

The document model represents information using structured documents that may contain fields, arrays, and nested documents.

### Q26. What is the difference between relational and document models?

Relational models primarily organize information using relations.

Document models primarily organize information using documents, often with nested structures.

### Q27. Are document databases completely schema-free?

No. Document databases may support flexible schemas and explicit validation rules.

### Q28. What is the graph model?

The graph model represents connected information using graph structures such as nodes and relationships.

### Q29. Are network databases and graph databases identical?

No. They differ in their modeling abstractions, query approaches, and implementation mechanisms.

### Q30. What is the wide-column model?

It is a database model commonly associated with key-based partitioning, rows, columns, and distributed data access.

### Q31. What is a partition key in Cassandra?

A partition key determines the partition associated with a row and is important for distributing and retrieving data.

### Q32. Are wide-column and column-oriented databases identical?

No. Wide-column databases emphasize key-based partitioned access, while column-oriented analytical databases emphasize column-based storage and analytical processing.

### Q33. Does NoSQL mean that a database cannot support transactions?

No. Transaction support varies between database systems.

### Q34. What is polyglot persistence?

Polyglot persistence means using different storage technologies according to different application requirements.

### Q35. Which data model is best?

There is no universally best model.

The appropriate model depends on data structure, relationships, query patterns, integrity requirements, scalability, and operational constraints.

---


## 25. References

### Primary Textbooks

#### Database System Concepts — Seventh Edition

Authors:

- Abraham Silberschatz
- Henry F. Korth
- S. Sudarshan

Recommended sections:

- Chapter 1 — Introduction.
- Chapter 2 — Introduction to the Relational Model.
- Chapter 6 — Database Design Using the ER Model.

Resources:

- [Official Book Website](https://www.db-book.com/)
- [Official Chapter Slides](https://www.db-book.com/slides-dir/)

#### Fundamentals of Database Systems — Seventh Edition

Authors:

- Ramez Elmasri
- Shamkant B. Navathe

Recommended sections:

- Chapter 2 — Database System Concepts and Architecture.
- Chapter 3 — Data Modeling Using the Entity-Relationship Model.
- Chapter 5 — The Relational Data Model and Relational Database Constraints.
- Chapters covering object and object-relational databases.

Resources:

- [Chapter 2 Lecture Slides — Purdue University](https://www.cs.purdue.edu/homes/bb/cs448_Fall2017/lpdf/Chapter02.pdf)

### Foundational Research Papers

- Edgar F. Codd (1970).
  A Relational Model of Data for Large Shared Data Banks.
  [DOI](https://doi.org/10.1145/362384.362685)

- Peter P. Chen (1976).
  The Entity-Relationship Model — Toward a Unified View of Data.
  [DOI](https://doi.org/10.1145/320434.320440)

### Hierarchical Model

- [IBM IMS Documentation](https://www.ibm.com/docs/en/ims)

### Relational and Object-Relational Models

- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/current/)
- [PostgreSQL Composite Types](https://www.postgresql.org/docs/current/rowtypes.html)
- [PostgreSQL Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL Indexes](https://www.postgresql.org/docs/current/indexes.html)

### Object-Oriented Model

- [ObjectDB Documentation](https://www.objectdb.com/)

### Semi-Structured Data

- [JSON Specification — RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)
- [Python JSON Module](https://docs.python.org/3/library/json.html)

### Key-Value Model

- [Redis Data Types](https://redis.io/docs/latest/develop/data-types/)

### Document Model

- [MongoDB Data Modeling](https://www.mongodb.com/docs/manual/data-modeling/)
- [MongoDB Embedded Data](https://www.mongodb.com/docs/manual/data-modeling/embedding/)
- [MongoDB Reference Data](https://www.mongodb.com/docs/manual/data-modeling/referencing/)

### Graph Model

- [Neo4j Getting Started](https://neo4j.com/docs/getting-started/)
- [Neo4j Cypher Manual](https://neo4j.com/docs/cypher-manual/current/)

### Wide-Column Model

- [Apache Cassandra Documentation](https://cassandra.apache.org/doc/stable/)
- [Cassandra Data Modeling](https://cassandra.apache.org/doc/stable/cassandra/developing/data-modeling/intro.html)
- [Cassandra Data Definition](https://cassandra.apache.org/doc/stable/cassandra/developing/cql/ddl.html)

### Practical Implementation

- [SQLite CREATE TABLE](https://www.sqlite.org/lang_createtable.html)
- [SQLite Foreign Keys](https://www.sqlite.org/foreignkeys.html)
- [Python JSON Documentation](https://docs.python.org/3/library/json.html)
- [Python Data Structures](https://docs.python.org/3/tutorial/datastructures.html)

### Mermaid Documentation

- [Flowchart Documentation](https://mermaid.js.org/syntax/flowchart.html)
- [Entity Relationship Diagram Documentation](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
- [Class Diagram Documentation](https://mermaid.js.org/syntax/classDiagram.html)

### Content Attribution

The theoretical foundation follows standard database concepts described in Database System Concepts and Fundamentals of Database Systems.

Database-specific examples are based on the concepts and interfaces documented by the respective database projects.

The student examples, comparison tables, practical exercises, interview questions, and Mermaid diagrams are original educational illustrations.

The AI/ML section provides additional application-oriented context.
