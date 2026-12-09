# Student Assignment Tracker

A simple web app for organizing school assignments and tracking their progress. Built with HTML, CSS, PHP, and MySQL as a school assignment for my web development course.

## Features

- Add a new assignment (course, title, due date, status, notes)
- View all saved assignments in a table
- Delete an assignment by its ID

## Tech Stack

- HTML & CSS – page layout and dark theme styling
- PHP – form handling and database queries
- MySQL – data storage (`mysqli`)

## Files

| File | Purpose |
|------|---------|
| `index.html` | Home page with navigation buttons |
| `assignmentForm.php` | Form to add a new assignment |
| `processForm.php` | Inserts the new assignment into the database |
| `database.php` | Displays all assignments and a record count |
| `delete.php` | Deletes an assignment by ID |
| `styles.css` | Shared styling for all pages |

## Database

Table: `assignments`

| Field | Description |
|-------|-------------|
| `ID` | Unique ID for each assignment |
| `Course` | Course name |
| `Title` | Assignment title |
| `DueDate` | Due date |
| `Status` | Not Started / In Progress / Completed |
| `Notes` | Extra notes |

## How It Works

1. **Add** – the form sends data to `processForm.php`, which runs an `INSERT` query
2. **View** – `database.php` runs a `SELECT` query and displays the results in a table
3. **Delete** – `delete.php` runs a `DELETE ... WHERE ID = ...` query

## Running Locally

1. Set up a PHP server with MySQL (e.g. XAMPP)
2. Create a database with an `assignments` table using the fields above
3. Update the database name, username, and password in the `mysqli_connect(...)` calls
4. Place the files in your server's web folder and open `index.html`
