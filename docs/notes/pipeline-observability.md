# Pipeline observability

## Per run

- Status, start, end and duration.
- Rows read, written, rejected.
- Logical date processed and the code version (commit hash).

## Per dataset

- Freshness: time since the last successful load.
- Volume: row count compared with the trailing average.
- Schema: unexpected column changes.

## Alerts

Alert on symptoms users feel (stale or missing data), not on every retry.
A useful rule: alert when freshness exceeds the SLA or volume deviates by more
than three standard deviations.

## Logs

Use structured logs (JSON) with the run id on every line so one run can be
followed across tasks.
