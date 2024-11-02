# Supported Query Types and Compatibility

This page details the SQL query types that **SQLUndo** currently supports for conversion and reversal operations. At this time, SQLUndo only supports conversions for **Firebird**.

## Supported Query Types

| Query Type      | Description                                                                                       | Compatibility                  |
|-----------------|---------------------------------------------------------------------------------------------------|--------------------------------|
| `ALTER TABLE`   | Supports adding columns and constraints (e.g., primary keys, foreign keys) to existing tables.    | 🔥 Firebird                    |
| `CREATE`        | Supports creating new tables in the database.                                                     | 🔥 Firebird                    |
| `INSERT`        | Supports inserting rows into tables.                                                              | 🔥 Firebird                    |

> **Note**: SQLUndo currently supports basic `ALTER TABLE`, `CREATE`, and `INSERT` statements. Advanced or complex SQL operations, such as nested queries or multiple joins, are not yet supported for reversal.

## Compatibility Details

1. **ALTER TABLE**
   - **Columns**: SQLUndo can reverse the creation of columns within a table.
   - **Constraints**: SQLUndo supports reversing primary and foreign key constraints added to existing tables.

2. **CREATE Queries**
   - SQLUndo can reverse the creation of tables, including the structure and any initial constraints defined.

3. **INSERT Queries**
   - SQLUndo supports reversing `INSERT` operations, removing the data added by these statements.

## Future Support

Support for additional query types and compatibility with other database systems is planned for future updates. Check back here for the latest information on supported query types.

---

_Current compatibility: 🔥 Firebird only_
