# `src/extract.py`

> Step 1: read the raw CSV files.

Reference for the public API of `src/extract.py` (27 lines),
extracted from the source code: signatures and docstrings.

## Imports

- Third-party: `pandas`
- Project: `src.config`
- Standard library: `logging`, `pathlib`

## Functions

### `read_csv`

```python
read_csv(path: Path) -> pd.DataFrame
```

### `extract_all`

```python
extract_all() -> dict[str, pd.DataFrame]
```
