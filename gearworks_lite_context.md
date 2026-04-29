# GEARWORKS

GEARWORKS - a Smart Manufacturing Analytics Hackathon

## Introduction

The hackathon is based on the **GearWorks Precision Gear Manufacturing scenario**, which models the production of **high‑precision gears for electric vehicles**.

Working on a realistic factory schema, students practice advanced SQL and relational modeling to explore utilization, quality, and performance in an Industry 4.0/5.0 production setting.

### Team hackathon rules
- Teams of **4–5** students (same as the course project)
- Total duration: **4 hours** per student (estimated, spread acroos the week; results are due by friday EOB)
- Complete all **CORE** tasks; attempt **BONUS** tasks if time permits

### Hackathon deliverables
For each task, write the SQL query and interpret the result.

> [How to deliver your assignement?](gearworks_lite_deliverables.md)

***

## Manufacturing Scenario

**GearWorks** operates one or more factories producing precision gears for e‑vehicle transmissions. The company collects and stores data related to:

*   **Facility structure**: sites, production lines, cells, machines
*   **Human resources**: operators, teams, shifts
*   **Production**: work orders, lots (batches), production runs
*   **Machine monitoring**: machine states and sensor time‑series data
*   **Maintenance**: preventive and corrective maintenance work orders
*   **Quality control**: inspections, measurements, defects, nonconformities, rework

The goal of the database is to support:

*   Traceability
*   Production and quality analysis
*   Performance monitoring (downtime, throughput, OEE‑like indicators)

*** 

## Data Model

This is a **reduced-complexity** version of the GearWorks manufacturing model, a lite version designed to have a **moderate** complexity, and including includes: **Machinery**, **Products**, **Operators**, **Quality**, and **Time series**

The GearWorks lite database stores:

- **Machinery**: lines and machines
- **Operators**: operators and inspectors
- **Products**: gear products and versions
- **Production execution**: work orders and production runs (traceability)
- **Quality**: inspections and defects
- **Time series**: machine state events and sensor telemetry

Schema name used in scripts: `gearworks_lite`

### a. Main entities

The GearWorks lite data model includes (non‑exhaustive list):

*   **production\_line, machine**  
    Represent the physical structure of the factory.

*   **operator**  
    Represent people.

*   **work\_order, production\_run, product**  
    Represent production planning and execution.

*   **machine\_state\_log**  
    Represent machine operational states over time.

*   **machine\_telemetry**  
    Stores time‑series sensor data (e.g. temperature, vibration, power).

*   **inspection\_event, defect, defect_type**  
    Represent quality inspections and non‑conforming production.

Cardinalities (summary):
- production_line (1) — (N) machine
- operator (1) — (N) production_run
- work_order (1) — (N) production_run
- machine (1) — (N) production_run
- machine (1) — (N) machine_state_log
- machine (1) — (N) machine_telemetry
- production_run (1) — (N) inspection_event
- operator (1) — (N) inspection_event (as inspector)
- inspection_event (1) — (N) defect
- defect_type (1) — (N) defect


> A UML class diagram of the schema is provided together with the dataset.

![gearworks_lite class diagram](diagrams/gearworks_lite.png) 


### b. Tables (overview)

**Facility & machinery**

1. **production_line** `(line_id PK, site_name, line_name, description)`
   - Production line within a site (site stored as attribute to reduce table count).

2. **machine** `(machine_id PK, line_id FK→production_line, asset_tag, machine_type, commissioning_date, active)`
   - Machines belong to one production line.

**People** 

3. **operator** `(operator_id PK, badge_id, first_name, last_name, team_name, role)`
   - Operators/inspectors/technicians. Team stored as attribute.

**Products & orders**

4. **product** `(product_id PK, product_code, version_code, gear_family, module_mm, pressure_angle_deg, ideal_cycle_time_s)`
   - Product catalogue (type + version collapsed into one table).

5. **work_order** `(work_order_id PK, product_id FK→product, planned_qty, start_ts, due_ts, status)`
   - Planned production for a product.

6. **production_run** `(run_id PK, work_order_id FK→work_order, machine_id FK→machine, operator_id FK→operator, shift_code, shift_start_ts, shift_end_ts, start_ts, end_ts, produced_qty, scrap_qty)`
   - Execution traceability: which machine/operator produced which work order, when.
   - Shift calendar is stored directly in the run (no separate shift tables).

**Machine time series**

7. **machine_state_log** `(machine_id FK→machine, ts, state_code, reason, PK(machine_id, ts))`
   - Timestamped state transitions/events (RUN/DOWN/IDLE/SETUP/MAINT).

8. **machine_telemetry** `(machine_id FK→machine, ts, sensor_code, value, unit, PK(machine_id, ts, sensor_code))`
   - Sensor readings (e.g., TEMP_SPINDLE, VIB_RMS, POWER_KW).

**Quality**

9. **inspection_event** `(inspection_id PK, run_id FK→production_run, inspected_ts, inspector_id FK→operator, inspection_type, sample_size, result)`
   - Inspection linked to a production run.

10. **defect_type** `(defect_type_id PK, code, description, severity_level)`
   - Defect taxonomy (lookup table).

11. **defect** `(defect_id PK, inspection_id FK→inspection_event, defect_type_id FK→defect_type, quantity, notes)`
   - Defects found during inspection.

*** 

### c. Sample data

The dataset is **synthetic but realistic**:

*   Facility and product master data: manually defined
*   Production, inspection and maintenance events: generated to reflect realistic behaviour
*   Time‑series data: generated at fixed sampling intervals (minutes)

The dataset size is suitable for the hackathon activities:

*   Hundreds to a few thousand rows in transactional tables
*   Tens or hundreds of thousands of rows in time‑series tables


### d. Database

The database can be created by running **two SQL scripts**:
- [gearworks_lite_ddl](scripts/gearworks_lite_ddl.sql) (creates tables, constraints, indexes)
- [gearworks_lite_data](scripts/gearworks_lite_data.sql) (loads synthetic but realistic data)

> The following code snippet can be used for a quick sanity check 

```sql
-- ============================================================
-- QUICK SANITY CHECKS (optional)
-- ============================================================
SELECT 'production_line'     AS table, count(*) FROM production_line
UNION ALL SELECT 'machine',      count(*) FROM machine
UNION ALL SELECT 'operator',  count(*) FROM operator
UNION ALL SELECT 'product',     count(*) FROM product
UNION ALL SELECT 'work_order',     count(*) FROM work_order
UNION ALL SELECT 'production_run', count(*) FROM production_run
UNION ALL SELECT 'machine_state_log', count(*) FROM machine_state_log
UNION ALL SELECT 'machine_telemetry', count(*) FROM machine_telemetry
UNION ALL SELECT 'inspection_event', count(*) FROM inspection_event
UNION ALL SELECT 'defect_type', count(*) FROM defect_type
UNION ALL SELECT 'defect', count(*) FROM defect;
```

The execution should return the following query resuls 

```
table             count
production_line	   3
machine	            12
operator	            24
product	            12
work_order	         60
production_run	      300
machine_state_log	   5772
machine_telemetry	   69156
inspection_event	   300
defect_type	         5
defect	            100
11 row(s)
```
