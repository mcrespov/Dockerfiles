# Dockerfiles

Container images for day-to-day infrastructure work. They start from official Debian and Ubuntu images, pin every tool version, and are rebuilt every week so base image security fixes land automatically.

| Image | What's inside | Pull |
|---|---|---|
| [`ops-toolbox`](ops-toolbox/) | OpenStack 2025.1 CLI (+ Masakari), Ceph Tentacle `ceph`/`rbd`/`rados`, `kubectl`, `helm`, `talosctl`, `yq`, `jq` | `ghcr.io/mcrespov/ops-toolbox` |
| [`net-debug`](net-debug/) | `iperf3`, `mtr`, `tcpdump`, `ethtool`, `nmap`, `iproute2`, `conntrack`, `nftables`, `socat`, DNS tools | `ghcr.io/mcrespov/net-debug` |

All images are published for `linux/amd64` and `linux/arm64`.

## Usage

### ops-toolbox

Mount your credentials read-only and work from the shell:

```bash
docker run --rm -it \
  -v ~/.config/openstack:/home/ops/.config/openstack:ro \
  -v ~/.kube:/home/ops/.kube:ro \
  -v ~/.talos:/home/ops/.talos:ro \
  -v /etc/ceph:/etc/ceph:ro \
  -e OS_CLOUD=mycloud \
  ghcr.io/mcrespov/ops-toolbox
```

Or run a single command:

```bash
docker run --rm -v ~/.config/openstack:/home/ops/.config/openstack:ro -e OS_CLOUD=mycloud \
  ghcr.io/mcrespov/ops-toolbox openstack server list
```

### net-debug

On a host, sharing its network stack:

```bash
docker run --rm -it --network host --cap-add NET_ADMIN --cap-add NET_RAW ghcr.io/mcrespov/net-debug
```

As a throwaway pod in Kubernetes:

```bash
kubectl run net-debug --rm -it --image ghcr.io/mcrespov/net-debug -- bash
```

Or attached to a running pod's network namespace:

```bash
kubectl debug -it <pod> --image ghcr.io/mcrespov/net-debug --target <container>
```

## Tags

| Tag | Meaning |
|---|---|
| `latest` | Last build from `master` |
| `YYYYMMDD` | Build of that day (weekly rebuild or a change on `master`) |
| `sha-<commit>` | Build of a specific commit |

Use a date tag if you need something that won't change under you.

## Updating tool versions

Versions are build arguments at the top of each Dockerfile. Bump them in a pull request; the workflow lints and builds the image before it can be merged, and publishes it once it lands on `master`. Dependabot keeps the base images and the workflow actions up to date.

To build locally:

```bash
docker build -t ops-toolbox ops-toolbox/
docker build --build-arg KUBECTL_VERSION=v1.36.0 -t ops-toolbox ops-toolbox/
```

## License

[MIT](LICENSE)
