- http://www.postgresql.org/docs/current/static/sql-createsequence.html
- http://www.postgresql.org/docs/current/static/sql-altersequence.html

Structure
- **name** ([[SqlName]])
- increment (Int)
- min_value (Int)
- max_value (Int)
- start_value (Int)
- cycle ([[Bool]])

PostgreSQL extension (available in HamSql)
- owned_by_column ([[SqlName]])