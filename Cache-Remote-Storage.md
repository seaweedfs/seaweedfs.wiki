After [[Mount Remote Storage]], you can already read or write files in the mounted directory.

However, sometimes you want to have a command to warm up the file content directly, instead of lazy cache.

And sometimes you may want to reduce local storage usage, to `uncache` the file content.

## Cache Mounted File Content
In `weed shell`, checkout `remote.cache` and `remote.uncache`:

```
> help remote.cache
  remote.cache	# cache the file content for mounted directories or files

	# assume a remote storage is configured to name "s3_1"
	remote.configure -name=s3_1 -type=s3 -s3.access_key=xxx -s3.secret_key=yyy
	# mount and pull one bucket
	remote.mount -dir=xxx -remote=s3_1/bucket

	# after mount, run one of these command to cache the content of the files
	remote.cache                     # cache on all mounted directories
	remote.cache -dir=/xxx
	remote.cache -dir=/xxx/some/sub/dir
	remote.cache -dir=/xxx/some/sub/dir -include=*.pdf
	remote.cache -dir=/xxx/some/sub/dir -exclude=*.txt
	remote.cache -maxSize=1024000    # cache files smaller than 100K
	remote.cache -maxAge=3600        # cache files less than 1 hour old

	This is designed to run regularly. So you can add it to some cronjob.
	If a file is already synchronized with the remote copy, the file will be skipped to avoid unnecessary copy.

	The actual data copying goes through volume severs in parallel.

> help remote.uncache
  remote.uncache	# keep the metadata but remote cache the file content for mounted directories or files

	This is designed to run regularly. So you can add it to some cronjob.
	If a file is not synchronized with the remote copy, the file will be skipped to avoid loss of data.

	remote.uncache                     # uncache on all mounted directories
	remote.uncache -dir=/xxx
	remote.uncache -dir=/xxx/some/sub/dir
	remote.uncache -dir=/xxx/some/sub/dir -include=*.pdf
	remote.uncache -dir=/xxx/some/sub/dir -exclude=*.txt
	remote.uncache -minSize=1024000    # uncache files larger than 100K
	remote.uncache -minAge=3600        # uncache files older than 1 hour

```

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

Here's a comparison of the three main remote storage commands:

| Feature | `remote.cache` | `remote.uncache` | `remote.copy.local` |
|---------|---------------|------------------|---------------------|
| **Purpose** | Download files from remote to local cache | Remove local cache, keep metadata | Upload local-only files to remote |
| **Data Flow** | Remote → Local | Local → (delete) | Local → Remote |
| **When to Use** | Warm up cache, pre-fetch data | Free up local storage | Backup local files to remote |
| **File Selection** | Files in remote storage | Cached files | Local-only files (no remote entry) |
| **Skips Files** | Already cached files | Files not in remote | Files already in remote |
| **Force Option** | N/A | N/A | `-forceUpdate` to overwrite remote |
| **Common Filters** | `-include`, `-exclude`, `-maxSize`, `-maxAge` | `-include`, `-exclude`, `-minSize`, `-minAge` | `-include`, `-exclude`, `-minSize`, `-maxSize` |
| **Dry Run** | `-dryRun` | `-dryRun` | `-dryRun` |
| **Use Case Example** | Cache frequently accessed files | Uncache old/large files to save space | Upload newly created local files |

### Typical Workflow

1. **Mount remote storage**: `remote.mount -dir=/buckets/mybucket -remote=s3_1/bucket`
2. **Create local files**: Write files directly to `/buckets/mybucket/`
3. **Backup to remote**: `remote.copy.local -dir=/buckets/mybucket` (uploads local-only files)
4. **Free up space**: `remote.uncache -dir=/buckets/mybucket -minSize=10240000` (remove large files from cache)
5. **Warm up cache**: `remote.cache -dir=/buckets/mybucket -include=*.pdf` (pre-fetch PDFs)

## Note

If you want some more flexibility to decide which file to cache or uncache, please help to send a PR.
