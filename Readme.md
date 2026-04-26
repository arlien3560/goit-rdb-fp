Task 1

Create database
```sql 
CREATE DATABASE IF NOT EXISTS pandemic CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci; 
```

Use database
```sql
USE pandemic;
```

Task 2

Create table
```sql
CREATE TABLE `country` (
  `id` bigint unsigned NOT NULL AUTO_INCREMENT,
  `entity` varchar(100) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `code` varchar(100) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

Move countries to new table
```sql
INSERT INTO country (entity, code)
SELECT DISTINCT Entity, Code
FROM infectious_cases;
```

Add new linked field
```sql
ALTER TABLE pandemic.infectious_cases
ADD COLUMN country_id BIGINT UNSIGNED NULL;
```

```sql
UPDATE infectious_cases
JOIN country ON infectious_cases.Entity = country.entity
SET infectious_cases.country_id = country.id;
```

Add constraint
```sql
ALTER TABLE infectious_cases
ADD CONSTRAINT fk_country
FOREIGN KEY (country_id) REFERENCES country(id)
ON DELETE SET NULL
ON UPDATE CASCADE;
```

Remove useless fields
```sql
ALTER TABLE pandemic.infectious_cases DROP COLUMN Entity;
ALTER TABLE pandemic.infectious_cases DROP COLUMN Code;
```

Check count fiedls
```sql
SELECT COUNT(*) FROM infectious_cases;
```

Task 3

```sql
SELECT 
    c.entity,
    c.code,
    AVG(ic.Number_rabies) AS avg_rabies,
    MIN(ic.Number_rabies) AS min_rabies,
    MAX(ic.Number_rabies) AS max_rabies,
    SUM(ic.Number_rabies) AS sum_rabies
FROM infectious_cases ic
JOIN country c ON c.id = ic.country_id
WHERE ic.Number_rabies IS NOT NULL 
  AND ic.Number_rabies <> ''
GROUP BY c.entity, c.code
ORDER BY avg_rabies DESC
LIMIT 10;
```

Task 4

```sql
SELECT 
    Year,
    MAKEDATE(Year, 1) AS year_start_date,
    CURDATE() AS today,
    TIMESTAMPDIFF(YEAR, MAKEDATE(Year, 1), CURDATE()) AS years_diff
FROM infectious_cases;
```

Task 5

```sql
DELIMITER //

CREATE FUNCTION IF NOT EXISTS year_diff_from_today(input_year INT)
RETURNS INT
DETERMINISTIC
BEGIN
    DECLARE result INT;
    SET result = TIMESTAMPDIFF(YEAR, MAKEDATE(input_year, 1), CURDATE());
    RETURN result;
END //

DELIMITER ;

SELECT 
    Year,
    year_diff_from_today(Year) AS years_diff
FROM infectious_cases;
```
