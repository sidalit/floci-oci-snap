<div align="center">

<img src="snap/gui/floci-oci.png" alt="Floci OCI logo" width="128" />

# Floci OCI

**Run Oracle Cloud Infrastructure compatible services locally for development, testing and CI.**

[![floci-oci](https://snapcraft.io/floci-oci/badge.svg)](https://snapcraft.io/floci-oci)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Floci OCI](https://github.com/floci-io/floci-oci), an Oracle Cloud Infrastructure emulator with local storage and optional Docker-backed services.

</div>

---

## Getting Started

<a href="https://snapcraft.io/floci-oci"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install floci-oci
```

The emulator starts automatically on `http://127.0.0.1:4599`. Point your OCI CLI, SDK or Terraform provider at it as described in the [upstream documentation](https://floci.io/floci-oci/).

Functions, Kubernetes clusters and PostgreSQL DB systems run in containers and need Docker Engine, installed separately:

```bash
sudo snap connect floci-oci:docker
sudo snap restart floci-oci.daemon
```

## Configure

| Option | Default | Purpose |
|---|---|---|
| `addr` | `127.0.0.1` | Listen address |
| `port` | `4599` | OCI API port |
| `storage-mode` | `persistent` | `memory`, `persistent`, `hybrid` or `wal` |
| `region` | `us-ashburn-1` | Home region of a tenancy seen for the first time |
| `base-url` | `http://localhost:<port>` | Address advertised in API responses |
| `tls` | `false` | Also serve HTTPS on `port` and 443 |
| `allow-unsafe-network-exposure` | `false` | Required to listen outside loopback or with `tls` |

```bash
sudo snap set floci-oci port=4600
```

State lives in `/var/snap/floci-oci/common/data`. Other [upstream settings](https://floci.io/floci-oci/configuration/environment-variables/) go in `/var/snap/floci-oci/common/config/application.properties`; restart the daemon after editing.

To let the foreground `floci-oci` command use files on external drives:

```bash
sudo snap connect floci-oci:removable-media    # optional: /media, /mnt
```

## Limitations

- The emulator has no authentication: keep it on loopback or a trusted network.
- The `docker` interface is not connected automatically, and Docker publishes container ports on all interfaces.
- Init hooks run only in the daemon and cannot use Python or the gcloud CLI, which the snap does not include.
- `snap revert` does not roll back the emulator's data.

## Build

```bash
git clone https://github.com/sidalit/floci-oci-snap.git
cd floci-oci-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/floci-oci-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/floci-io/floci-oci/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/floci-oci-snap/blob/main/LICENSE).
