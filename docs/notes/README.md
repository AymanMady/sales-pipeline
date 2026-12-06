# Engineering notes

Short reference notes on the data-engineering practices applied (or worth
applying) in this project. Each note is self-contained.

- [Data quality dimensions](data-quality-dimensions.md) — what to test and how
- [Orchestration best practices](orchestration-best-practices.md) — designing DAGs that are easy to operate
- [Late-arriving data](late-arriving-data.md) — event time, watermarks and corrections
- [Upserts](upserts.md) — insert new rows and update existing ones in one statement
- [Data lineage](data-lineage.md) — knowing where each dataset comes from and what it feeds
- [Table grain](table-grain.md) — declare what one row means before writing any SQL
- [Null handling](null-handling.md) — the traps of missing values in SQL
- [Docker troubleshooting](docker-troubleshooting.md) — fixes for common local environment issues
- [Schema evolution](schema-evolution.md) — handling column changes without breaking pipelines
- [Data contracts](data-contracts.md) — agreeing on schema and semantics with producers
- [Data retention](data-retention.md) — how long each layer keeps data
- [Retries and backoff](retries-and-backoff.md) — recovering from transient failures
- [dbt tests](dbt-tests.md) — generic, singular and unit tests and where to put them
- [Secrets management](secrets-management.md) — keeping credentials out of the repository
- [Incremental loading](incremental-loading.md) — high-water marks and their pitfalls
- [Star schema vs one big table](star-schema-vs-obt.md) — choosing a model for analytics
- [Kafka partition keys](kafka-partition-keys.md) — choosing the message key decides ordering and load balance
- [Incident runbook](incident-runbook.md) — steps to follow when the pipeline fails
- [Pinning dependencies](pinning-dependencies.md) — reproducible environments for pipelines
- [Spark shuffles and data skew](spark-shuffle-and-skew.md) — why wide transformations are expensive and how to fix skew
- [Consumer lag](consumer-lag.md) — the main health signal of a streaming consumer
- [Pipeline observability](pipeline-observability.md) — metrics worth tracking for every job
