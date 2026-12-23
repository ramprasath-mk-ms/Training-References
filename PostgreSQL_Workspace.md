# PostgreSQL Workspace

## Website References

| SNO | Topic | Website | Tags |
| :-: | :---- | :------ | :--- |
|  -  | -     | -       | -    |

---

## Postgres SQL Query References

```PostgreSQL
-- list databases
SELECT datname FROM pg_database;
```

```PostgreSQL
-- list tables
SELECT table_name 
FROM information_schema.tables 
WHERE table_schema = 'public';
```

```PostgreSQL
-- list all columns 
SELECT 
    column_name, 
    data_type, 
    character_maximum_length, 
    is_nullable
FROM 
    information_schema.columns
WHERE 
    table_name = 'departments'
ORDER BY 
    ordinal_position;
```

```PostgreSQL
-- create a user role with Admin priviliges (shorthand)
CREATE ROLE AdminUser
WITH LOGIN
SUPERUSER
PASSWORD 'Admin@123';
```

```PostgreSQL
-- check if an index exist, returns bool
SELECT EXISTS (
    SELECT 1 
    FROM pg_class c
    JOIN pg_namespace n ON n.oid = c.relnamespace
    WHERE c.relname = 'index name'
      AND n.nspname = 'public' -- Change to your schema name if different
      AND c.relkind = 'i'
) AS Index_Exists;
```

```PostgreSQL
-- temp variables usage
-- NOTE: Always cast the custom values to avoid errors.

SET custom.emp_id  = 1011;
SET custom.role_id = 2;

SELECT * FROM public.amazon_employees AS e
WHERE e.role_id = current_setting('custom.role_id')::Integer
    AND e.id = current_setting('custom.emp_id')::Integer;
```

```PostgreSQL
-- To list the schema and the table present in the Database.

SELECT table_schema, table_name 
FROM information_schema.tables 
WHERE table_type = 'BASE TABLE' 
  AND table_schema NOT IN ('pg_catalog', 'information_schema');
```

### Transferring the records from `Dev_DB` to `QA_DB` without recreating the tables

**Approach 1: Export and Import selected table data**

**Step 1: Connect to both databases**
Open pgAdmin 4 and expand your PostgreSQL server.

You should see:
- PINLocal – Source database (contains tables and records).
- PINQA – Destination database (contains tables but no records).

**Step 2: Export data from PINLocal**
1. Expand PINLocal.
2. Navigate to Schemas → public → Tables.
3. Right-click the table whose records you want to transfer.
4. Select Import/Export Data.
In the Import/Export dialog, configure:

| Setting |	Value |
| :---: | :---: |
| Import/Export | Export |
| Filename	| C:\Backup\table_name.csv |
| Format	| csv |
| Encoding	| UTF8 |
| Header	| Yes |
| Delimiter	| , |

6. Go to the Columns tab and select the columns you want.
7. Click OK.

**Step 3: Import data into PINQA**
1. Expand PINQA.
2. Navigate to Schemas → public → Tables.
3. Right-click the corresponding table.
4. Select Import/Export Data.
5. Configure:

| Setting |	Value |
| :---: | :---: |
| Import/Export	| Import |
| Filename	| C:\Backup\table_name.csv |
| Format	| csv |
| Encoding	| UTF8 |
| Header	| Yes |
| Delimiter	| , |

6. Verify the column mapping.
7. Click OK.

> The records should now be available in the corresponding PINQA table.

> Repeat these steps for the other tables.

