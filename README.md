# stern — OPNsense plugin repository

Self-hosted OPNsense plugins, built and signed via GitHub Actions and served
from GitHub Pages. Plugins are maintained in their own repos and published here.

## Install (on the firewall, as root)

```sh
mkdir -p /usr/local/etc/pkg/keys
fetch -o /usr/local/etc/pkg/keys/stern.pub   https://hstern.github.io/opnsense-repo/repo.pub
fetch -o /usr/local/etc/pkg/repos/stern.conf https://hstern.github.io/opnsense-repo/repo.conf
pkg update
pkg install os-nebula      # and/or os-omada
```

They then appear under **System → Firmware → Plugins**.
