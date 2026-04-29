# GearWorks (Lite)

GEARWORKS - a Smart Manufacturing Analytics Hackathon

## Description
GEARWORKS is a 4‑hour, hackathon‑style database challenge set in a smart manufacturing environment, where student teams analyze machines, products, operators, inspections, and rich time‑series process data.

This hackthon allows students to practise the development of SQL queries of **moderate to advanced complexity**, in a setting that resembles a **realistic industrial database**.

The hackathon is based on the **GearWorks Precision Gear Manufacturing scenario**, which models the production of **high‑precision gears for electric vehicles**.

Working on a realistic factory schema, students practice advanced SQL and relational modeling to explore utilization, quality, and performance in an Industry 4.0/5.0 production setting.

The data model is provided from the start, and the database can be created by running **two SQL scripts**:
- [gearworks_lite_ddl](gearworks_lite_ddl.sql) (creates tables, constraints, indexes)
- [gearworks_lite_data](gearworks_lite_data.sql) (loads synthetic but realistic data)

It is **strongly recommended** that each team recreates the dataset inside its **own account**, e.g.:

```sql
-- gearworks_lite_ddl.sql
CREATE SCHEMA IF NOT EXISTS gearworks_lite;
SET search_path TO gearworks_lite;
```

This will allow you to safely experiment with queries and inspect results.

### What you have
- The [hackathon context](gearworks_lite_context.md)
- The **two SQL scripts** to create a PostgreSQL database
- The [hackathon tasks](gearworks_lite_tasks.md)