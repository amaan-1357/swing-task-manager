# Swing Task Manager

A small desktop task manager built with Java Swing and MySQL, plus a separate file-serialization exercise. Both are from a lab in my Software Construction and Development course (2023).

## What's inside

- **Task manager (`src/Task2`):** add, delete and view tasks. The code is split into `Model` (database access), `View` (windows) and `Controller`.
- **File serialization (`src/Task1`):** saves a list of file records to `files.dat` with Java serialization, then reads it back and prints it.

## Run it

Requires JDK 17 or later.

```bash
javac -d out $(find src -name '*.java')

# File serialization exercise
java -cp out Task1.Main_Task1
```

The task manager also needs a local MySQL server and [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/), which is not included. The repository has no SQL script, so create the table first:

```sql
CREATE DATABASE task_manager;
USE task_manager;
CREATE TABLE tasks (
  task_id INT PRIMARY KEY AUTO_INCREMENT,
  task_description VARCHAR(255) NOT NULL,
  is_completed BOOLEAN NOT NULL
);
```

Set the `MYSQL_PASSWORD` environment variable to your MySQL password, for example `export MYSQL_PASSWORD='your-password'`. The app connects as `root` (change this in `src/Task2/Model/TaskDAO.java` if needed). Then run:

```bash
java -cp "out:path/to/mysql-connector-j.jar" Task2.View.MainGUI
```

On Windows, use `;` instead of `:` in the classpath.
