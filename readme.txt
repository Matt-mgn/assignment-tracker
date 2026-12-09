Assignment Tracker

1. index.html
L1–10: Layout and CSS link
L12–20: Buttons (Add, View, Delete)
View submits POST to database.php
Purpose: Navigation UI

2. database.php
L10–12: $_POST['select'] (default '*')
L13: SELECT query on assignments
L15–18: mysqli_connect + mysqli_query
L20–25: mysqli_fetch_row loop outputs table
L27: mysqli_num_rows count
Purpose: Display data

3. processForm.php
L10–14: Get POST inputs
L16: INSERT INTO assignments (Course, Title, DueDate, Status, Notes)
L18–21: Connect + execute query
L23: Close DB
Purpose: Insert record

4. delete.php
L10–12: Get ID
L13: DELETE FROM assignments WHERE ID = $id
L15–18: Execute query
L20: Close DB
Purpose: Delete record

5. DB
db126, table: assignments
Fields: ID, Course, Title, DueDate, Status, Notes

6. Flow
Form = INSERT
View = SELECT
Delete = DELETE

7. SQL used: SELECT, INSERT, DELETE, WHERE
Matches course content