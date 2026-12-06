# Spark shuffles and data skew

A **shuffle** redistributes rows across executors so that rows with the same key
end up together. `groupBy`, `join`, `distinct`, `repartition` and window
functions with `partitionBy` all trigger one. It writes to disk and goes over
the network: it is usually the most expensive part of a job.

## Reducing shuffles

- Filter and select columns **before** joins and aggregations.
- Broadcast small tables (see the join strategies note).
- Avoid `repartition()` when `coalesce()` (no shuffle) is enough to reduce the
  number of output files.

## Spotting skew

In the Spark UI, open the stage and compare task durations: if the max is 10x
the median, one key holds most of the data.

## Fixing skew

- Enable adaptive query execution (Spark 3+):
  `spark.sql.adaptive.enabled=true` and
  `spark.sql.adaptive.skewJoin.enabled=true`.
- **Salting**: add a random suffix `0..N-1` to the hot key on the large side,
  explode the small side N times, join, then drop the salt.
- Handle the hot key separately and `union` the results.

## Shuffle partitions

`spark.sql.shuffle.partitions` defaults to 200. Too many on small data creates
tiny tasks; too few on large data creates spills. With AQE, set it high and let
`coalescePartitions` merge them.
