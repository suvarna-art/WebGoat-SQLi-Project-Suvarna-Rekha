# Final Report — WebGoat SQL Injection Project

**Project submitted by:** Suvarna Rekha V  
**Email:** suvarna7991@gmail.com  

## Objective
Use WebGoat to test and exploit SQL injection vulnerabilities. Document the findings, payloads, consequences, and mitigations.

## Summary of Findings
- Demonstrated SQL injection techniques to read data, modify records, and (depending on DB) perform query chaining.
- Observed that unsanitized inputs allow attackers to:
  - Read sensitive data
  - Modify data (integrity issues)
  - Delete logs or tables (availability impact)

## Key Exercises Completed
- Lesson walkthroughs 1–13 for SQL Injection module.
- Queries executed: SELECT, UPDATE, ALTER TABLE, GRANT, and example chained queries.
- Demonstrated retrieval of employee details and modification of salary in lab environment.

## Impact & Risk
- SQL Injection can lead to full DB compromise, data exfiltration, unauthorized modifications, and service disruption.

## Mitigation Recommendations
1. Use parameterized/prepared statements (avoid string concatenation).
2. Implement input validation and sanitization.
3. Use least-privilege database accounts for application connections.
4. Disable multiple statement execution if not required.
5. Apply WAF rules to detect common SQLi patterns.
6. Regular code reviews and pen-tests on web input handling.

## Evidence
- Place screenshots in `/assets` (e.g., lesson1.png, lesson5.png)
- Include console logs and query outputs.

## Conclusion
The WebGoat lab successfully highlights critical SQL injection risks and demonstrates practical exploitation. Implementing recommended mitigations significantly reduces the attack surface.
