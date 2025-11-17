SQL Mastery Task: The University Database
Your Mission: You are the new Database Administrator for the University of Tech. Your first task is to create and manage the students table.
________________________________________
Step 1: Table Creation
First, you need to create the students table. It must have the following columns:
•	student_id (Primary Key): A unique identifier for each student. It should auto-increment.
•	name (VARCHAR): The student's first name.
•	surname (VARCHAR): The student's last name.
•	programme (VARCHAR): The degree programme the student is enrolled in (e.g., 'Data Science', 'Biotechnology').
•	average (DECIMAL): The student's grade point average (GPA), which can be a value like 85.5.
•	enrollment_date (DATE): The date the student enrolled at the university.
Your Task: Write the SQL statement to create this table.
<details> <summary>Need a hint?</summary> You'll need to use the `CREATE TABLE` statement, define `PRIMARY KEY`, and use the appropriate auto-increment syntax for your database (e.g., `AUTO_INCREMENT` for MySQL, `SERIAL` for PostgreSQL, `AUTOINCREMENT` for SQLite). </details>
________________________________________
Step 2: Data Insertion
Now, populate your new table with the following student data:
1.	Emma Watson, enrolled in Data Science on 2023-09-12. She has a strong average of 91.2.
2.	James Rodriguez, enrolled in Biotechnology on 2022-08-25. His current average is 78.5.
3.	Priya Patel, enrolled in Robotics on 2023-09-20. She has a perfect average of 98.0.
4.	Alex Turner, enrolled in Data Science on 2021-09-05. His average is 84.3.
Your Task: Write the INSERT statements to add these four students to the students table.
<details> <summary>Need a hint?</summary> Use the `INSERT INTO table_name (column1, column2, ...) VALUES (value1, value2, ...);` syntax. You don't need to specify a value for `student_id` as it auto-increments. </details>
________________________________________
Step 3: Data Querying & Manipulation
Answer the following questions by writing SQL queries.
Question 1: You need to send a welcome email to all students. Retrieve a list of all students, showing only their full name (combine name and surname) and their programme.
Question 2: The Dean wants to recognize the top-performing students. List the names and averages of all students with an average greater than 90, ordered from highest to lowest.
Question 3: James Rodriguez just aced his final exam! Update his average to 85.5.
Question 4: Priya Patel has decided to switch to the Data Science programme. Update her record accordingly.
Question 5: Alex Turner has graduated and is no longer an active student. Please remove his record from the table.
Question 6: A new student, Lucas Kim, has enrolled in Cybersecurity today. His starting average is 81.5. Add him to the database.
Question 7: Generate a report showing the number of students in each programme. The output should show the programme name and the student count.
________________________________________
Step 4: Solution and Verification
After you have written all your queries, run them in your SQL database (like MySQL, PostgreSQL, SQLite, etc.) and verify the results.
•	After the update and delete operations, what does a SELECT * FROM students; query show?
•	Does your report from Question 7 correctly show the distribution of students?
Note: Remember to use the correct SQL syntax for your specific database system (e.g., CURDATE() for MySQL vs. CURRENT_DATE for PostgreSQL for getting today's date).


