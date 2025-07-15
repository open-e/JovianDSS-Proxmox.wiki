# Multipathing

## multipath.conf

Make sure that multipath service is present 

```bash
apt install multipath-tools sg3-utils
```
Make sure that multipath service is running:
```bash
systemctl enable multipathd
systemctl start multipathd
systemctl status multipathd
```
Starting with version 0.9.7, the plugin uses the SCSI ID wwid to serve multipath volumes. Because of this, users should avoid blacklisting by wwid:

```
blacklist {
        wwid .*
}
```
The user must check their configuration and ensure that such a line is NOT present. If it is, it must be removed to allow the plugin to work properly with multipath volumes.

Also to avoid unnecessary volumes to be managed by multipath, it is recommended to `blacklist` by vendor. If user choose to do so, he also have to set exception for JovianDSS volumes.
Example of multipath blacklist and blacklist exception is provided below.

```
blacklist {
    device {
        vendor ".*"
    }
}

blacklist_exceptions {
    device {
        vendor "SCST_BIO"
    }
}
```

