# Web Application Security Labs

A hands-on repository documenting my learning journey in Web Application Security and Penetration Testing.

Practical exercises are conducted using intentionally vulnerable environments, primarily PortSwigger Web Security Academy.

## Tools & Environment

- Burp Suite Community Edition
- PortSwigger Web Security Academy
- Kali Linux

## Learning Progress

| Topic | Status |
|---|---|
| SQL Injection | In Progress |
| Cross-Site Scripting (XSS) | Not Started |
| Authentication | Not Started |
| Access Control | Not Started |
| CSRF | Not Started |
| SSRF | Not Started |

## SQL Injection

### UNION-Based SQL Injection

Practised four connected techniques:

1. Determining the number of columns.
2. Identifying columns that accept text.
3. Retrieving data from other tables.
4. Retrieving multiple values in a single column using concatenation.

[View UNION-Based SQL Injection Documentation](SQL-Injection/UNION-Based-SQLi/README.md)

## Documentation Methodology

Each exercise focuses on:

- Understanding the vulnerability.
- Testing in an authorised environment.
- Analysing HTTP requests and responses.
- Recording evidence and observations.
- Understanding impact and remediation.

## Responsible Testing

All testing is performed in authorised training environments or on systems where permission has been granted.

Sensitive information such as session cookies, credentials and authentication tokens should never be published.
