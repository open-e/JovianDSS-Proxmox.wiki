# Installing/Uninstalling

### Install from source 

Installation can be done by `make` inside source code folder

```bash
apt install python3-oslo.utils git
git clone https://github.com/open-e/JovianDSS-Proxmox.git
cd ./JovianDSS-Proxmox
make install
```

Removing proxmox plugin with `jdssc`
```bash
make uninstall
```
### Installation for `deb` package
Or by installing it from debian package

```bash
apt install ./open-e-joviandss-proxmox-plugin_0.10.0.deb
```

After installation  restart the Proxmox service.

```bash
systemctl restart pvedaemon
```
### Clustering

Plugin have to be installed and configured on all nodes in cluster.

## Configuration
For configuration information please visit [Plugin configuration](https://github.com/open-e/JovianDSS-Proxmox/wiki/Plugin-configuration)