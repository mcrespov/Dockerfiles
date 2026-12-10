# Dockerfiles

Container images for day-to-day infrastructure work. They start from official Debian and Ubuntu images, pin every tool version, and are rebuilt every week so base image security fixes land automatically.

| Image | What's inside | Pull |
|---|---|---|
| [`ops-toolbox`](ops-toolbox/) | OpenStack 2025.1 CLI (+ Masakari, Barbican), Ceph Tentacle `ceph`/`rbd`/`rados`, `kubectl`, `helm`, `talosctl`, `yq`, `jq` | `ghcr.io/mcrespov/ops-toolbox:2025.1` |
| [`net-debug`](net-debug/) | `iperf3`, `mtr`, `tcpdump`, `ethtool`, `nmap`, `iproute2`, `conntrack`, `nftables`, `socat`, DNS tools | `ghcr.io/mcrespov/net-debug:1` |

All images are published for `linux/amd64` and `linux/arm64`.

## Usage

### ops-toolbox

On your workstation, the easiest way is **[distrobox](docs/distrobox.md)**: it shares your home directory, so your existing credentials just work.

With plain Docker, mount your credentials read-only and work from the shell:

```bash
docker run --rm -it \
  -v ~/.config/openstack:/home/ops/.config/openstack:ro \
  -v ~/.kube:/home/ops/.kube:ro \
  -v ~/.talos:/home/ops/.talos:ro \
  -v /etc/ceph:/etc/ceph:ro \
  -e OS_CLOUD=mycloud \
  ghcr.io/mcrespov/ops-toolbox:2025.1
```

Or run a single command:

```bash
docker run --rm -v ~/.config/openstack:/home/ops/.config/openstack:ro -e OS_CLOUD=mycloud \
  ghcr.io/mcrespov/ops-toolbox:2025.1 openstack server list
```

### net-debug

On a host, sharing its network stack:

```bash
docker run --rm -it --network host --cap-add NET_ADMIN --cap-add NET_RAW ghcr.io/mcrespov/net-debug:1
```

As a throwaway pod in Kubernetes:

```bash
kubectl run net-debug --rm -it --image ghcr.io/mcrespov/net-debug:1 -- bash
```

Or attached to a running pod's network namespace:

```bash
kubectl debug -it <pod> --image ghcr.io/mcrespov/net-debug:1 --target <container>
```

## Versions and tags

Each image has its own [Semantic Version](https://semver.org/) in a `VERSION` file and a `CHANGELOG.md` next to its Dockerfile:

- **major** (`2.0.0`): something that can break how you use it, such as a removed tool or a new base distro;
- **minor** (`1.1.0`): a new tool or a client version bump;
- **patch** (`1.0.1`): fixes that do not change what is installed.

`ops-toolbox` also carries the OpenStack release its clients target, the same way vendor images do (`6.2.0-2025.1`).

| Tag | Example | Moves? | Use it for |
|---|---|---|---|
| Exact version | `ops-toolbox:1.0.0-2025.1`, `net-debug:1.0.0` | Never | Reproducible jobs and pipelines |
| OpenStack release | `ops-toolbox:2025.1` | Yes | Always the latest toolbox for that cloud release |
| Minor | `1.0` | Yes | Weekly security rebuilds of the 1.0 line |
| Major | `1` | Yes | Latest compatible version |
| `latest` | `latest` | Yes | Quick tries |

Moving tags are rebuilt every Monday so Ubuntu and Debian security fixes land without a new version. Exact versions are published once and never overwritten.

Every new version also gets a git tag (`ops-toolbox-v1.0.0-2025.1`) and a [GitHub release](https://github.com/mcrespov/Dockerfiles/releases) with its changelog.

See all published tags on each package page: [ops-toolbox](https://github.com/users/mcrespov/packages/container/package/ops-toolbox), [net-debug](https://github.com/users/mcrespov/packages/container/package/net-debug).

## Branches

`master` is the only long-lived branch and always matches what is published. It is protected: no direct pushes, no force pushes, no deletion. Every change goes through a pull request from a short-lived branch (`feat/…`, `fix/…`, `docs/…`, `chore/…`) and can only be merged once both image builds pass. Merged branches are deleted automatically.

## Releasing a new version

1. Change the image's `Dockerfile`.
2. Bump its `VERSION`.
3. Add an entry at the top of its `CHANGELOG.md` with the same version.
4. Open a pull request. The workflow fails if the Dockerfile changed without a version bump and changelog entry, then lints and builds the image.
5. Merge. The new version is published with all its tags, plus the git tag and release.

To build locally:

```bash
docker build -t ops-toolbox ops-toolbox/
docker build --build-arg OPENSTACK_RELEASE=2025.2 --build-arg CEPH_RELEASE=squid -t ops-toolbox ops-toolbox/
```

## License

[MIT](LICENSE)
