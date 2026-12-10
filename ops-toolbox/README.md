# ops-toolbox

One image, based on Ubuntu 24.04, with the command-line tools for operating OpenStack, Ceph, Kubernetes and Talos clusters, so a fresh laptop or jump host needs nothing but Docker.

```bash
docker pull ghcr.io/mcrespov/ops-toolbox:2025.1        # latest toolbox for OpenStack 2025.1
docker pull ghcr.io/mcrespov/ops-toolbox:1.0.0-2025.1  # exact version, never changes
```

Current version: see [`VERSION`](VERSION) and the [changelog](CHANGELOG.md). Tag scheme: [main README](../README.md#versions-and-tags).

**On your workstation, use it through [distrobox](../docs/distrobox.md)**: your home directory and credentials are shared, so the tools feel installed locally.

## Tools

| Tool | Version | Source | Used for |
|---|---|---|---|
| `openstack` | 7.5.1 | PyPI, 2025.1 upper-constraints | OpenStack API: servers, networks, volumes, images, projects |
| `neutron` | 11.4.1 | PyPI, 2025.1 upper-constraints | Legacy Neutron CLI |
| Masakari plugin | 8.6.0 | PyPI, 2025.1 upper-constraints | `openstack segment` and `openstack notification` (instance HA) |
| Barbican plugin | 7.1.0 | PyPI, 2025.1 upper-constraints | `openstack secret` and `openstack secret container` |
| `ceph`, `rbd`, `rados` | 20.2 (Tentacle) | download.ceph.com | Cluster status, pools and RBD images |
| `kubectl` | v1.37.4 | dl.k8s.io | Kubernetes API |
| `helm` | v4.3.3 | get.helm.sh | Kubernetes charts |
| `talosctl` | v1.14.8 | GitHub releases | Talos Linux nodes: config, upgrades, etcd, logs |
| `yq` | v4.54.3 | GitHub releases | YAML processing |
| `jq` | 1.7 | Ubuntu 24.04 | JSON processing |
| Basics | | Ubuntu 24.04 | `git`, `ssh`, `rsync`, `curl`, `dig`, `ping`, `nc`, `vim` |

The OpenStack and Ceph clients follow the clusters they manage: OpenStack **2025.1 (Epoxy)**, installed with that release's [upper-constraints](https://releases.openstack.org/constraints/upper/2025.1), and Ceph **Tentacle**. Change `OPENSTACK_RELEASE` or `CEPH_RELEASE` to build for another release.

Every binary downloaded from upstream is checked against its published SHA-256 checksum during the build. Bash completion is set up for `kubectl`, `helm`, `talosctl` and `openstack`.

The container runs as the non-root user `ops`, uid 1000 (home `/home/ops`), so credentials mounted from a uid 1000 host user stay readable.

## Credentials

Nothing is baked into the image. Mount what you need read-only:

| Tool | Mount | Notes |
|---|---|---|
| OpenStack | `~/.config/openstack:/home/ops/.config/openstack:ro` | Pick the cloud with `-e OS_CLOUD=<name>` |
| Kubernetes | `~/.kube:/home/ops/.kube:ro` | Or `-e KUBECONFIG=/path` |
| Talos | `~/.talos:/home/ops/.talos:ro` | Or `-e TALOSCONFIG=/path` |
| Ceph | `/etc/ceph:/etc/ceph:ro` | `ceph.conf` plus a keyring; use a read-only client key when possible |

## Examples

Interactive shell with everything mounted:

```bash
docker run --rm -it \
  -v ~/.config/openstack:/home/ops/.config/openstack:ro \
  -v ~/.kube:/home/ops/.kube:ro \
  -v ~/.talos:/home/ops/.talos:ro \
  -v /etc/ceph:/etc/ceph:ro \
  -e OS_CLOUD=mycloud \
  ghcr.io/mcrespov/ops-toolbox:2025.1
```

One-off commands:

```bash
docker run --rm -v ~/.config/openstack:/home/ops/.config/openstack:ro -e OS_CLOUD=mycloud \
  ghcr.io/mcrespov/ops-toolbox:2025.1 openstack server list --all-projects

docker run --rm -v ~/.talos:/home/ops/.talos:ro \
  ghcr.io/mcrespov/ops-toolbox:2025.1 talosctl -n 10.0.0.10 health

docker run --rm -v /etc/ceph:/etc/ceph:ro \
  ghcr.io/mcrespov/ops-toolbox:2025.1 ceph -s
```

A shell alias keeps it short:

```bash
alias ops='docker run --rm -it -v ~/.config/openstack:/home/ops/.config/openstack:ro -v ~/.kube:/home/ops/.kube:ro -v ~/.talos:/home/ops/.talos:ro -v /etc/ceph:/etc/ceph:ro ghcr.io/mcrespov/ops-toolbox:2025.1'
ops kubectl get nodes
```

## Changing versions

Versions are build arguments at the top of the `Dockerfile`:

```bash
docker build --build-arg OPENSTACK_RELEASE=2025.2 --build-arg CEPH_RELEASE=squid -t ops-toolbox .
docker build --build-arg TALOSCTL_VERSION=v1.13.0 --build-arg KUBECTL_VERSION=v1.36.0 -t ops-toolbox .
```

Match `kubectl` to within one minor version of your clusters, and `talosctl` to the Talos version of your nodes.
