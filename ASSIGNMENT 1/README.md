# My Notes – Notes Management Application

## Overview

My Notes is a Notes Management Application developed using **Node.js, Express.js, EJS, and MongoDB**.

The application allows users to create, view, and delete notes. Each note contains a title, content, category, and creation timestamp. The application uses Server-Side Rendering (SSR) with EJS to display dynamic data retrieved from MongoDB.

## Technologies Used

- **Node.js** – JavaScript runtime environment
- **Express.js** – Backend web framework
- **EJS** – Server-side template engine
- **MongoDB** – NoSQL database
- **HTML** – Page structure
- **CSS** – Styling and layout

## Features

- Add new notes with title, content, and category.
- View all saved notes on the home page.
- Display a message when no notes are available.
- Validate title and content before saving.
- Delete existing notes.
- Automatically store the creation date and time.
- Dynamically display database records using EJS.
- Store notes permanently in MongoDB.

## Project Structure

```text
my-notes/
│
├── app.js
├── package.json
│
├── views/
│   ├── index.ejs
│   └── new.ejs
│
└── public/
    └── style.css
```

## Database Configuration

**Database Name:** `notes_lab`

**Collection Name:** `notes`

**MongoDB Connection URL:**

```text
mongodb://127.0.0.1:27017
```

### Sample Note Document

```json
{
  "title": "Backend Lab",
  "content": "Complete the Notes application",
  "category": "Study",
  "createdAt": "2026-12-01T10:00:00.000Z"
}
```

MongoDB automatically generates a unique `_id` for each document.

## Application Routes

| HTTP Method | Route | Description |
|---|---|---|
| GET | `/` | Display all notes |
| GET | `/notes/new` | Display the add-note form |
| POST | `/notes` | Add a new note |
| POST | `/notes/:id/delete` | Delete a note using its ID |

## Installation and Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the project directory

```bash
cd my-notes
```

### 3. Install dependencies

```bash
npm install
```

Or install the required packages individually:

```bash
npm install express ejs mongodb
```

### 4. Start MongoDB

Make sure the MongoDB server is installed and running locally on port `27017`.

### 5. Run the application

```bash
node app.js
```

### 6. Open in browser

```text
http://localhost:3000
```

## Working Flow

1. The user opens the home page.
2. Express retrieves all notes from MongoDB.
3. EJS renders the notes dynamically on the home page.
4. The user can open the add-note form and submit a new note.
5. Express validates the submitted data and stores it using MongoDB's `insertOne()` method.
6. The application redirects to the home page.
7. Users can delete notes using the Delete button.

## Server-Side Rendering

The application uses EJS for Server-Side Rendering. Data retrieved from MongoDB is passed to EJS templates using `res.render()`, which generates HTML and sends it to the browser.

## Learning Outcomes

- Understanding Node.js and Express.js.
- Creating and handling HTTP routes.
- Working with MongoDB and its Node.js Driver.
- Performing database operations such as insert, read, and delete.
- Handling HTML form submissions using `req.body`.
- Using URL parameters through `req.params`.
- Implementing Server-Side Rendering with EJS.
- Understanding backend and database integration.

## Conclusion

The My Notes application demonstrates the integration of a Node.js backend with MongoDB and EJS.
