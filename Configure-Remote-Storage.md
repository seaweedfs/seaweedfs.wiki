# Supported Vendors

Here are a list of vendors supported. For other S3 compatible vendors, you can use just s3, but usually you may need to tweak these parameters:
```
remote.configure -name=cloud1 -type=s3 -s3.access_key=xxx -s3.secret_key=yyy -s3.endpoint=zzzzz -s3.force_path_style=true -s3.v4_signature=false
```

| Name | Type  | Note | Reference |
| -- | -- | -- | -- |
| AWS S3 | s3 | Can use access keys, or the AWS workload's identity (EC2 instance role, EKS IRSA, ECS task role). See [below](#aws-s3-without-access-keys) |  |
| Google Cloud Storage | gcs | Can use service account credentials json or application default credentials (ADC) | https://cloud.google.com/docs/authentication/getting-started |
| Azure Blob Storage | azure | Can use an account key, or Entra ID with a workload identity or managed identity. See [[Azure Blob Storage Authentication]] | https://docs.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage |
| Yandex Disk | yandex | A top-level folder under `-yandex.root` acts as the bucket. See [docs/remote-storage-yandex.md](https://github.com/seaweedfs/seaweedfs/blob/master/docs/remote-storage-yandex.md) | https://yandex.com/dev/disk-api/doc/en/ |
| BackBlaze | b2 | Endpoint format: `s3.[region]. backblazeb2.com` | https://help.backblaze.com/hc/en-us/articles/360047425453-Getting-Started-with-the-S3-Compatible-API |
| Wasabi | wasabi | Endpoint format: `s3.[region].wasabisys.com` | https://wasabi-support.zendesk.com/hc/en-us/articles/360015106031-What-are-the-service-URLs-for-Wasabi-s-different-storage-regions- |
| Storj | storj |  |  |
| Filebase | filebase |  |  |
| Aliyun 对象存储 OSS | aliyun | Endpoint format: `oss-[region]-aliyuncs.com` | https://help.aliyun.com/document_detail/31837.htm |
| Tencent 对象存储 COS | tencent | Endpoint format: `cos.[region].myqcloud.com` | https://cloud.tencent.com/document/product/436/6224 |
| Baidu 对象存储 BOS | baidu | Endpoint format: `s3.[region].bcebos.com` | https://cloud.baidu.com/doc/BOS/s/ojwvyq973 |


# Configure Remote Storage
Remote Storage should be configured first before being used.

Run `remote.configure` in `weed shell`:
```
> help remote.configure
  remote.configure	# remote storage configuration

	# see the current configurations
	remote.configure

	# set or update a configuration
        # storage class default value is "STANDARD_IA"
	remote.configure -name=cloud1 -type=s3 -s3.access_key=xxx -s3.secret_key=yyy -s3.storage_class="STANDARD"
	remote.configure -name=cloud2 -type=gcs -gcs.appCredentialsFile=~/service-account-file.json
	remote.configure -name=cloud2 -type=gcs  # using application default credentials (ADC)
	remote.configure -name=cloud3 -type=azure -azure.account_name=xxx -azure.account_key=yyy
	remote.configure -name=cloud3 -type=azure -azure.account_name=xxx -azure.client_id=zzz

	# delete one configuration
	remote.configure -delete -name=cloud1

```

In the above example, a remote storage is configured to name `cloud1`, which is the name to reference files stored on this account.

The access key and secret key can be changed on the fly.

## AWS S3 without access keys

A remote of type `s3` with no `-s3.access_key` and no `-s3.secret_key` picks its credentials this way:

* By default, if the environment names an AWS credential source (`AWS_ACCESS_KEY_ID`, `AWS_PROFILE`, `AWS_WEB_IDENTITY_TOKEN_FILE`, a container credentials endpoint, a shared credentials or config file), the AWS SDK default chain is used. Otherwise requests are unsigned, which works for public buckets.
* With `WEED_REMOTE_S3_CREDENTIALS=workload`, the remote uses the AWS workload's identity only: web identity when `AWS_WEB_IDENTITY_TOKEN_FILE` and `AWS_ROLE_ARN` are both set (EKS IRSA), otherwise the ECS/EKS container credentials endpoint or the EC2 instance role. `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` and shared credentials files are never read.

Use `workload` when the S3 bucket is reached through an IAM role and the SeaweedFS process also holds keys of its own in `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`. For example, `weed mini` and `weed server -s3` read their initial S3 identity from those variables. Without the setting, the remote would sign with those local keys and AWS would answer `InvalidAccessKeyId`. It is also needed for an EC2 instance role when no `AWS_*` variable is set, because the default then sends unsigned requests.

```
export WEED_REMOTE_S3_CREDENTIALS=workload
weed shell
> remote.configure -name=aws1 -type=s3 -s3.region=eu-central-1
```

Notes:
* The setting is per process. Set it on every process that talks to the remote: `weed server`/`weed mini`, the filer, the volume servers, `weed shell`, `weed filer.remote.sync` and `weed filer.remote.gateway`.
* Keys in the configuration still win. A remote with only one of the two keys is refused in `workload` mode.
* `workload` is the only valid value; any other value is an error.
* Every keyless `s3` remote in the process is signed with the workload's identity, including remotes on public buckets, so set it only where the process runs as an AWS workload.
* Other S3-compatible types (`wasabi`, `b2`, `filebase`, `storj`, ...) are not affected.
* STS is called in `AWS_REGION` (or `AWS_DEFAULT_REGION`), or the remote's region when neither is set. It uses the regional STS endpoint unless `AWS_STS_REGIONAL_ENDPOINTS` says otherwise. The session name defaults to `seaweedfs-remote` (`AWS_ROLE_SESSION_NAME` overrides it).
