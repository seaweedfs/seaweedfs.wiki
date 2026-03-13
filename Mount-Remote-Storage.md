After [[Configure Remote Storage]], you will get a storage name `cloud1`.

## Mount a Remote Storage
Now you can run `remote.mount` in `weed shell`:
```
> remote.mount -h
Usage of remote.mount:
  -dir string
    	a directory in filer
  -nonempty
    	allows the mounting over a non-empty directory
  -remote string
    	a directory in remote storage, ex. <storageName>/<bucket>/path/to/dir
  -metadataStrategy string
    	lazy: skip upfront metadata pull; eager: full metadata pull (default "eager")
  -listingCacheTTL int
    	seconds to cache remote directory listings (0 = disabled)

> help remote.mount
  remote.mount	# mount remote storage and pull its metadata

	# assume a remote storage is configured to name "s3_1"
	remote.configure -name=cloud1 -type=s3 -s3.access_key=xyz -s3.secret_key=yyy

	# mount and pull one bucket (eager metadata pull, the default)
	remote.mount -dir=/xxx -remote=cloud1/bucket
	# mount and pull one directory in the bucket
	remote.mount -dir=/xxx -remote=cloud1/bucket/dir1

	# lazy mount: skip upfront metadata pull, fetch on demand
	remote.mount -dir=/xxx -remote=cloud1/bucket -metadataStrategy=lazy
	# lazy mount with on-demand directory listing cached for 5 minutes
	remote.mount -dir=/xxx -remote=cloud1/bucket -metadataStrategy=lazy -listingCacheTTL=300

	# after mount, start a separate process to write updates to remote storage
	weed filer.remote.sync -filer=<filerHost>:<filerPort> -dir=/xxx

```

With `remote.mount`, you can mount one bucket or any directory in the bucket.

## Metadata Strategies

The `-metadataStrategy` flag controls how metadata is cached when mounting:

### Eager (default)

```
remote.mount -dir=/xxx -remote=cloud1/bucket
remote.mount -dir=/xxx -remote=cloud1/bucket -metadataStrategy=eager
```

Pulls down **all** metadata from the remote storage at mount time. All subsequent metadata operations (listing, stat, etc.) read from the local filer store with no remote API calls.

Best for: buckets with a manageable number of objects where you want instant local access.

### Lazy

```
remote.mount -dir=/xxx -remote=cloud1/bucket -metadataStrategy=lazy
```

Skips the upfront metadata pull. Individual file metadata is fetched on demand when a file is first accessed (stat, read, etc.) and cached locally.

Best for: very large buckets where pulling all metadata upfront would be too slow or expensive.

### Lazy with Directory Listing Cache

```
remote.mount -dir=/xxx -remote=cloud1/bucket -metadataStrategy=lazy -listingCacheTTL=300
```

With `-listingCacheTTL=<seconds>`, directory listings (`ls`, S3 `ListObjects`) will automatically fetch from remote and cache results. The cached listing expires after the specified TTL, at which point the next listing triggers a fresh remote fetch.

This can also be used with eager mounts to keep listings up-to-date when remote data changes over time.

| Strategy | Upfront cost | File access | Directory listing | Stale data |
|----------|-------------|-------------|-------------------|------------|
| Eager | High (pulls all metadata) | Instant | Instant | Use `remote.meta.sync` |
| Lazy | None | First access fetches | Empty without `-listingCacheTTL` | TTL-based refresh |
| Lazy + listingCacheTTL | None | First access fetches | Auto-fetched, cached per TTL | Auto-refreshed |

`remote.unmount` will drop all local metadata and cached file content.

### Repeatedly Update Metadata

Sometimes the data on the cloud changes and local metadata becomes stale. To `unmount` first and `mount` again can work but is costly, since all data has to be cached again.

To refresh the metadata changes, you can run this on the mounted directory or any sub directories, e.g.:
```
	remote.meta.sync -dir=/xxx
	remote.meta.sync -dir=/xxx/sub/dir
```
This will update local metadata accordingly and still keep file contents that are not changed.

If the data on the cloud changes often, you can create a cronjob to run it. Or you can add this command to the admin scripts defined in `master.toml`, to run it regularly.

With `-listingCacheTTL`, directory listings refresh automatically, reducing the need for manual `remote.meta.sync` for listing purposes.

## Write Back Changes to Remote Storage

If the mounted directory is only for reading, you can skip this step.

If local changes need to be synchronized to the cloud storage, you have two options:

### Option 1: Continuous Sync with `weed filer.remote.sync`

For **continuous, real-time synchronization**, start a separate process `weed filer.remote.sync -dir=xxx`. This process will listen to filer change events and write any changes back to the remote storage automatically.

```
weed filer.remote.sync -filer=<filerHost>:<filerPort> -dir=xxx
```

The process is designed to be worry-free. It should automatically resume if stopped, and can reconnect automatically.

**Use this when:**
- You need real-time synchronization of all changes
- Files are being continuously created, modified, or deleted
- You want automatic background synchronization

### Option 2: On-Demand Sync with `remote.copy.local`

For **on-demand, batch synchronization** of local-only files, use the `remote.copy.local` command in `weed shell`. This is useful for one-time or scheduled backups.

**Use this when:**
- You have existing local files that were never synced to remote
- You deleted filer logs and need to re-sync existing files
- You want to run periodic batch backups via cron
- You need fine-grained control over which files to sync (using filters)


## Copy Local-Only Files to Remote

The `remote.copy.local` command synchronizes local-only files to remote storage. This is useful when you have files that were created locally and need to be backed up to remote storage.

```
> help remote.copy.local
  remote.copy.local	# copy local-only files to remote storage for mounted directories

	# copy all local-only files in a mounted directory to remote
	remote.copy.local -dir=/xxx

	# copy with filters
	remote.copy.local -dir=/xxx/some/sub/dir -include=*.pdf
	remote.copy.local -dir=/xxx/some/sub/dir -exclude=*.txt
	remote.copy.local -minSize=1024000    # copy files larger than 100K
	remote.copy.local -maxSize=10240000   # copy files smaller than 10MB

	# force update even if remote file exists
	remote.copy.local -dir=/xxx -forceUpdate=true

	# dry run to see what would be copied
	remote.copy.local -dir=/xxx -dryRun=true

	This command only copies files that don't have remote entries yet.
	Files that are already synchronized with remote storage are skipped.

	The actual data copying goes through volume servers in parallel.
```

## Command Comparison

Here's a comprehensive comparison of remote storage synchronization and caching commands:

### Global Command Comparison

| Feature | `weed filer.remote.sync` | `remote.copy.local` | `remote.cache` | `remote.uncache` |
|---------|-------------------------|---------------------|----------------|------------------|
| **Type** | Long-running daemon | Shell command (batch) | Shell command (batch) | Shell command (batch) |
| **Purpose** | Continuous sync (Local → Remote) | Backup local-only files (Local → Remote) | Download to local cache (Remote → Local) | Free up local storage (Local → Delete) |
| **Data Flow** | Bidirectional (metadata) | Local → Remote | Remote → Local | Local → (Deleted) |
| **Trigger** | Automatic (file events) | Manual / Cron | Manual / Cron | Manual / Cron |
| **File Scope** | All changes | Local-only files | Files on remote | Cached files |
| **Filters** | None (syncs all) | Yes (`include`/`exclude`) | Yes (`include`/`exclude`) | Yes (`include`/`exclude`) |
| **Force** | Automatic | `-forceUpdate` | N/A | N/A |
| **Dry Run** | No | `-dryRun` | `-dryRun` | `-dryRun` |
| **Use Case** | Active writes, consistency | Backups, recovery | Warm-up, pre-fetching | Save disk space |



### Typical Workflow

1. **Mount remote storage**: `remote.mount -dir=/buckets/mybucket -remote=s3_1/bucket`
2. **Start continuous sync** (optional): `weed filer.remote.sync -filer=localhost:8888 -dir=/buckets/mybucket`
3. **Create local files**: Write files directly to `/buckets/mybucket/`
4. **Batch backup** (if not using filer.remote.sync): `remote.copy.local -dir=/buckets/mybucket`
5. **Free up space**: `remote.uncache -dir=/buckets/mybucket -minSize=10240000`
6. **Warm up cache**: `remote.cache -dir=/buckets/mybucket -include=*.pdf`


## Unmount a Remote Storage

Similarly, running `remote.unmount -dir=xxx` can unmount a remote storage. However, this means all cached data and metadata will be deleted.
And if `weed filer.remote.sync -filer=<filerHost>:<filerPort> -dir=xxx` was not run, the local updates have not been uploaded to the remote storage, so these local updates will be lost.

The `weed filer.remote.sync` will stop as soon as it sees the directory is unmounted. So the local deletion will not propagate back to the cloud, avoiding possible data loss.

