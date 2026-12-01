# Backend Development Portfolio — Khushi Mehta

A student portfolio and coursework index for my B.Tech Computer Science and Engineering Backend Development work. The site is built with **HTML5, CSS3 and vanilla JavaScript** and is designed for GitHub Pages.

🌐 **Live portfolio:** https://khushimehta-km.github.io/BackendDevelopment/

📦 **Repository:** https://github.com/Khushimehta-km/BackendDevelopment

## About

This repository documents practical learning across server-side development, JavaScript, Python frameworks, databases, data validation, ORM, automated testing and Docker. The portfolio links to existing coursework files and folders; backend applications are presented as source code rather than falsely advertised as hosted live demos.

## Repository Structure

```text
BackendDevelopment/
├── index.html                 # Responsive portfolio website
├── .nojekyll                  # Serve static content without Jekyll/Liquid processing
├── README.md                  # Repository overview and navigation
├── ASSIGNMENT 1/               # My Notes (Node.js, Express, EJS, MongoDB)
├── ASSIGNMENT 2/               # PostgreSQL JSONB assignment
├── ASSIGNMENT 3/               # Group presentation (PPTX)
├── DOCKER HANDSON/             # Java application containerization practical
├── LAB/                        # Laboratory experiments
│   ├── Exp1/                   # Unresolved legacy submodule reference (documented)
│   ├── Exp5/                   # JavaScript arrays, objects and functions
│   ├── Exp7&8/                 # HTML/JavaScript experiment file
│   ├── Exp12A/                 # Node.js and Express practical
│   ├── Exp12B/                 # Cookies and sessions
│   ├── Exp13A/                 # Mongoose / MongoDB
│   ├── Exp15A/                 # Django To-Do application
│   └── Exp15B_Django_Todo/     # Django To-Do application
└── THEORY/                     # Theory tasks, notes and assignments
    ├── ORM/                    # SQLAlchemy ORM notes and models
    ├── DataModelValidation/    # Mongoose validation
    ├── LEC-44,45/              # Pytest and GitHub Actions CI
    ├── Task/ and Task1–Task6/  # Practical theory tasks
    └── ASSIGNMENT 2/           # PostgreSQL JSONB theory material
```

> The LAB/Exp1 entry was stored as a Git submodule pointer without a corresponding `.gitmodules` URL. Its original contents cannot be retrieved from this repository. The pointer SHA is retained in `LAB/Exp1/README.md` for reference; restore the original source if its remote repository is available.

## Daily Log

The portfolio's **Daily Log** section summarizes topics documented by the coursework:

- JavaScript arrays, objects, functions and Node.js execution.
- Express applications, EJS views, cookies and sessions.
- MongoDB and Mongoose-backed data models.
- Django To-Do application structure and CRUD concepts.
- PostgreSQL JSONB operators and GIN indexing.
- SQLAlchemy ORM and automated testing with Pytest/GitHub Actions.

Entries are topic-based because the repository does not contain a dated daily journal. Add dated entries as new work is completed.

## Lab Experiments

| Experiment | Work | Repository |
|---|---|---|
| Exp1 | Legacy submodule reference; original content unavailable | [Open folder](LAB/Exp1/) |
| Exp5 | JavaScript arrays, objects, functions and library utility | [README](LAB/Exp5/README.md) |
| Exp7&8 | HTML/JavaScript experiment file | [experiment.html](LAB/Exp7%268/experiment.html) |
| Exp12A | Node.js / Express and EJS views | [Folder](LAB/Exp12A/) |
| Exp12B | Cookies and sessions | [Folder](LAB/Exp12B/) |
| Exp13A | Mongoose / MongoDB | [Folder](LAB/Exp13A/) |
| Exp15A | Django To-Do application | [Folder](LAB/Exp15A/) |
| Exp15B | Django To-Do application | [Folder](LAB/Exp15B_Django_Todo/) |

## Theory Assignments & Tasks

- [SQLAlchemy ORM](THEORY/ORM/README.md)
- [Data Model Validation with Mongoose](THEORY/DataModelValidation/README.md)
- [Pytest and GitHub Actions](THEORY/LEC-44,45/README.md)
- [Theory Task 1](THEORY/Task1/)
- [Theory Task 2](THEORY/Task2/)
- [Theory Task 3](THEORY/Task3/)
- [Theory Task 4](THEORY/Task4/)
- [Theory Task 5](THEORY/Task5/)
- [Theory Task 6](THEORY/Task6/)
- [PostgreSQL JSONB theory material](THEORY/ASSIGNMENT%202/)

## Assignments

### Assignment 1 — My Notes
A notes management application using Node.js, Express.js, EJS and MongoDB. It supports creating, viewing and deleting notes.
- [Assignment folder](ASSIGNMENT%201/)
- [Documentation](ASSIGNMENT%201/README.md)

### Assignment 2 — PostgreSQL JSONB
Explores PostgreSQL as a relational and document-oriented database using JSONB, operators, GIN indexing and query analysis.
- [Assignment folder](ASSIGNMENT%202/)
- [Assignment report](ASSIGNMENT%202/Assignment%202%20PostgreSQL%20JSONB.md)

### Assignment 3 — Group Presentation
- [PowerPoint presentation](ASSIGNMENT%203/group%204%20ppt%20(1).pptx)

## Docker Practicals

The `DOCKER HANDSON` folder contains a Java application packaged using a Dockerfile, Ubuntu 22.04 and OpenJDK 17.
- [Docker practical folder](DOCKER%20HANDSON/)
- [Practical README](DOCKER%20HANDSON/README.md)
- [Java Docker project](DOCKER%20HANDSON/java-docker/)

## Technologies Used

HTML5, CSS3, JavaScript, Node.js, Express.js, EJS, Python, Django, Flask, FastAPI, MongoDB, Mongoose, PostgreSQL, JSONB, SQLAlchemy, SQLite, Docker, Java, Pytest, Git, GitHub, GitHub Actions and Postman.

## Run Locally

No build step or package installation is required for the portfolio itself.

1. Clone the repository.
2. Open `index.html` in a browser, or start a local static server from the repository root.
3. Navigate using the top navigation bar.

## GitHub Pages Deployment

GitHub Pages is configured to publish from the `main` branch and repository root (`/`). The root-level `.nojekyll` file tells GitHub Pages to serve this static HTML portfolio without running Jekyll/Liquid transformations over coursework templates and code examples.

**Published URL:** https://khushimehta-km.github.io/BackendDevelopment/

---

**Khushi Mehta** · B.Tech Computer Science & Engineering  
[GitHub Profile](https://github.com/Khushimehta-km)
