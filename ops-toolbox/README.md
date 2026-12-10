# ops-toolbox

One image with the command-line tools for operating OpenStack, Ceph, Kubernetes and Talos clusters, so a fresh laptop or jump host needs nothing but Docker.

```bash
docker pull ghcr.io/mcrespov/ops-toolbox
```

## Tools

| Tool | Version | Source | Used for |
|---|---|---|---|
| `openstack` | 10.7.0 | PyPI | OpenStack API: servers, networks, volumes, images, projects |
| Octavia, Heat, Designate plugins | latest at build | PyPI | `openstack loadbalancer`, `stack` and `zone` / `recordset` commands |
| `ceph`, `rbd`, `rados` | 18.2 (Reef) | Debian trixie | Cluster status, pools and RBD images |
| `kubectl` | v1.37.4 | dl.k8s.io | Kubernetes API |
| `helm` | v4.3.3 | get.helm.sh | Kubernetes charts |
| `talosctl` | v1.14.8 | GitHub releases | Talos Linux nodes: config, upgrades, etcd, logs |
| `yq` | v4.54.3 | GitHub releases | YAML processing |
| `jq` | 1.7 | Debian trixie | JSON processing |
| Basics | | Debian trixie | `git`, `ssh`, `rsync`, `curl`, `dig`, `ping`, `nc`, `vim` |

Every binary downloaded from upstream is checked against its published SHA-256 checksum during the build. Bash completion is set up for `kubectl`, `helm`, `talosctl` and `openstack`.

The container runs as the non-root user `ops` (home `/home/ops`).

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
  ghcr.io/mcrespov/ops-toolbox
```

One-off commands:

```bash
docker run --rm -v ~/.config/openstack:/home/ops/.config/openstack:ro -e OS_CLOUD=mycloud \
  ghcr.io/mcrespov/ops-toolbox openstack server list --all-projects

docker run --rm -v ~/.talos:/home/ops/.talos:ro \
  ghcr.io/mcrespov/ops-toolbox talosctl -n 10.0.0.10 health

docker run --rm -v /etc/ceph:/etc/ceph:ro \
  ghcr.io/mcrespov/ops-toolbox ceph -s
```

A shell alias keeps it short:

```bash
alias ops='docker run --rm -it -v ~/.config/openstack:/home/ops/.config/openstack:ro -v ~/.kube:/home/ops/.kube:ro -v ~/.talos:/home/ops/.talos:ro -v /etc/ceph:/etc/ceph:ro ghcr.io/mcrespov/ops-toolbox'
ops kubectl get nodes
```

## Changing versions

Versions are build arguments at the top of the `Dockerfile`:

```bash
docker build --build-arg TALOSCTL_VERSION=v1.13.0 --build-arg KUBECTL_VERSION=v1.36.0 -t ops-toolbox .
```

Match `kubectl` to within one minor version of your clusters, and `talosctl` to the Talos version of your nodes.
