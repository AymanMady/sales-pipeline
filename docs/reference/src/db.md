# `src/db.py`

> Database connection helpers.

Reference for the public API of `src/db.py` (39 lines),
extracted from the source code: signatures and docstrings.

## Imports

- Third-party: `pandas`, `sqlalchemy`
- Project: `src.config`
- Standard library: `logging`, `pathlib`

## Functions

### `check_connection`

```python
check_connection() -> bool
```

Return False instead of crashing when PostgreSQL is unreachable.

### `run_sql_file`

```python
run_sql_file(path: Path) -> None
```

Run a whole .sql file in one transaction.

### `query`

```python
query(sql: str) -> pd.DataFrame
```

Run a SELECT and return the result as a DataFrame.
