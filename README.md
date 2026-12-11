# What Makes a Good Project

## Resource Management

- All `Connection`, `PreparedStatement`, and `ResultSet` objects are closed after use.
- `try-with-resources` is used for automatic closing - not manual `try/catch/finally`.
- No database connections are left open after a method returns.
- Resources are closed even when exceptions occur.

## Query Safety

- `PreparedStatement` is used for all queries that accept user input.
- No string concatenation is used to build SQL queries with user data.
- All `?` placeholders have corresponding `setXxx()` calls.
- Parameter indices are correct (1-based, one per placeholder).

## ResultSet Usage

- Column names in `getString()`, `getInt()`, etc. match actual database column names exactly.
- The getter method matches the column's actual data type.
- No unnecessary type conversions, such as `Integer.parseInt(rs.getString(...))`, are used.

## Code Quality

- New DAO methods follow the same pattern as existing working methods.
- SQL queries are tested in MySQL Workbench before being added to Java.
- Error messages are descriptive and include the method name.
- Results are correctly mapped to model objects or `ReportResult` instances.

# Testing Your Work

For every ticket, verify your fix or feature against the database directly. Run the
queries in MySQL Workbench and compare the numbers to what your application
displays. If they match, you are done.

When you see a `SQLException`, read the full message before touching any code.
The message will tell you what went wrong:

- A **Column not found** error may indicate that a column is missing.
- The column name may indicate that a value is being read with the wrong type.
- A line number may indicate that SQL syntax is invalid.

Most JDBC bugs are diagnosed by reading the error, not by guessing.
