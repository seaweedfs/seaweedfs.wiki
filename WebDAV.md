SeaweedFS provides `weed webdav` command to enable accessing via WebDAV. 

To require a login, set a user name and password in `security.toml`:

```toml
[webdav.basic_auth]
user = "alice"
password = "secret"
```

Without it, anyone who can reach the WebDAV port can read and change your files.

## Serving a Sub-Folder

`weed webdav -filer.path=/dav` (or `-webdav.filer.path` for `weed server`, `weed filer` and `weed mini`) serves only that filer folder as the WebDAV root. The folder does not need to exist yet: it lists as empty, and the first file or folder written into it creates it.

## File Mode and Owner

A file that a PUT creates gets mode 0666 and the uid and gid of the user running the WebDAV server. A PUT over an existing file keeps that file's permission bits, uid and gid, as writing over a file through a mount or SFTP does; set-ID and sticky bits are not kept. A COPY onto an existing file is stored like a COPY to a new path: it takes the source's mode and the WebDAV server's uid and gid.

## Partial PUT

A PUT with a `Content-Range` header that names only part of the file is refused with 400 Bad Request, and the stored file is left as it was: WebDAV in SeaweedFS does not write into part of a file. A range that covers the whole body, such as `Content-Range: bytes 0-9/10` with a 10-byte body (what `curl -C - -T` sends for a new upload), is stored like an ordinary PUT. With a chunked body, the body must be as long as that range says, or the PUT fails and nothing is stored.

## S3 Server-Side Encrypted Objects

Objects that S3 stored with server-side encryption hold ciphertext in the filer. When the SSE-S3 key is set in `security.toml` (`[s3.sse]` `kek` or `key`, or `WEED_S3_SSE_KEK` / `WEED_S3_SSE_KEY`; see [[Server-Side-Encryption]]), `weed webdav` decrypts SSE-S3 objects for GET and HEAD. It does not read the legacy filer file `/etc/s3/sse_kek`: copy its value into `[s3.sse] kek` first. An invalid `[s3.sse]` setting is logged and leaves decryption off.

GET and HEAD of SSE-KMS and SSE-C objects, and of SSE-S3 objects without the key, return 403. COPY of an encrypted object, or of a folder holding one, also returns 403, since WebDAV does not encrypt what it writes. PROPFIND, MOVE, DELETE and a PUT that replaces the object work as usual; PROPFIND does not report stored checksums for encrypted objects. The WebDAV server started by `weed mini` only decrypts when `[s3.sse]` is configured, not with the development key `weed mini` creates for itself.

There are many existing WebDAV options. You can always choose to `weed mount` the Filer first, and use your own WebDAV option.

# Access SeaweedFS via WebDAV on Mac
1. Open "Finder" > "Go" > "Connect to Server"
![](WebDavFinderConnect.png)
1. Enter the URL of the filer, Format: `http://<filerHost>:<filerPort>`
![](WebDavConnectServer.png)
1. Connect as "Guest"
![](WebDavConnectAs.png)
1. Connected! Now you can operate the files as normal files.
![](WebDavConnected.png)

# Syncing with rclone

To keep your files' modification dates and skip files that haven't changed, choose the `owncloud` vendor when you set up the rclone remote:

```
[swfs-webdav]
type = webdav
url = http://localhost:7333
vendor = owncloud
```

Then sync as usual:

```
rclone sync ~/Photos swfs-webdav:photos
```
