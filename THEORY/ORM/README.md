# SQLAlchemy ORM – Student Management System

## Aim
To understand and implement Object Relational Mapping (ORM) using SQLAlchemy in Python, including database connection, model creation, relationships, and CRUD operations.

## Technologies Used
- Python
- SQLAlchemy
- SQLite

## 1. Introduction to ORM

ORM stands for **Object Relational Mapping**. It allows developers to interact with relational databases using Python classes and objects instead of writing SQL queries manually.

SQLAlchemy ORM maps Python classes to database tables and Python objects to table records.

## 2. Database Connection

The database connection is established using `create_engine()`.

```python
engine = create_engine("sqlite:///students.db")
```

Here, SQLite is used as the database, and `students.db` is the database file.

## 3. Creating Base Class

```python
from sqlalchemy.orm import declarative_base

Base = declarative_base()
```

`Base` acts as the parent class for all ORM models. Models inherit from Base so SQLAlchemy can register and manage them.

## 4. Session Creation

```python
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(bind=engine)
session = Session()
```

A Session is used to interact with the database. It manages database operations such as inserting, retrieving, updating, and deleting records.

## 5. Creating ORM Models

The following models represent database tables:

### Department
Represents the departments table.

- id – Primary Key
- name – Department name (unique and not null)
- students – Relationship with Student
- courses – Relationship with Course

### Student
Represents the students table.

- id – Primary Key
- name – Student name
- email – Unique email address
- branch – Student branch
- enrollment_date – Enrollment date
- department_id – Foreign Key referencing departments.id

### Course
Represents the courses table.

- id – Primary Key
- title – Course title
- credits – Course credits
- department_id – Foreign Key referencing departments.id

### Enrollment
Represents the enrollments table.

- student_id – Foreign Key referencing students.id
- course_id – Foreign Key referencing courses.id
- semester – Semester information
- grade – Student grade

The Enrollment model uses a composite primary key consisting of `student_id` and `course_id`.

## 6. Relationships Using back_populates

SQLAlchemy provides the `relationship()` function to define relationships between ORM models.

`back_populates` creates a bidirectional relationship between two models.

Examples:

- `Department.students` and `Student.department`
- `Department.courses` and `Course.department`
- `Student.enrollments` and `Enrollment.student`
- `Course.enrollments` and `Enrollment.course`

These relationships allow objects to access their associated objects directly.

## 7. Creating Database Tables

```python
Base.metadata.create_all(engine)
```

This command creates all tables registered with Base in the connected database if they do not already exist.

Tables created:
- departments
- students
- courses
- enrollments

## 8. CRUD Operations

CRUD stands for Create, Read, Update, and Delete.

### A. Create – Insert Records

```python
new_student = Student(
    name="Khushi",
    email="khushi@gmail.com",
    branch="CSE"
)

session.add(new_student)
session.commit()
```

- `Student()` creates a Python object.
- `session.add()` adds the object to the session.
- `session.commit()` saves the transaction to the database.

### B. Read – Retrieve Records

Retrieve all students:

```python
students = session.query(Student).all()

for student in students:
    print(student.name, student.email)
```

Retrieve a particular student:

```python
student = session.query(Student).filter_by(
    email="khushi@gmail.com"
).first()
```

Important methods:

- `query()` – Starts a database query.
- `filter_by()` – Filters records using conditions.
- `all()` – Returns all matching records as a list.
- `first()` – Returns the first matching record or None if no record exists.

### C. Update – Modify Records

```python
student = session.query(Student).filter_by(
    email="khushi@gmail.com"
).first()

if student:
    student.branch = "ECE"
    session.commit()
```

The student's branch is updated and saved using `commit()`.

### D. Delete – Remove Records

```python
student = session.query(Student).filter_by(
    email="khushi@gmail.com"
).first()

if student:
    session.delete(student)
    session.commit()
```

`session.delete()` marks the object for deletion, and `commit()` applies the change to the database.

## 9. Exception Handling

Try-except blocks are used to handle database errors.

```python
try:
    new_student = Student(
        name="Khushi",
        email="khushi@gmail.com",
        branch="CSE"
    )

    session.add(new_student)
    session.commit()

except Exception as e:
    session.rollback()
    print("Error:", e)
```

- `try` – Contains the code that may generate an exception.
- `except` – Handles the exception.
- `rollback()` – Rolls back the failed transaction.

## 10. Important ORM Concepts

| Concept | Description |
|---|---|
| ORM | Maps Python objects to database tables |
| Base | Parent class for ORM models |
| Model | Python class representing a database table |
| Engine | Manages database connectivity |
| Session | Manages database operations |
| Relationship | Defines associations between models |
| ForeignKey | Connects related database tables |
| back_populates | Creates bidirectional relationships |
| add() | Adds an object to the session |
| commit() | Saves the transaction |
| query() | Retrieves database records |
| filter_by() | Filters records |
| all() | Returns all matching records |
| first() | Returns the first matching record |
| delete() | Marks an object for deletion |
| rollback() | Reverts a failed transaction |

## 11. Output

After executing the Python file:

- SQLite database file `students.db` is created.
- Four database tables are created.
- ORM models are mapped to their respective tables.
- CRUD operations can be performed using SQLAlchemy sessions.

## Conclusion

In this experiment, SQLAlchemy ORM was implemented using Python and SQLite. Database models, relationships using `back_populates`, session management, and CRUD operations were explored. The experiment demonstrated how ORM simplifies database interaction by allowing developers to work with Python classes and objects instead of writing raw SQL queries for every operation.
