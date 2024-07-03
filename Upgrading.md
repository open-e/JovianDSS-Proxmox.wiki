## Upgrading from existing version

First user is expected to remove previous version

```bash
apt remove open-e-joviandss-proxmox-plugin
```

Once old package being remove user can install in the same way as recommended in installation guide.
Download version that is required into the local folder and install it with command

```bash
apt install ./open-e-joviandss-proxmox-plugin-<version>.deb
```

*If user is upgrading from version v0.9.6 and earlier to v0.9.7 and newer, user is required to reboot proxmox cluster after upgrade*


## Upgrade issues

### Multipathing

Starting from version 0.9.6 multipath management was simplified.
Part of multipath config have to be updated by user.

Please open `/etc/multipath/conf.d/multipath.conf` and remove sections separated by:
```
# Start of JovianDSS managed block
...
# End of JovianDSS managed block
```

For example original config file that was manipulated by older version of a plugin:
```
defaults {
        polling_interval        2
        path_selector           "round-robin 0"
        path_grouping_policy    multibus
        uid_attribute           ID_SERIAL
        rr_min_io               100
        failback                immediate
        no_path_retry           queue
        user_friendly_names     yes
        config_dir              /etc/multipath/conf.d
}

blacklist {
        wwid .*
        devnode "^(ram|raw|loop|fd|md|dm-|sr|scd|st)[0-9]*"
}

multipaths {
# Start of JovianDSS managed block
      multipath {
            wwid 26431623436353033
            alias iqn.2021-10.iscsi:proxmox-content-jdss-pool-0
      }
# End of JovianDSS managed block
}

blacklist_exceptions {
# Start of JovianDSS managed block
      wwid 26431623436353033
# End of JovianDSS managed block
}
```

Will be turned into
```
defaults {
        polling_interval        2
        path_selector           "round-robin 0"
        path_grouping_policy    multibus
        uid_attribute           ID_SERIAL
        rr_min_io               100
        failback                immediate
        no_path_retry           queue
        user_friendly_names     yes
        config_dir              /etc/multipath/conf.d
}

blacklist {
        wwid .*
        devnode "^(ram|raw|loop|fd|md|dm-|sr|scd|st)[0-9]*"
}

multipaths {
}

blacklist_exceptions {
}
```