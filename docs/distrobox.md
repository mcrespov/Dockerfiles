# Using ops-toolbox with distrobox

[Distrobox](https://distrobox.it/) runs a container that shares your home directory, user, SSH agent and network with the host. With `ops-toolbox` that means every tool is available in your normal shell environment, and your existing credentials (`~/.config/openstack`, `~/.kube`, `~/.talos`, `~/.ssh`) work without mounting anything.

Use distrobox on your own workstation. On shared jump hosts or in CI, run the image with `docker run` instead (see the [image README](../ops-toolbox/README.md)).

## Install distrobox

```bash
sudo apt install distrobox        # Debian 12+, Ubuntu 22.04+
sudo dnf install distrobox        # Fedora
```

It works with Docker or Podman; Podman is recommended because it runs rootless. Tested with distrobox 1.8 and Docker.

## Create the box

Pin the box to the OpenStack release of the cloud you manage:

```bash
distrobox create --name ops --image ghcr.io/mcrespov/ops-toolbox:2025.1
distrobox enter ops
```

The first `enter` takes a minute: distrobox adds your user and a few integration packages (such as `sudo`) inside the container. Later starts are instant.

Inside the box you are your host user (same name, uid and home), not the image's `ops` user.

With **Docker** as the backend, the first `enter` also asks you to set a password for your user inside the box; it is only used for `sudo` there. Podman (rootless) skips this. If you have both installed, choose explicitly with `export DBX_CONTAINER_MANAGER=docker` or `podman`.

Inside the box:

```bash
export OS_CLOUD=mycloud
openstack server list
kubectl get nodes
talosctl -n 10.0.0.10 health
ceph -s            # needs /etc/ceph on the host, see below
```

Your prompt and dotfiles come from your home directory, so aliases and `PATH` additions apply inside the box too.

## Run single commands from the host

```bash
distrobox enter ops -- openstack token issue
```

Or export a tool so it shows up on the host as a normal command:

```bash
distrobox enter ops -- distrobox-export --bin /usr/local/bin/talosctl --export-path ~/.local/bin
distrobox enter ops -- distrobox-export --bin /usr/local/bin/openstack --export-path ~/.local/bin
talosctl version --client      # runs inside the box
```

## One box per cloud release

Each box is independent, so you can keep clients for different releases side by side:

```bash
distrobox create --name ops-2025.1 --image ghcr.io/mcrespov/ops-toolbox:2025.1
distrobox create --name ops-2025.2 --image ghcr.io/mcrespov/ops-toolbox:2025.2
```

## Ceph configuration

`/etc` is not shared with the host. To use `ceph` and `rbd` inside the box, mount the configuration when creating it:

```bash
distrobox create --name ops --image ghcr.io/mcrespov/ops-toolbox:2025.1 \
  --volume /etc/ceph:/etc/ceph:ro
```

Or point the tools at a copy in your home directory:

```bash
ceph -c ~/.ceph/ceph.conf -k ~/.ceph/ceph.client.admin.keyring -s
```

## Upgrade

The `2025.1` tag is rebuilt every week with security fixes and moves to new toolbox versions for that release. To pick up the latest image, recreate the box; your home directory is untouched:

```bash
distrobox stop ops
distrobox rm ops
distrobox create --name ops --image ghcr.io/mcrespov/ops-toolbox:2025.1 --pull
```

To stay on one exact build, use the full version tag instead, for example `ghcr.io/mcrespov/ops-toolbox:1.0.0-2025.1`.

## Remove

```bash
distrobox rm ops
```
