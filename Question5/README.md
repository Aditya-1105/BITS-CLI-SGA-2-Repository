# Question 5 – Recovery Mechanisms in vi

## Objective

Demonstrate the recovery mechanisms available in the `vi` editor after an unexpected system crash and evaluate the available recovery options.

---

## Commands Executed

### Command

```bash
vi config.txt
```

**Explanation**

This command opens the configuration file in the `vi` editor for editing. The file was modified to simulate a real editing session.

---

### Command

Entered Insert mode (`i`) and modified the file without saving.

**Explanation**

The file was edited and left unsaved to simulate an unexpected system crash. This creates the conditions required for swap-file recovery.

---

### Command

```bash
vi -r config.txt
```

**Explanation**

This command recovers the unsaved changes from the swap file created by `vi`. The recovery process restores the edits that were not saved before the simulated crash.

---

### Command

```bash
ls -la
```

**Explanation**

This command verifies the presence of the swap file (`.config.txt.swp`) created by the editor. The swap file is used during the recovery process.

---

### Command

```bash
cat config.txt
```

**Explanation**

This command displays the recovered configuration file after the recovery process was completed. It confirms that the unsaved changes were successfully restored.

---

## Files Generated

- config.txt
- .config.txt.swp

---

## Conclusion

The `vi` editor successfully recovered the unsaved changes using the swap file. Among the available recovery mechanisms, swap-file recovery is the most reliable because it automatically preserves unsaved work after an unexpected crash, while undo history, registers, and backup files provide additional recovery support during editing.
