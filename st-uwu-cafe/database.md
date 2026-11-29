# Database

```sql
INSERT INTO `addon_account` (name, label, shared) VALUES
	('society_uwu', 'Uwu Cafe', 1);

INSERT INTO `addon_inventory` (name, label, shared) VALUES
	('society_uwu', 'Uwu Cafe', 1);

INSERT INTO `datastore` (name, label, shared) VALUES
	('society_uwu', 'Uwu Cafe', 1);

INSERT INTO `jobs` (name, label) VALUES
	('uwu', 'Uwu Cafe');

INSERT INTO `job_grades` (job_name, grade, name, label, salary, skin_male, skin_female) VALUES
	('uwu', 0, 'recruit', 'Recruit', 120, '{}', '{}'),
	('uwu', 1, 'novice', 'Novice', 240, '{}', '{}'),
	('uwu', 2, 'experienced', 'Experienced', 360, '{}', '{}'),
	('uwu', 3, 'advanced', 'Advanced', 480, '{}', '{}'),
	('uwu', 4, 'manager', 'Manager', 480, '{}', '{}'),
	('uwu', 5, 'boss', 'Boss', 500, '{}', '{}');
```
