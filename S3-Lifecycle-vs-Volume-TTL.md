# S3 Lifecycle vs Volume TTL

SeaweedFS has two independent ways to make objects expire. They look interchangeable — both can be expressed as "delete files after N days" — but they reclaim disk differently, honor later policy changes differently, and behave differently on versioned buckets. Picking the wrong one is the usual cause of "I set expiration but disk space was never reclaimed."

This page explains both mechanisms and the opt-in fast path that bridges them.

## The two mechanisms

| | Volume TTL | S3 Lifecycle expiration (default) |
|---|---|---|
| Set by | `fs.configure -ttl`, `/dir/assign?ttl=` | `PutBucketLifecycleConfiguration` |
| Granularity | whole TTL volume | per object |
| How disk is reclaimed | the entire volume is dropped once its newest file expires | per-object delete, then volume vacuum |
| Honors a later policy change | No — the clock is baked in at write time | Yes — the worker re-evaluates the current rules each pass |
| Versioned buckets | not version-aware (expires everything as a unit) | full S3 semantics — delete markers, noncurrent expiration |
| Object Lock aware | No | Yes — locked objects are skipped, never deleted early |
| Latency | bounded by volume-expiry granularity | bounded by worker cadence (default up to 24h) |

The key distinction: **volume TTL is a write-time, whole-volume property; S3 lifecycle is a continuously re-evaluated, per-object policy.**

## Volume TTL

The TTL is associated with the *volume*, not just the file. Files with the same TTL land in the same TTL volumes, and the volume server drops the entire volume once its newest file's expiry passes — no per-file delete, no vacuum needed. It is set per directory/collection with `fs.configure -ttl 20d`, or per write with `assign?ttl=`.

This is extremely cheap to reclaim, but it is **not S3-aware**: no delete markers, no per-object rules, no Object Lock checks, and disk is freed only when the *whole* volume ages out. See [[Store file with a Time To Live]].

## S3 lifecycle expiration (default)

`PutBucketLifecycleConfiguration` rules are evaluated by the lifecycle worker (a scheduled job). It issues real per-object deletes that honor the *current* policy, and ordinary volume vacuum reclaims the space. This path is S3-correct:

- `Expiration.Days` on a versioned bucket inserts a delete marker rather than destroying the object.
- `NoncurrentVersionExpiration` removes superseded versions; `ExpiredObjectDeleteMarker` sweeps orphaned markers.
- Objects under retention or legal hold are skipped.

See [[S3 Lifecycle]] and the [Operator Guide](S3-Lifecycle-Operator-Guide).

## The TTL fast path (opt-in, off by default)

The fast path bridges the two: when enabled on a bucket, an `Expiration.Days` rule is stamped as a **volume TTL at PutObject time**. Disk is then reclaimed by dropping the volume (like volume TTL), and the worker still removes the filer entry but takes a *metadata-only* delete — it skips the per-chunk delete RPCs because the volume reclaims the bytes itself.

It is **off by default** because a volume TTL is irreversible once written:

- Removing or lengthening the rule later cannot un-expire already-written objects. The default worker path can — it re-reads the policy every pass.
- Until a TTL volume fully ages out, its dead bytes sit there showing **zero deleted bytes** and zero vacuum activity. That is the usual "lifecycle ran but disk wasn't reclaimed" symptom.

When enabled, the fast path still only applies where it is safe — the rest fall back to the worker:

- non-versioned and non-Object-Lock buckets only (a unit-expiring TTL volume would destroy noncurrent versions);
- `Expiration.Days` rules only, with prefix and size filters (tag filters are excluded — tags can change after the write while the volume TTL cannot);
- rules short enough to fit the volume TTL field (very long horizons defer to the worker).

### Enabling and disabling

```text
weed shell -master <host:port>
> s3.bucket.lifecycle.fastpath -name my-bucket            # show current setting
> s3.bucket.lifecycle.fastpath -name my-bucket -enable
> s3.bucket.lifecycle.fastpath -name my-bucket -disable
```

The flag is stored in the bucket's metadata and propagates to every S3 server via the meta-log subscription, so it takes effect without a restart. It only affects future writes: objects keep whatever TTL they carried at write time, so toggling it does not retroactively change already-stored objects.

## Which should I use?

- **Strict S3 semantics** — versioning, Object Lock, or the ability to change or remove the policy later: use the default lifecycle worker (fast path off).
- **High-churn, non-versioned data with a fixed retention** where you want the cheapest possible reclamation and accept that the TTL is irreversible per object: enable the fast path, or use a dedicated TTL collection via `fs.configure -ttl`.

## See also

- [[S3 Lifecycle]] — features, API, how the worker works
- [S3 Lifecycle Operator Guide](S3-Lifecycle-Operator-Guide) — config knobs and defaults
- [[Store file with a Time To Live]] — volume TTL in depth
- [[S3 Object Versioning]] and [[S3 Object Lock and Retention]] — why the fast path excludes these buckets
