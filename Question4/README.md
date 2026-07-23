# Question 4 – Real-Time Log Monitoring

## Objective

Design a Linux command pipeline that continuously monitors a log file, extracts ERROR messages, maintains a separate report file, and suppresses unnecessary output.

---

## Commands Executed

### Command

```bash
cat app.log
```

**Explanation**

This command displays the contents of the sample log file before monitoring begins. It verifies the initial log entries that will be processed.

---

### Command

```bash
chmod +x monitor_logs.sh
./monitor_logs.sh
```

**Explanation**

This command grants execute permission to the shell script and runs the monitoring tool. The script filters ERROR messages and stores them in a separate report file.

---

### Command

```bash
tail -f app.log 2>/dev/null | grep --line-buffered ERROR
```

**Explanation**

This command continuously monitors the log file and immediately displays any newly added ERROR messages. The `2>/dev/null` redirection suppresses unnecessary error output.

---

### Command

```bash
cat error_report.log
```

**Explanation**

This command displays the generated report containing only ERROR messages extracted from the application log.

---

### Command

```bash
echo "[2026-07-23 10:01:20] [ERROR] [StorageService] Backup verification failed" >> app.log
```

**Explanation**

This command appends a new ERROR entry to the log file. While the monitoring command is running, the new entry is displayed immediately, demonstrating real-time monitoring.

---

## Files Generated

- app.log
- error_report.log

---

## Conclusion

The monitoring pipeline successfully filtered ERROR messages, generated a separate report file, demonstrated real-time log monitoring, and suppressed unnecessary terminal output.
