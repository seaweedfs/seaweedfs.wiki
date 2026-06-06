# S3 Lifecycle vs Volume TTL

SeaweedFS has two independent ways to expire objects. Both read as "delete after N days," but they reclaim disk differently and honor later policy changes differently — picking the wrong one is the usual cause of "expiration ran but disk was never freed."

| | Volume TTL | S3 Lifecycle (default) |
|---|---|---|
| Set by | `fs.configure -ttl`, `assign?ttl=` | `PutBucketLifecycleConfiguration` |
| Granularity | whole TTL volume | per object |
| Reclaims disk | drops the whole volume once its newest file expires | per-object delete, then volume vacuum |
| Honors a later policy change | No — clock baked in at write time | Yes — worker re-evaluates current rules each pass |
| Versioned buckets | not version-aware (expires as a unit) | full S3 semantics (delete markers, noncurrent) |
| Object Lock aware | No | Yes — locked objects skipped |
| Latency | volume-expiry granularity | worker cadence (default up to 24h) |

In short: **volume TTL is a write-time, whole-volume property; S3 lifecycle is a continuously re-evaluated, per-object policy.** Volume TTL is the cheapest to reclaim but not S3-aware (see [[Store file with a Time To Live]]); lifecycle is S3-correct — delete markers, `NoncurrentVersionExpiration`, `ExpiredObjectDeleteMarker`, and it skips objects under retention or legal hold (see [[S3 Lifecycle]]).

## The TTL fast path (opt-in, off by default)

When enabled on a bucket, an `Expiration.Days` rule is stamped as a volume TTL at write time, so disk is reclaimed by dropping the volume instead of per-object deletes. It is **off by default** because that TTL is irreversible: removing or lengthening the rule later can't un-expire already-written objects, and dead bytes show zero deleted-byte accounting until the whole volume ages out — the usual "lifecycle ran but disk wasn't reclaimed" symptom. It applies only to non-versioned, non-Object-Lock buckets with prefix/size `Expiration.Days` rules; everything else falls back to the worker.

```text
weed shell -master <host:port>
> s3.bucket.lifecycle.fastpath -name my-bucket            # show
> s3.bucket.lifecycle.fastpath -name my-bucket -enable
> s3.bucket.lifecycle.fastpath -name my-bucket -disable
```

The flag lives in bucket metadata and propagates to all S3 servers without a restart; it affects only future writes.

## See also

[[S3 Lifecycle]] · [S3 Lifecycle Operator Guide](S3-Lifecycle-Operator-Guide) · [[Store file with a Time To Live]] · [[S3 Object Versioning]] · [[S3 Object Lock and Retention]]
