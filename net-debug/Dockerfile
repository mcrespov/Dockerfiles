# syntax=docker/dockerfile:1
# net-debug: network troubleshooting tools for hosts and Kubernetes pods.
FROM debian:trixie-slim

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      arping bridge-utils ca-certificates conntrack curl dnsutils ethtool iperf3 \
      iproute2 iptables iputils-ping iputils-tracepath mtr-tiny netcat-openbsd \
      nftables nmap openssl socat tcpdump traceroute \
 && rm -rf /var/lib/apt/lists/*

LABEL org.opencontainers.image.title="net-debug" \
      org.opencontainers.image.description="Network troubleshooting tools: iperf3, mtr, tcpdump, ethtool, nmap and more" \
      org.opencontainers.image.source="https://github.com/mcrespov/Dockerfiles" \
      org.opencontainers.image.licenses="MIT"

CMD ["bash"]
