# SQLi (SQL Injection)

**Description:**  
SQL Injection is a vulnerability that occurs when a web application builds SQL queries insecurely using user-supplied data. An attacker can manipulate the query to read, modify, or delete data or change application logic.

**Common types:**  
- **In-band (Error-based / Union-based):** the attacker receives results directly in the response.  
- **Blind SQLi:** the application does not return data directly, but information can be inferred via boolean or time-based tests.  
- **Out-of-band:** the attacker obtains data via a separate channel (less common).

**Basic detection concepts:**  
- Test suspicious inputs (GET/POST parameters, forms, cookies, headers) for error messages or changes in response.  
- Identify parameters that are used in database queries.  
- Use automated tools for initial scanning and confirm findings manually.

**Potential impact:**  
- Exposure of sensitive data.  
- Modification or deletion of data.  
- Authentication bypass.  
- In advanced cases, command execution on the server depending on DB capabilities.

**Mitigations:**  
- Use parameterized queries (prepared statements) or safe data access APIs to separate code and data.  
- Validate and sanitize user input.  
- Apply least privilege to the database account.  
- Monitor and log unusual queries.

**Ethics:**  
Do not perform SQLi tests on systems without authorization; report findings responsibly.
