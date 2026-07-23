# Question 1 – Assignment Submission Deduplication

## Objective

Design a shell script to identify duplicate submissions, back up unique files, generate a report, and store errors separately.

---

## Commands Executed

### Command

```bash
ls -R
```

**Explanation**

This command displays the folder structure before execution. It verifies that the sample submissions and backup directory are present.

---

### Command

```bash
chmod +x submission_dedupe.sh
```

**Explanation**

This command gives execute permission to the shell script so it can be run directly.

---

### Command

```bash
./submission_dedupe.sh
```

**Explanation**

The script scanned the submission files, detected duplicate files, backed up unique files, generated a report, and stored errors in a separate log file.

---

### Command

```bash
ls backup
```

**Explanation**

This command verifies that only unique files were copied into the backup directory.

---

### Command

```bash
cat report.txt
```

**Explanation**

This displays the summary report showing the total files processed, unique files backed up, and duplicate files detected.

---

### Command

```bash
cat error.log
```

**Explanation**

This checks whether any errors occurred during execution. The empty log indicates that the script completed successfully.

---

## Files Generated

- backup/
- report.txt
- error.log

---

## Conclusion

The shell script successfully identified duplicate submissions, backed up only unique files, generated a report, and stored any execution errors in a separate log file.
