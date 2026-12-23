# Fixing damaged volumes

Two commands rebuild volume indexes. `weed fix` handles a healthy `.dat` whose `.idx` is missing, stale or corrupt. `weed fix.recover` handles a `.dat` with a damaged region. Stop the volume server before running either one.

## weed fix

```
weed fix [-remoteFile=false] [-volumeId=234] [-collection=bigData] /tmp
```

`weed fix` scans the `.dat` files in the given folders and re-creates their `.idx`. Use it after copying volumes to another machine, after changing the needle version, or when an `.idx` is lost. On a damaged `.dat` it indexes only the needles before the first unreadable header or a record cut off by the end of the file, then exits non-zero. For those volumes use `weed fix.recover` instead.

- `-ecx` rebuilds a lost EC index (`.ecx`), and the `.vif` when that is missing, from the local `.ec##` shards. Missing shards are reconstructed from parity when enough survive.
- `-verifyCrc` reads every needle and indexes the ones whose data fails its CRC check as deleted. The exit status is non-zero if it found any.
- `-ignoreError` continues after a failed volume, or an EC shard file whose name holds no volume id, and writes what it could index. The exit status is still non-zero if any volume failed.
- `-remoteFile` reads the volume from remote storage instead of the local `.dat`. Copy the master's `master.toml` to this node at the path the master uses.
- `-volumeId` and `-collection` restrict the run. `-collection` takes the whole collection name, so `-collection=a` leaves the volumes of a collection `a_b` alone. `-includeDeleted` (default true) keeps deleted entries in the index.

## weed fix.recover

```
weed fix.recover [-volumeId=234] [-collection=bigData] [-dryRun] [-truncateTail] /data/dir | /data/dir/bigData_234.dat ...
```

The command reads every needle in the given files, or in all `.dat` files of the given folders, and checks its structure and CRC. On a damaged record it searches forward for the next record that verifies, reports the skipped region and continues, so one bad region does not hide the rest of the volume. The `.idx` is rebuilt from the verified needles only.

Damaged needles are reported with their offset, length and kind (zero-fill, garbage, or garbage followed by zeros), plus the file id of the header that was hit when that header is still readable. A key whose newest copy is damaged while an older copy is indexed gets a stale-version warning. The command does not repair data. Restore damaged needles from a replica.

| Flag | Default | Meaning |
| --- | --- | --- |
| `-dryRun` | false | Report only. Neither `.idx` nor `.dat` is touched, so you can use it to decide whether the volume is worth recovering or should be rebuilt from a replica. |
| `-truncateTail` | false | Cut the garbage after the last valid needle, so the load-time integrity check passes. A tail that is not all zeros is saved to `<dat>.tail.<offset>.bak` first. |
| `-maxNeedleSizeMB` | 64 | Largest needle payload accepted while searching for the next valid needle. A needle whose corrupted header claims more than this cannot be recovered. |
| `-ignoreError` | false | Report a volume that cannot be recovered and continue with the next one. |
| `-volumeId`, `-collection` | | Restrict the run to one volume or one collection. The collection name must match whole: `-collection=a` skips collection `a_b`. |
| `-includeDeleted` | true | Keep deleted entries in the rebuilt index. |

The exit status is non-zero when damage or a stale version was found, or when a volume could not be read.

### What changes on disk

- The rebuilt `.idx` is written next to the `.dat`. A volume server started with `-dir.idx` prefers an `.idx` next to the `.dat` over the one in that directory.
- The previous `.idx` is kept as `.idx.bak`, or as `.idx.bak.<timestamp>` when that name is taken.
- Stale `.ldb`, `.sdx` and `.rdb` caches next to the index are removed. The volume server rebuilds them on the next start.

### Volumes it refuses

- A volume with a `.cpc` compaction commit marker. Start the volume server once so it reconciles the interrupted vacuum, then run the command again.
- A volume on a remote tier.
- An erasure-coded layout.
