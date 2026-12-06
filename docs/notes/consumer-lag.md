# Consumer lag

**Lag** is the number of messages between the latest offset of a partition and
the offset committed by the consumer group. It is the first metric to watch on
any streaming job.

## Reading it

```bash
kafka-consumer-groups --bootstrap-server localhost:9092 \
  --describe --group <group-id>
```

The `LAG` column is per partition; sum it for the group.

## Interpreting the trend

| Pattern | Likely cause |
|---|---|
| Flat, close to zero | healthy |
| Grows steadily | consumer slower than producers: scale out or optimise |
| Saw-tooth | batch consumer or long GC pauses |
| One partition only | hot key or a stuck consumer instance |
| Jumps to zero then grows | consumer restarted with `auto.offset.reset=latest`: data skipped |

## Alerting

Alert on lag expressed **in time** (age of the oldest unprocessed message)
rather than in messages: 10,000 messages can be one second or one hour
depending on traffic.
