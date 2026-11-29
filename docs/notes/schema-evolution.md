# Schema evolution

Sources change: new columns appear, types widen, fields get renamed.

## Safe changes

- Add a nullable column.
- Widen a type (`int` → `bigint`, `varchar(50)` → `text`).

## Risky changes

- Rename or drop a column: downstream queries break.
- Narrow a type or change units: silent data corruption.

## Strategies

- Read with an explicit schema rather than inferring it from the files.
- Delta Lake: `mergeSchema` for additive changes only, reviewed in a PR.
- Keep raw data untouched (bronze) so it can be reparsed with a new schema.
- Add schema checks in CI that compare the expected and actual columns.

## Migrations

For relational targets, keep versioned migration scripts and never edit one
that has already run in production.
