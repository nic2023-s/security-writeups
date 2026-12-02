# SQL Injection in Login Form — PortSwigger Lab

## Vulnerability
SQL Injection in the `username` and `password` fields of a login form.
The backend concatenates input directly into the SQL query.

## Steps to Reproduce
1. Open the login page.
2. In the `username` field, enter: `administrator'--`
3. In the `password` field, enter anything (e.g., `x`).
4. Submit. Logged in as `administrator` without a valid password.

## Proof of Concept
Backend query becomes:
```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = 'x'
