# Database

```sql
INSERT INTO `addon_account` (name, label, shared) VALUES
	('society_unicorn', 'Unicorn', 1);

INSERT INTO `addon_inventory` (name, label, shared) VALUES
	('society_unicorn', 'Unicorn', 1);

INSERT INTO `datastore` (name, label, shared) VALUES
	('society_unicorn', 'Unicorn', 1);

INSERT INTO `jobs` (name, label) VALUES
	('unicorn', 'Unicorn');

INSERT INTO `job_grades` (job_name, grade, name, label, salary, skin_male, skin_female) VALUES
	('unicorn', 0, 'recrue', 'Recruit', 120, '{}', '{}'),
	('unicorn', 1, 'novice', 'Novice', 240, '{}', '{}'),
	('unicorn', 2, 'experimente', 'Experienced', 360, '{}', '{}'),
	('unicorn', 3, 'chief', 'Team Leader', 480, '{}', '{}'),
	('unicorn', 4, 'boss', 'Boss', 600, '{}', '{}');
```
