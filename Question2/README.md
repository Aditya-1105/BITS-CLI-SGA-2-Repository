# Question 2 – Process Management using fork()

## Objective

Design a C program that creates child processes, monitors their execution, prevents zombie processes, and terminates unresponsive child processes using signals.

---

## Commands Executed

### Command

```bash
gcc process_manager.c -o process_manager
```

**Explanation**

This command compiles the C source code into an executable file. Successful compilation without errors indicates that the program is ready for execution.

---

### Command

```bash
./process_manager
```

**Explanation**

The program creates multiple child processes using `fork()`, monitors their execution, waits for completed child processes, and terminates unresponsive processes using `SIGTERM`. It also ensures that all terminated child processes are reaped, preventing zombie processes.

---

## Files Generated

- process_manager

---

## Conclusion

The program successfully demonstrated process creation, monitoring, waiting, signal handling, and zombie process prevention using Linux process management system calls.
