# OpenWrt Repository

OpenWrt package repository for built packages maintained by this account.

## Packages in This Feed

| Package | Description | Install |
|---|---|---|
| `wg-peer-names` | ucode tool that displays friendly WireGuard peer names | `apk add wg-peer-names` |
| `luci-app-nfs-server` | LuCI web interface for managing NFS shares | `apk add luci-app-nfs-server` |

The package files are provided for OpenWrt 25.12 through `apk`. Both packages are architecture-independent, but the feed is mirrored into each supported router architecture.

# Installation

## Adding the Custom Repository to an OpenWrt 25.12 Router

OpenWrt 25.12 uses the **`apk`** package manager (Alpine Package Keeper) instead of the legacy `opkg`. All active repositories are checked for signatures. Follow these steps to add the trusted public key and register the feed.

### Step 1: Add the Public Signing Key

To allow the router to trust signed packages, install the public key used by the GitHub Actions build pipeline.

1. Connect to the OpenWrt router through SSH.
2. Download the public key directly to `/etc/apk/keys`:

```sh
mkdir -p /etc/apk/keys
wget -O /etc/apk/keys/custom_feed.pub \
  https://g6094199.github.io/openwrt-repo/packages/g6094199.pem
chmod 0644 /etc/apk/keys/custom_feed.pub
```

### Step 2: Register the Repository

Add the hosted GitHub Pages repository to the package sources:

```sh
arch="$(head -n1 /etc/apk/arch)"
printf 'https://g6094199.github.io/openwrt-repo/packages/%s/packages/packages.adb\n' "$arch" \
  >> /etc/apk/repositories.d/customfeeds.list
```

### Step 3: Update and Install Packages

Refresh the local package index and install one or both packages from the feed:

```sh
# Update the package index
apk update

# Install wg-peer-names
apk add wg-peer-names

# Install the LuCI NFS Server application
apk add luci-app-nfs-server
```

Use `apk info` to verify that the packages are installed:

```sh
apk info wg-peer-names
apk info luci-app-nfs-server
```

If the setup is correct, `apk` will download and install the packages without any untrusted-signature warnings.
