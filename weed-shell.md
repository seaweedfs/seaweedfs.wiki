`weed shell` starts an interactive console to do some maintenance operations.

```
$ weed shell
> help
Type:	"help <command>" for help on <command>. Most commands support "<command> -h" also for options. 
  cluster.check                 	# check current cluster network connectivity 
  cluster.ps                    	# check current cluster process status 
  cluster.raft.add              	# add a server to the raft cluster 
  cluster.raft.transferLeader   	# transfer raft leadership to another master server 
  cluster.raft.ps               	# check current raft cluster status 
  cluster.raft.remove           	# remove a server from the raft cluster 
  cluster.status                	# outputs a quick overview of the cluster status 
  collection.delete             	# delete specified collection 
  collection.list               	# list all collections 
  ec.balance                    	# balance all ec shards among all racks and volume servers 
  ec.check.replication          	# check EC volumes for under- or over-replicated shards 
  ec.decode                     	# decode a erasure coded volume into a normal volume 
  ec.encode                     	# apply erasure coding to a volume 
  ec.rebuild                    	# find and rebuild missing ec shards among volume servers 
  ec.scrub                      	# scrubs EC volume contents on volume servers. 
  ec.shard.unmount              	# Unmounts, and optionally deletes, EC volume shards. 
  fs.cat                        	# stream the file content on to the screen 
  fs.cd                         	# change directory to a directory /path/to/dir 
  fs.configure                  	# configure and apply storage options for each location 
  fs.distributeChunks           	# redistribute file chunks evenly across volume server nodes 
  fs.du                         	# show disk usage 
  fs.log.purge                  	# purge filer logs 
  fs.ls                         	# list all files under a directory 
  fs.mergeVolumes               	# re-locate chunks into target volumes and try to clear lighter volumes. 
  fs.meta.cat                   	# print out the meta data content for a file or directory 
  fs.meta.changeVolumeId        	# change volume id in existing metadata. 
  fs.meta.load                  	# load saved filer meta data to restore the directory and file structure 
  fs.meta.notify                	# recursively send directory and file meta data to notification message queue 
  fs.meta.save                  	# save all directory and file meta data to a local file for metadata backup. 
  fs.meta.token                 	# mint a read-only token for metadata subscriptions under path prefixes 
  fs.mkdir                      	# create a directory 
  fs.mv                         	# move or rename a file or a folder 
  fs.pwd                        	# print out current directory 
  fs.rm                         	# remove file and directory entries 
  fs.tree                       	# recursively list all files under a directory 
  fs.verify                     	# recursively verify all files under a directory 
  unlock                        	# unlock the cluster-wide lock 
  lock                          	# lock in order to exclusively manage the cluster 
  mount.configure               	# configure the mount on current server 
  mq.balance                    	# balance topic partitions 
  mq.topic.compact              	# compact the topic storage into parquet format 
  mq.topic.configure            	# configure a topic with a given name 
  mq.topic.describe             	# describe a topic 
  mq.topic.list                 	# print out all topics 
  mq.topic.truncate             	# clear all data from a topic while preserving topic structure 
  remote.cache                  	# comprehensive synchronization and caching between local and remote storage 
  remote.configure              	# remote storage configuration 
  remote.copy.local             	# copy local files to remote storage 
  remote.meta.sync              	# synchronize the local file meta data with the remote file metadata 
  remote.mount                  	# mount remote storage and optionally pull its metadata 
  remote.mount.buckets          	# mount all buckets in remote storage and pull its metadata 
  remote.uncache                	# keep the metadata but remote cache the file content for mounted directories or files 
  remote.unmount                	# unmount remote storage 
  s3.accesskey.create           	# create an additional access key for an S3 IAM user 
  s3.accesskey.delete           	# delete an access key from an S3 IAM user 
  s3.accesskey.list             	# list access keys for an S3 IAM user 
  s3.accesskey.rotate           	# rotate an access key for an S3 IAM user 
  s3.anonymous.get              	# show anonymous access for a bucket 
  s3.anonymous.list             	# list all buckets with anonymous access 
  s3.anonymous.set              	# set anonymous (public) access on a bucket 
  s3.bucket.allowEmptyFolders   	# view or toggle whether a bucket keeps empty folders 
  s3.bucket.create              	# create a bucket with a given name 
  s3.bucket.delete              	# delete a bucket by a given name 
  s3.bucket.lifecycle.fastpath  	# view or toggle the per-bucket lifecycle TTL fast path 
  s3.bucket.list                	# list all buckets 
  s3.bucket.lock                	# view or enable Object Lock for an S3 bucket 
  s3.bucket.owner               	# view or change the owner of an S3 bucket 
  s3.bucket.quota               	# set/remove/enable/disable quota for a bucket 
  s3.bucket.quota.enforce       	# check quota for all buckets, make the bucket read only if over the limit 
  s3.bucket.versioning          	# view or update S3 bucket versioning configuration 
  s3.circuitBreaker             	# configure and apply s3 circuit breaker options for each bucket 
  s3.clean.uploads              	# clean up stale multipart uploads 
  s3.config.show                	# show a summary of the current S3 IAM configuration 
  s3.group.add-user             	# add a user to an S3 IAM group 
  s3.group.create               	# create an S3 IAM group 
  s3.group.delete               	# delete an S3 IAM group 
  s3.group.list                 	# list S3 IAM groups 
  s3.group.remove-user          	# remove a user from an S3 IAM group 
  s3.group.show                 	# show details of an S3 IAM group 
  s3.iam.export                 	# export the full S3 IAM configuration as JSON 
  s3.iam.import                 	# import S3 IAM configuration from a JSON file 
  s3.lifecycle.run-shard        	# manually run one daily-replay pass for the given shards 
  s3.policy                     	# manage s3 policies 
  s3.policy.attach              	# attach a policy to an S3 IAM user 
  s3.policy.detach              	# detach a policy from an S3 IAM user 
  s3.serviceaccount.create      	# create a service account for an S3 IAM user 
  s3.serviceaccount.delete      	# delete a service account 
  s3.serviceaccount.list        	# list service accounts 
  s3.serviceaccount.show        	# show details of a service account 
  s3.user.create                	# create an S3 IAM user 
  s3.user.delete                	# delete an S3 IAM user 
  s3.user.disable               	# disable an S3 IAM user 
  s3.user.enable                	# enable a disabled S3 IAM user 
  s3.user.list                  	# list S3 IAM users 
  s3.user.provision             	# create a user with a bucket policy in one step 
  s3.user.show                  	# show details of an S3 IAM user 
  s3.versions.audit             	# audit .versions/ directories under a prefix for stranded pointer/missing-file state 
  s3tables.bucket               	# manage s3tables table buckets 
  s3tables.namespace            	# manage s3tables namespaces 
  s3tables.table                	# manage s3tables tables 
  s3tables.tag                  	# manage s3tables tags 
  sleep                         	# sleep for N seconds (useful to simulate long running jobs) 
  volume.balance                	# balance all volumes among volume servers 
  volume.check.disk             	# check all replicated volumes to find and fix inconsistencies. It is optional and resource intensive. 
  volume.check.duplicate_ids    	# find volume ids registered under more than one layout 
  volume.configure.replication  	# change volume replication value 
  volume.copy                   	# copy a volume from one volume server to another volume server 
  volume.delete                 	# delete a live volume from one volume server 
  volume.deleteEmpty            	# delete empty volumes from all volume servers 
  volume.fix.replication        	# add or remove replicas to volumes that are missing replicas or over-replicated 
  volume.fsck                   	# check all volumes to find entries not used by the filer. It is optional and resource intensive. 
  volume.grow                   	# grow volumes 
  volume.growth.resume          	# resume volume growth frozen after detected master state loss 
  volume.list                   	# list all volumes 
  volume.mark                   	# Mark volume writable or readonly from one volume server, or all volume replicas in one collection 
  volume.merge                  	# merge replicas for a volume id in timestamp order into a fresh copy 
  volume.mount                  	# mount a volume from one volume server 
  volume.move                   	# move a live volume from one volume server to another volume server 
  volume.scrub                  	# scrubs volume contents on volume servers. 
  volumeServer.evacuate         	# move out all data on a volume server 
  volumeServer.leave            	# stop a volume server from sending heartbeats to the master 
  volumeServer.state            	# query/update volume server state settings 
  volume.tier.compact           	# compact remote volumes to reclaim space on cloud storage 
  volume.tier.download          	# download the dat file of a volume from a remote tier 
  volume.tier.move              	# change a volume from one disk type or data center to another 
  volume.tier.upload            	# upload the dat file of a volume to a remote tier 
  volume.unmount                	# unmount a volume from one volume server 
  volume.vacuum                 	# compact volumes if deleted entries are more than the limit 
  volume.vacuum.disable         	# disable vacuuming request from Master, however volume.vacuum still works. 
  volume.vacuum.enable          	# enable vacuuming request from Master 
```

For example:
```
$ weed shell
> fs.du /objects
block:2715	logical size:  31895432	/objects
```

`fs.du -depth=N /dir` also prints the total of every directory down to N levels below `/dir`, like `du -d N`, in one walk. Each directory comes after the directories below it, siblings by name, and the total of `/dir` comes last:
```
> fs.du -depth=1 /buckets
block: 812	logical size:  10485760	/buckets/logs
block:1903	logical size:  21409672	/buckets/media
block:2715	logical size:  31895432	/buckets
```

`fs.du -report [-depth=N] /dir` walks nothing: it prints what the `dir_usage` worker job keeps (see [[Directory Usage]]) of `/dir` and of the directories below it with totals of their own, down to N levels, and how old the totals are. A directory holding less than 1% of its bucket has no total of its own and counts toward the directory above it. For `/` and the buckets folder, the buckets add up, and the buckets with no totals yet are named.

Flags go before the path; `fs.du /buckets -depth=1` is refused. `fs.du` lists up to 10 directories at a time. If a directory cannot be listed in full, the totals are still printed, counting what was listed, and `fs.du` then fails with `the totals are incomplete`, naming the first such directory.

For most volume operations, you would need to prevent other possible concurrent operations. To do so, lock this way:
```
> lock
> volume.fix.replication -apply
> volume.mount ...
> ...
> unlock
```

Another example: sometimes one of your volume server may go down, and a new volume server is added. Here is the command you can run to fix volumes that are under replicated:

```
# check any volume that are under replicated, and there are servers that meet the replica placement requirement
# without -apply, the command only reports what it would do
$ echo "lock; volume.fix.replication ; unlock" | weed shell
Running in simulation mode. Use "-apply" option to apply the changes.
replicating volume 241 001 from localhost:8080 to dataNode 127.0.0.1:7823 ...

# found one, let's really do it
$ echo "lock; volume.fix.replication -apply ; unlock" | weed shell
replicating volume 241 001 from localhost:8080 to dataNode 127.0.0.1:7823 ...

# all volumes are replicated now, so the dry run reports nothing to fix
$ echo "lock; volume.fix.replication ; unlock" | weed shell
Running in simulation mode. Use "-apply" option to apply the changes.

```

# Check and Fix chunks replication
if use see in logs filechunk **2480,09a6290e6159aedd** Not Found:
```
I0212 22:22:56.666094 filechunk_manifest.go:197 read http://fast-volume-1:8080/2480,09a6290e6159aedd failed, err: http://fast-volume-1:8080/2480,09a6290e6159aedd?readDeleted=true: 404 Not Found
```
1. `volume.check.disk`
```
> lock; volume.check.disk -v -apply -slow -volumeId 2480 -nonRepairThreshold 1 -syncDeleted
load collection logs-data volume 2480 index size 2621232 from fast-volume-3:8080 ...
load collection logs-data volume 2480 index size 2621232 from fast-volume-1:8080 ...
volume 2480 fast-volume-1:8080 has 163827 entries, fast-volume-3:8080 missed 0 and partially deleted 0 entries
volume 2480 fast-volume-3:8080 has 163827 entries, fast-volume-1:8080 missed 0 and partially deleted 0 entries
```
2. `volume.fsck`
Search for files that are in the filer, but there are no chunks on the volume servers
```
lock;volume.fsck -findMissingChunksInFiler -verifyNeedles -collection logs-data -volumeId 2480 -v
checking directory /buckets/logs-data/2023-02-13
total 128 directories, 5148091 files
find missing file chunks in dataNodeId fast-volume-1:8080 volume 2480 ...
/buckets/logs-data/2022-10-10/39228128_2022-10-10.log
find missing file chunks in dataNodeId fast-volume-3:8080 volume 2480 ...
/buckets/logs-data/2022-10-10/39228128_2022-10-10.log
```

A normal volume is checked on each of its replicas, as above. An erasure coded volume is checked once, under one of its shard holders, against its `.ecx` less every needle that any shard holder has deleted (its `.ecj` and its own `.ecx`). Shards left over from an earlier encode are not used. If the index or delete journal of a shard holder cannot be read, `volume.fsck` fails before it reports or purges anything.

Find the chunk id **2480,09a6290e6159aedd**:
```
> fs.meta.cat /buckets/logs-data/2022-10-10/39228128_2022-10-10.log
{
  "name":  "39228128_2022-10-10.log",
  "isDirectory":  false,
  "chunks":  [
    {
      "fileId":  "2480,09a6290e6159aedd",
      "offset":  "0",
      "size":  "3884",
      "modifiedTsNs":  "1665409412570272776",
      "eTag":  "O5jilriNGhfJRBCCs+yU4g==",
      "sourceFileId":  "",
      "fid":  {
        "volumeId":  2480,
        "fileKey":  "161884430",
        "cookie":  1633267421
      },
      "sourceFid":  null,
      "cipherKey":  "",
      "isCompressed":  false,
      "isChunkManifest":  false
    }
  ],
  "attributes":  {
    "fileSize":  "3884",
    "mtime":  "1665409412",
    "fileMode":  504,
    "uid":  0,
    "gid":  0,
    "crtime":  "1665409412",
    "mime":  "",
    "ttlSec":  0,
    "userName":  "",
    "groupName":  [],
    "symlinkTarget":  "",
    "md5":  "",
    "rdev":  0,
    "inode":  "0"
  },
  "extended":  {},
  "hardLinkId":  "",
  "hardLinkCounter":  0,
  "content":  "",
  "remoteEntry":  null,
  "quota":  "0"
}chunks 1 meta size: 124 gzip:152
```

3. `fs.verify`
Check the status of all chunks uploaded in the last hour:
```
fs.verify -v -modifyTimeAgo 1h
...
total 807944 directories, 121461080 files
verified 53218 files, error 0 files, pruned 0 entries
```

In this case, you need a local incremental backup via [asynchronous replication](https://github.com/seaweedfs/seaweedfs/wiki/Async-Backup).

# Scrub EC volumes for bitrot

`ec.scrub` verifies erasure-coded shards on the volume servers. The `-mode checksum` flag compares each shard against its `.ecsum` checksum sidecar, which is the only path that exercises cold parity shards (never read during normal serving).

```
> ec.scrub -mode checksum
> ec.scrub -mode checksum -volumeId 7 -node 127.0.0.1:8080
```

It is read-only and never deletes anything. A flagged shard is arbitrated by Reed-Solomon before being reported, so a stale sidecar block cannot cause a healthy shard to be flagged. See [[EC Bitrot Detection]].

With `-volumeId` and no `-node`, `ec.scrub` and `volume.scrub` ask only the volume servers that hold those volumes, and each server only for the ids it holds. An id the master does not list is refused before anything is scrubbed. With `-node`, the named servers are asked for the ids as given.

# S3 IAM Management

The shell provides a set of composable commands for managing S3 users, policies, credentials, service accounts, and anonymous access.

### Common workflow: create a user with a bucket policy

```
> s3.policy -put -name=photos-rw -file=photos-policy.json
> s3.user.create -name alice
{"name":"alice","access_key":"AKID..."}
> s3.policy.attach -policy photos-rw -user alice
{"policy":"photos-rw","user":"alice"}
```

The secret key is printed to stderr only (not in the JSON output).

Or use the one-step convenience command:
```
> s3.user.provision -name alice -bucket photos -role readwrite
{"name":"alice","access_key":"AKID...","policy":"photos-alice-readwrite"}
```

Roles: `readonly`, `readwrite`, `admin`. The bucket must be a literal name (no wildcards).
If the user already exists, the command skips user creation and attaches the new policy to the existing user (no new credentials are printed).

### Manage credentials
```
> s3.accesskey.create -user alice
> s3.accesskey.list -user alice
> s3.accesskey.rotate -user alice -access_key AKID...
> s3.accesskey.delete -user alice -access_key AKID...
```

### Manage anonymous (public) bucket access
```
> s3.anonymous.set -bucket photos -access Read,List
> s3.anonymous.get -bucket photos
> s3.anonymous.list
```

Actions are validated and case-insensitive (`read` and `Read` both work).
Supported actions: Read, ReadAcp, Write, WriteAcp, List, Tagging, Admin. Use `-access none` to remove anonymous access.

### Manage service accounts
```
> s3.serviceaccount.create -user alice -description "CI pipeline" -actions Read,List
> s3.serviceaccount.create -user alice -expiry 24h
> s3.serviceaccount.list -user alice
> s3.serviceaccount.show -id sa:alice:<uuid>
> s3.serviceaccount.delete -id sa:alice:<uuid>
```

Service account IDs use the form `sa:<parent-user>:<uuid>` (e.g.
`sa:alice:123e4567e89b12d3a456426614174000`). Copy the ID printed by
`s3.serviceaccount.create` or `s3.serviceaccount.list`.

Actions are validated (Read, ReadAcp, Write, WriteAcp, List, Tagging, Admin).
Use `-expiry` for time-limited credentials (must be positive; 0 = no expiration).

### User lifecycle
```
> s3.user.list
> s3.user.show -name alice
> s3.user.disable -name alice
> s3.user.enable -name alice
> s3.user.delete -name alice
```

`s3.user.delete` refuses while the user still has service accounts, and lists them so you can remove them first with `s3.serviceaccount.delete`. This matches the admin UI and the IAM API. Deleting a user also removes the user's inline policies and group memberships.

### Backup and restore IAM state
```
> s3.iam.export -file iam-backup.json
> s3.iam.import -file iam-backup.json -apply
> s3.config.show
```

`s3.iam.export -file` writes with mode 0600 to protect credentials.
`s3.iam.import` requires `-apply` since it overwrites the entire IAM configuration.

The export includes the managed policies. The import writes them before the users, service accounts and groups, and keeps the policies that the file does not list, so a backup made before policies were exported does not delete any. The import checks every policy name and document first and refuses the whole file, before writing anything, if a policy is one the S3 gateway would not load (for example an empty `Statement`). Inline user policies are not included in the export. `s3.config.show` lists the managed policies too.

# Scripting with weed shell

When stdin or stdout is piped, `weed shell` automatically suppresses the `> ` prompt and informational logs, making it easy to use in scripts and parse output with tools like `jq`.

### Heredoc for multiline commands
```bash
weed shell << EOF
lock
volume.fix.replication -n
unlock
EOF
```

### Pipe JSON output to jq
```bash
echo "s3.user.list" | weed shell | jq '.[] | select(.keys > 0)'
```

### Debug mode
Use `-debug` to re-enable informational logs on stderr:
```bash
echo "s3.user.list" | weed shell -debug 2>shell.log | jq
```

# One more trick
You can skip the "fs." prefix, for all "fs.*" commands:
```
> fs.ls
dd.dat
topics
> ls
dd.dat
topics
> ls -al topics
drwxr-xr-x   0 chrislu staff      0 /topics/.system
total 1

> fs.du
block: 515	logical size:10039099653	/
> du
block: 515	logical size:10039099653	/
```

# Run from Docker Image
`weed shell` commands can also be run via the docker image, allowing an operator to perform maintenance commands.

```
docker run \
  --rm \
  --network host \
  -e SHELL_FILER=localhost:8888 \
  -e SHELL_MASTER=localhost:9333 \
  chrislusf/seaweedfs \
  "shell" \
  "fs.configure -locationPrefix=/buckets/foo -volumeGrowthCount=3 -replication=002 -apply"
```

Here `shell` selects the [Docker image entrypoint](https://github.com/seaweedfs/seaweedfs/blob/master/docker/entrypoint.sh), which pipes the arguments into `weed shell`. `SHELL_CLUSTER`, `SHELL_FILER_GROUP` and `SHELL_OPTIONS` are also passed through when set.

The arguments are `fs.configure -locationPrefix=/buckets/foo -volumeGrowthCount=3 -replication=002 -apply`
