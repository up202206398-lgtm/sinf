# Hackathon Worksheet — GearWorks Lite

---

The challenges are based on the **GearWorks Lite** database, which models the production of precision gears in an industrial setting.

The database schema and data are provided and must be created before solving the exercises.

**Delivering your results during the session:** for each challenge, write the SQL query and interpret the result.

> [How to deliver your results?](gearworks_lite_deliverables.md)

---

## I. CORE challenges

**Provide the appropriate SQL query**, and **interpret/discuss** the results, for the following challenges.

---

### 1. Operators Outside Quality Team
Provide a query showing **operators** (full name, operator_id and team_name) who are **not** part of team `'Quality'`.

---

### 2. List of Inspectors
Provide a query showing **only the operators** whose role is `'INSPECTOR'`.

---

### 3. Inspections by Quality Inspectors
Provide a query showing the **inspection events** for inspections performed by inspectors from team `'Quality'`.

The result should include:
- inspector full name  
- inspection_id  
- inspected_ts  
- inspection result  

---

### 4. Technical Operators
Provide a query showing **only the operators** whose role is `'TECH'`.

---

### 5. Distinct Machine Types
Provide a query showing a **unique list of machine types** from the `machine` table.

---

### 6. Grinder Production Runs
Provide a query showing **production runs** executed on machines of type `'GRINDER'`.

---

### 7. Production Runs per Operator
Provide a query that shows the **production runs associated with each operator**.

The result should include:
- operator full name  
- run_id  

---

### 8. Production Run Output Overview
Provide a query that shows, for **all production runs**:
- produced quantity  
- scrap quantity  
- product code  
- operator name  

---

### 9. Weekly Production Summary (Week 9, 2026)
How many **production runs** were executed in **week 9 of 2026**?  
What is the **total produced quantity** during that week?

---

### 10. Runs on a Specific Machine
Provide a query that **counts** the number of production runs executed on machine  
`'M-PortoPlant-Line-01-01'`.

---

### 11. Run Count per Machine
Provide a query that **counts the number of runs per machine**.

_Hint: GROUP BY_

---

### 12. Production Runs with Product Code
Provide a query that includes the **product code** with each production run.

---

### 13. Production Runs with Product and Operator
Provide a query that includes the **product code and operator name** with each production run.

---

### 14. Run Count per Product
Provide a query that shows the **number of production runs per product**.

_Hint: GROUP BY_

---

### 15. Production Runs per Line
Provide a query that shows the **total number of runs per production line**.  
The line name should be included in the result.

---

### 16. Machine Catalogue (No IDs)
Provide a query that shows **all machines**, displaying **no IDs**.

The result should include:
- site name  
- line name  
- asset tag  
- machine type  

---

### 17. Inspections per Production Run
Provide a query that shows **all production runs**, including the **number of inspection events** associated with each run.

---

### 18. Total Production per Operator
Provide a query that shows the **total produced quantity per operator**.

---

### 19. Top‑Producing Operator (2026)
Which **operator** produced the **most total quantity** in 2026?

---

### 20. Top‑Producing Machine
Which **machine** produced the **most total quantity** overall?

---

### 21. Top‑Producing Product
Which **product** has the **highest total produced quantity**?

---

### 22. Inspections per Inspector
Provide a query that shows the **number of inspections per inspector**.

---

### 23. Scrap Quantity per Product
Provide a query that shows the **total scrap quantity per product**.  
Which product generated the most scrap?

---

### 24. Most Frequent Defect Type
Provide a query that shows the **most frequent defect type**.

---

### 25. Top 5 Defect Types
Provide a query that shows the **top 5 most frequent defect types** overall.

---

## II. Bonus challenges

The following exercises are **optional** and count as **bonus**.
They require more advanced SQL constructs.

---

### B1. Downtime analysis
Using `machine_state_log`, compute the **total downtime (in minutes) per machine per day**.

_Hint:_ Use `LEAD(ts)` and time interval arithmetic.

---

### B2. Rolling averages
Compute the **rolling 1‑hour average** of `TEMP_SPINDLE` for each machine.

---

### B3. Daily performance dashboard
For each machine and day, show:
- total downtime (from B1)
- total good quantity (`produced_qty - scrap_qty`)

---

### B4. Quality hotspot detection
For each product, identify the **day with the highest defect rate**, defined as:
`defect_rate = total_defects / total_inspected_parts`

---

### B5. Indexing time‑series data
The table `machine_telemetry(machine_id, ts, sensor_code, value, unit)`stores a large volume of time‑series data.

1. Write a query that retrieves all rows for:   
- a **single machine**
- a **single sensor**   
- within a **one‑day time interval**

2. Run the query using:

```sql
EXPLAIN (ANALYZE)
```

Observe:
- scan type (sequential vs index)
- execution time
- number of rows processed

3. Create an index that you believe will improve the performance of this query.
4. Run the same query again using:

```sql
EXPLAIN (ANALYZE)
```

**Discussion (mandatory):**
- Compare the two execution plans and execution times.
- What changed in the execution plan after creating the index?