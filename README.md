# Redis Open Source with Modules - RPM Packaging

[![Protected by Tracebit Community Edition](.github/assets/tracebit-badge.svg)](https://community.tracebit.com/supplychainattacks)

This repository provides tools and configurations to build and package Redis Open Source with additional modules as RPM packages for RHEL-compatible distributions.

## Features

- Redis 8.0 with popular modules included:
  - RedisBloom
  - RediSearch
  - RedisTimeSeries
  - ReJSON
- Multi-architecture support (amd64/arm64)
- RPM packages for Rocky Linux 8/9/10 (compatible with RHEL 8/9/10, AlmaLinux 8/9/10)

## Prerequisites

### For Building RPMs

- Docker (for container-based builds)
- Go 1.21+ (for nfpm)
- Git

### For Installing RPMs

- Rocky Linux 8/9/10, RHEL 8/9/10, AlmaLinux 8/9/10, or other compatible distributions
- Systemd

## Installation

### From the packages.redis.io repository

1. Import the repository signing key, after checking that its fingerprint is `5DAA5A7FCE7450B903D32E3729433865E9392AB4`:

```bash
curl -fsSL https://packages.redis.io/keys/rpm -o /tmp/redis-rpm.asc
gpg --show-keys /tmp/redis-rpm.asc
sudo rpm --import /tmp/redis-rpm.asc
```

2. Add the repository. Use `rockylinux8`, `rockylinux9` or `rockylinux10` to match your system:

```bash
sudo tee /etc/yum.repos.d/redis.repo <<'EOF'
[Redis]
name=Redis
baseurl=https://packages.redis.io/rpm/rockylinux9
enabled=1
gpgcheck=1
gpgkey=https://packages.redis.io/keys/rpm
EOF
```

3. Install Redis:

```bash
sudo dnf install -y redis
```

### Signing key change

The key that used to sign the packages on packages.redis.io has been **compromised and is revoked**:

| | |
|---|---|
| Fingerprint | `5431 8FA4 052D 1E61 A6B6  F7BB 5F43 49D6 BF53 AA0C` |
| Key ID | `5F4349D6BF53AA0C`, installed by rpm as `gpg-pubkey-bf53aa0c` |
| Downloaded from | `https://packages.redis.io/gpg` |

Since December 16, 2026, the rpm repositories on https://packages.redis.io/rpm are signed with a new key, and
all existing package versions were re-signed with it. If you imported the old key, remove it. This
does not remove or stop any installed package.

```bash
sudo rpm -e gpg-pubkey-bf53aa0c
sudo rm -f /etc/pki/rpm-gpg/redis-archive-keyring.gpg   # if you saved the key there
```

If rpm answers `package gpg-pubkey-bf53aa0c is not installed`, the key was not imported on this system.

Then proceed with the [installation from the repository](#from-the-packagesredisio-repository) above.
Steps 1 and 2 import the new key and replace the old repository file.

#### Typical errors while the old key is still configured

```text
warning: /var/cache/dnf/.../redis-8.12.2-1.x86_64.rpm: Header V4 RSA/SHA512 Signature, key ID e9392ab4: NOKEY
Public key for redis-8.12.2-1.x86_64.rpm is not installed
Error: GPG check FAILED
```

The new key is not imported.

```text
The GPG keys listed for the "Redis" repository are already installed but they are not correct for this package.
Check that the correct key URLs are configured for this repository.
```

`gpgkey=` in the repository file still points to the old key.

In both cases, remove the old key and install as described above.

### From Pre-built Packages

1. Install the package:

```bash
sudo dnf install -y ./redis-*.rpm
```

2. Enable and start Redis:

```bash
sudo systemctl enable redis
sudo systemctl start redis
```

3. Verify the installation:

```bash
redis-cli ping
redis-cli info modules  # Should show all included modules
```

### Using GitHub Actions

The repository includes GitHub Actions workflows to automate the build process. To use them:

1. Fork this repository
2. Enable GitHub Actions in your fork
3. Set up any required secrets (if needed)
4. Push a tag in the format `v*` to trigger a release build

## Project Structure

```
.
├── README.md                    # This file
├── configs/                     # Configuration files
│   ├── redis.conf               # Default Redis configuration
│   ├── redis.service            # Systemd service file
│   └── sentinel.conf            # Redis Sentinel configuration
├── dockerfiles/                 # Docker build environments
│   ├── Dockerfile.rockylinux8   # Rocky Linux 8 build environment
│   ├── Dockerfile.rockylinux9   # Rocky Linux 9 build environment
│   └── Dockerfile.rockylinux10  # Rocky Linux 10 build environment
├── scripts/                     # RPM package scripts
│   ├── postinstall.sh           # Post-install configuration
│   ├── postremove.sh            # Post-removal cleanup
│   ├── preinstall.sh            # Pre-installation setup
│   └── preremove.sh             # Pre-removal preparation
└── templates/                   # Build templates
    └── nfpm.yaml.tpl            # nfpm configuration template
```

## Configuration

After installation, Redis configuration files are located in `/etc/redis/`:

- Main Redis configuration: `/etc/redis/redis.conf`
- Sentinel configuration: `/etc/redis/sentinel.conf`

Log files are stored in `/var/log/redis/`, and data is stored in `/var/lib/redis/`.

To customize Redis configuration:

1. Edit the configuration file:

```bash
sudo vi /etc/redis/redis.conf
```

2. Restart Redis to apply changes:

```bash
sudo systemctl restart redis
```
