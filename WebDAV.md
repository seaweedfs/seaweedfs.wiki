SeaweedFS provides `weed webdav` command to enable accessing via WebDAV. 

To require a login, set a user name and password in `security.toml`:

```toml
[webdav.basic_auth]
user = "alice"
password = "secret"
```

Without it, anyone who can reach the WebDAV port can read and change your files.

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
