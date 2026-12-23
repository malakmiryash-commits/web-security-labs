# UNION-Based SQL Injection

**Platform:** PortSwigger Web Security Academy  
**Tool:** Burp Suite Community Edition  
**Environment:** Authorised training labs  
**Category:** SQL Injection

## Overview

UNION-based SQL Injection is a technique that allows an attacker to combine the results of an injected SELECT query with the results of the original SQL query.

This practical exercise covered four techniques required to understand and perform UNION-based SQL injection.

## 1. Determining the Number of Columns

**Objective:** Identify how many columns the original SQL query returns.

**Methodology:**
- Intercepted the relevant HTTP request using Burp Proxy.
- Sent the request to Burp Repeater.
- Tested different ORDER BY column positions.
- Compared successful responses with errors.

**Observation:**

`ORDER BY 1`, `ORDER BY 2` and `ORDER BY 3` returned successful responses, while `ORDER BY 4` produced an error.

**Conclusion:** The original query returned three columns.

## 2. Identifying Columns That Accept Text

**Objective:** Identify which returned columns support text values.

**Methodology:**
- Used UNION SELECT with NULL placeholders.
- Replaced individual NULL values with test strings.
- Observed the resulting HTTP responses.

**Key Learning:** A successful NULL test confirms the column structure but does not establish that every column accepts text.

## 3. Retrieving Data from Other Tables

**Objective:** Understand how UNION can retrieve information from a different database table.

**Methodology:**
- Identified the original query's column count.
- Tested data-type compatibility.
- Used a UNION SELECT query to retrieve selected fields from another table.

**Key Learning:** The injected SELECT statement must return the same number of columns as the original query, with compatible data types.

## 4. Retrieving Multiple Values in a Single Column

**Objective:** Retrieve multiple database values through a single output column.

**Methodology:**
- Identified the text-compatible column.
- Used SQL concatenation to combine two values.
- Observed the combined output in the response.

**Key Learning:** SQL concatenation can combine multiple fields into one returned string.

## Evidence

The `screenshots/` directory contains practical evidence captured during testing with Burp Suite Repeater.

| Screenshot | Technique |
|---|---|
| 01-column-count.png | Column enumeration |
| 02-text-compatible-column.png | Text compatibility |
| 03-retrieve-other-table-data.png | Retrieving other-table data |
| 04-concatenate-multiple-values.png | Concatenation |

## Key Takeaways

- Understanding UNION query structure.
- Determining column count.
- Identifying data-type compatibility.
- Retrieving selected data from other tables.
- Combining multiple values into one output.
- Analysing HTTP responses and troubleshooting errors using Burp Repeater.

## Defensive Measures

- Use parameterised queries and prepared statements.
- Avoid dynamically constructing SQL queries through string concatenation.
- Apply least-privilege database permissions.
- Handle database errors securely.
- Validate inputs as an additional defensive measure.

## Disclaimer

These exercises were performed in authorised PortSwigger Web Security Academy training labs for educational purposes.
