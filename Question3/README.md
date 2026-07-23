# Question 3 – Employee Record Management using Linux System Calls

## Objective

Develop a file-processing utility using Linux system calls to create, write, update, and retrieve employee records efficiently.

---

## Commands Executed

### Command

```bash
gcc employee_manager.c -o employee_manager
```

**Explanation**

This command compiles the C source file into an executable program. Successful compilation indicates that the source code contains no compilation errors.

---

### Command

```bash
./employee_manager
```

**Explanation**

The program creates the employee database, inserts records, retrieves records using `lseek()`, updates records without rewriting the entire file, and closes the file after completing all operations.

---

### Command

```bash
ls -lh employees.db
```

**Explanation**

This command verifies that the employee database file was successfully created. It also displays the file size and permissions.

---

## Files Generated

- employee_manager
- employees.db

---

## Conclusion

The program successfully demonstrated the use of Linux system calls such as `open()`, `read()`, `write()`, `lseek()`, and `close()` for efficient file processing.
