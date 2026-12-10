# Changelog

All notable changes to `ops-toolbox`. Versions follow [Semantic Versioning](https://semver.org/); image tags add the OpenStack release the clients target, for example `1.0.0-2025.1`.

## [1.0.0] - 2026-12-10

### Added

- Ubuntu 24.04 base image, non-root user `ops` (uid 1000).
- OpenStack 2025.1 (Epoxy) clients pinned with upper-constraints: `openstackclient` 7.5.1, `neutronclient` 11.4.1, Masakari 8.6.0, Barbican 7.1.0.
- Ceph Tentacle client (`ceph`, `rbd`, `rados`) from download.ceph.com.
- `kubectl` v1.37.4, `helm` v4.3.3, `talosctl` v1.14.8 and `yq` v4.54.3, each verified against its upstream checksum.
- Bash completion for `openstack`, `kubectl`, `helm` and `talosctl`.
