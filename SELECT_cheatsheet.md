# SELECT — Quick Reference Cheat‑Sheet (1 page)

Purpose / Why use SELECT
- SELECT retrieves (queries) data from one or more tables or views.
- Produces a result set (rows × columns) without modifying stored data.
- Use when you need to read, report, filter, sort, or summarize stored data.

Core concept (what a query defines)
- Projection: which columns or expressions to return.
- Row selection: which rows to include (filters).
- Grouping/aggregation: how rows are summarized.
- Presentation: how results are ordered and limited.

Logical evaluation order (how DBMS thinks about it)
1. FROM (and JOINs) — source tables, apply joins  
2. WHERE — row-level filter (before grouping)  
3. GROUP BY — partition rows into groups  
4. HAVING — filter groups (after aggregation)  
5. SELECT — compute output columns / aggregates  
6. ORDER BY — sort final rows  
7. LIMIT / OFFSET (or FETCH) — restrict returned rows

Main clauses & short definitions
- SELECT: declare output columns/expressions; supports aliases for readability.  
- FROM: specify source table(s) or subqueries (can use aliases).  
- WHERE: filter rows using predicates (evaluated before GROUP BY).  
- GROUP BY: group rows to compute aggregates per group.  
- HAVING: filter grouped results (uses aggregates).  
- ORDER BY: sort final rows (ASC or DESC).  
- LIMIT / OFFSET / FETCH: return top‑N or paged results.

Projection & DISTINCT
- Projection = the set of columns/expressions returned by SELECT.
- DISTINCT removes duplicate result rows (applies across all selected columns).

Row filtering (WHERE) — core ideas
- Comparison ops: =, <>, !=, <, <=, >, >=  
- IN(list or subquery) — membership test  
- BETWEEN low AND high — inclusive range  
- LIKE pattern — string pattern matching (% = any seq, _ = single char)  
- IS NULL / IS NOT NULL — test for NULL  
- Logical: NOT > AND > OR precedence (use parentheses to be explicit)  
- WHERE uses three‑valued logic: TRUE, FALSE, UNKNOWN (NULL yields UNKNOWN)

NULL semantics
- NULL = unknown/missing; NULL is not equal to anything (including NULL).
- Use IS NULL / IS NOT NULL to test.
- Predicates involving NULL produce UNKNOWN → filtered out unless handled.

Aggregation (summary functions)
- Aggregates: COUNT, SUM, AVG, MIN, MAX — summarize values across rows.
- COUNT(*) counts rows; COUNT(col) counts non‑NULL col values.
- Aggregates operate across groups (GROUP BY) or across the whole result.

GROUP BY and HAVING
- GROUP BY: partition rows into groups by listed keys; compute aggregates per group.
- SELECT may include aggregate functions and grouping keys only (unless DBMS supports extensions).
- HAVING filters groups based on aggregates or group expressions (applied after grouping).

Subqueries (nested SELECTs)
- Scalar: returns single value (use in expressions or comparisons).
- IN / EXISTS: test membership or existence of rows returned by a subquery.
- Correlated subquery: references outer query columns — evaluated per outer row.
- EXISTS often used to test “exists any matching row” efficiently.

Joins & multi-table queries (theory)
- INNER JOIN: keep only rows matching join condition.
- LEFT/RIGHT OUTER JOIN: keep all rows from one side, fill missing from other with NULLs.
- FULL OUTER JOIN: keep rows from both sides (missing values filled with NULL).
- CROSS JOIN: cartesian product (rarely used intentionally).
- Prefer explicit JOIN ... ON over comma joins for clarity.

Set operations
- UNION: combine results; removes duplicates.  
- UNION ALL: combine results and preserve duplicates.  
- INTERSECT: rows common to both queries (DBMS support varies).  
- EXCEPT / MINUS: rows in first query not in second.

Aliases & qualification
- Table aliases simplify references in multi-table queries: e.g., t.column
- Qualify ambiguous column names with table or alias.

Expressions, functions & types
- SELECT supports arithmetic, string, date/time expressions and functions.
- Use CAST/CONVERT for explicit type conversion when needed.
- Be aware of type compatibility in comparisons and aggregations.

Ordering & NULLs
- ORDER BY sorts results; default ASC, or DESC for descending.
- Some DBMS allow `NULLS FIRST / NULLS LAST` to control null ordering.

Limit / pagination
- LIMIT n / OFFSET m, or SQL standard `FETCH FIRST n ROWS ONLY` for paging/top‑N.

Best practice (memorize these rules)
- Avoid `SELECT *` — list explicit columns for clarity and stability.
- Apply WHERE early to reduce rows to process (improves performance).
- Use GROUP BY only when summarizing; use HAVING to filter summaries.
- Handle NULLs explicitly to avoid logic surprises.
- Use table aliases and qualify columns to prevent ambiguity.
- Use DISTINCT sparingly — costly operation; consider GROUP BY or explicit dedup logic.

Memory aids / mnemonics
- Logical order mnemonic: “From Where Groups Have Select Order Limit”
  (FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT)
- Think: WHERE = rows; HAVING = groups.
- NULL: “Unknown beats everything” — treat comparisons as unknown unless IS NULL used.

Quick reference (very short)
- Count rows: COUNT(*)  
- Remove duplicates: DISTINCT  
- Top N: LIMIT N / FETCH FIRST N ROWS ONLY  
- Test null: IS NULL / IS NOT NULL  
- Pattern: LIKE '%abc_'  

(End of 1‑page theory cheat‑sheet — concise definitions + memorization tips.)