# net-debug

Network troubleshooting tools in a small image (about 220 MB), for hosts and Kubernetes pods.

```bash
docker pull ghcr.io/mcrespov/net-debug:1
```

Current version: see [`VERSION`](VERSION) and the [changelog](CHANGELOG.md). Tag scheme: [main README](../README.md#versions-and-tags).

## Tools

All from Debian trixie.

| Area | Tools |
|---|---|
| Throughput | `iperf3` |
| Path and latency | `ping`, `mtr`, `traceroute`, `tracepath`, `arping` |
| Capture | `tcpdump` |
| Interfaces and links | `ip`, `ss`, `bridge`, `brctl`, `ethtool` |
| Firewall and NAT | `iptables`, `nft`, `conntrack` |
| DNS | `dig`, `nslookup`, `host` |
| Ports and TLS | `nmap`, `nc`, `socat`, `openssl s_client`, `curl` |

## Examples

On a host, with its network stack. `NET_ADMIN` and `NET_RAW` are needed for `tcpdump`, `ethtool` changes and raw sockets:

```bash
docker run --rm -it --network host --cap-add NET_ADMIN --cap-add NET_RAW ghcr.io/mcrespov/net-debug:1
```

Bond and NIC checks:

```bash
cat /proc/net/bonding/bond0
ethtool ens1f0
ethtool -S ens1f0 | grep -iE 'err|drop'
```

Throughput between two hosts:

```bash
# server
docker run --rm --network host ghcr.io/mcrespov/net-debug:1 iperf3 -s
# client, 4 parallel streams for 30 s
docker run --rm --network host ghcr.io/mcrespov/net-debug:1 iperf3 -c <server> -P 4 -t 30
```

Throwaway pod in Kubernetes:

```bash
kubectl run net-debug --rm -it --image ghcr.io/mcrespov/net-debug:1 -- bash
```

Inside a running pod's network namespace:

```bash
kubectl debug -it <pod> --image ghcr.io/mcrespov/net-debug:1 --target <container>
```

On a Talos node, which has no shell, use `kubectl debug node/<node>` with this image and `--profile sysadmin`.
