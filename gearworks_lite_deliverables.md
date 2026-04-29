# Submission Instructions — GearWorks Hackathon

---

## Purpose

These instructions define **how SQL query deliverables must be submitted** for the **GearWorks Precision Gear Manufacturing SQL Worksheet**, using **GitLab Issues and a Milestone**.

Only submissions following these rules will be evaluated.

---

## 1. Submission Platform

- **GitLab is mandatory**
- All deliverables must be submitted **inside the team repository**
- Email, ZIP files, screenshots or Moodle uploads are **not accepted**

---

## 2. Milestone (Mandatory)

Each team must create **one milestone** with the exact name:

```

SPRINT#3 - GearWorks Hackathon

```

### Milestone rules
- All hackathon issues **must be assigned to this milestone**
- The milestone due date corresponds to the session deadline (1st of May 2026)
- A submission is considered **complete only if all CORE issues are closed**

---

## 3. Issues as Deliverables (Mandatory)

SQL answers are submitted **via GitLab Issues**, not as a single upload.

Each issue corresponds to a **specific challenge**.

---

### Core Issue - (Challenge 1-25) 

**Title (exact):**
```

Exercise N (CORE)

```

**Deliverables:**
- SQL queries answering **Exercise N**
- Queries must execute without errors in PostgreSQL

**Submission format:**
- Commit a file:
```

queries/core_N.sql

    In the issue description:
    - List the exercise covered
    - Link to the commit or file
    - Include a comment interpreting the results
    - Clear assign issues to team members 

    ---
```


### Optional Issue — / (Bonus 1–5)

**Title (recommended):**

```
BONUS N

````

- Optional (bonus only)
- May include interval joins, OEE‑like metrics, `EXPLAIN (ANALYZE)`
- Not required for milestone completion

---

## 4. Rules for SQL Files

All submitted SQL queries must:

- Be written for **PostgreSQL**
- Run without syntax errors
- Clearly indicate the exercise number using comments, e.g.:

```sql
-- 14. Run Count per Product
SELECT ...
````

*   Avoid `SELECT *` unless strictly necessary

***

## 5. When Is the Submission Valid?

A team submission is **valid** if, at the deadline:

*   ✅ The milestone exists and is correctly named
*   ✅ All **CORE issues** exist
*   ✅ All CORE issues are assigned to the milestone
*   ✅ All CORE issues are **closed**
*   ✅ SQL files are committed and linked in the issues

> The **GitLab repository state at the deadline** is what will be graded.

***

## 6. Important Notes

*   Do **not** submit screenshots instead of SQL
*   Partial solutions should still be submitted and explained in the issue
*   Closing an issue means: *“the team considers this complete”*

***