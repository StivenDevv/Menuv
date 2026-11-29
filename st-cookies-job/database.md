# Database

```sql
INSERT INTO addon_account (name, label, shared) VALUES
    ('society_whitewindows', 'White Windows', 1);

INSERT INTO addon_inventory (name, label, shared) VALUES
    ('society_whitewindows', 'White Windows', 1);

INSERT INTO datastore (name, label, shared) VALUES 
    ('society_whitewindows', 'White Windows', 1);

INSERT INTO jobs (name, label) VALUES
    ('whitewindows', 'White Windows');

INSERT INTO job_grades (job_name, grade, name, label, salary, skin_male, skin_female) VALUES
    ('whitewindows', 0, 'recrue', 'Production Apprentice', 250, '{}', '{}'),
    ('whitewindows', 1, 'novice', 'Experienced Producer', 350, '{}', '{}'),
    ('whitewindows', 2, 'gerant', 'Sales Supervisor', 500, '{}', '{}'),
    ('whitewindows', 3, 'boss', 'White Windows Owner', 750, '{}', '{}');
```
