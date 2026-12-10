# syntax=docker/dockerfile:1
# ops-toolbox: CLI tools for OpenStack, Ceph, Kubernetes and Talos operations.
FROM ubuntu:24.10

ARG TARGETARCH
# Match the clusters: OpenStack 2025.1 (Epoxy) and Ceph Tentacle
ARG OPENSTACK_RELEASE=2025.1
ARG CEPH_RELEASE=tentacle
ARG KUBECTL_VERSION=v1.37.4
ARG HELM_VERSION=v4.3.3
ARG YQ_VERSION=v4.54.3
ARG TALOSCTL_VERSION=v1.14.8

SHELL ["/bin/bash", "-o", "pipefail", "-c"]
ENV DEBIAN_FRONTEND=noninteractive

# Base packages and network basics
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      bash-completion ca-certificates curl dnsutils git gnupg iputils-ping \
      jq less netcat-openbsd openssh-client python3 python3-venv rsync tar vim-tiny \
 && rm -rf /var/lib/apt/lists/*

# Ceph client from the official Ceph repository, same release as the cluster
RUN curl -fsSL https://download.ceph.com/keys/release.asc | gpg --dearmor -o /usr/share/keyrings/ceph.gpg \
 && echo "deb [signed-by=/usr/share/keyrings/ceph.gpg] https://download.ceph.com/debian-${CEPH_RELEASE} noble main" > /etc/apt/sources.list.d/ceph.list \
 && apt-get update \
 && apt-get install -y --no-install-recommends ceph-common \
 && rm -rf /var/lib/apt/lists/*

# OpenStack CLI pinned to the cloud's release through its upper-constraints
RUN python3 -m venv /opt/openstack \
 && curl -fsSL -o /tmp/upper-constraints.txt "https://releases.openstack.org/constraints/upper/${OPENSTACK_RELEASE}" \
 && /opt/openstack/bin/pip install --no-cache-dir -c /tmp/upper-constraints.txt \
      python-openstackclient python-neutronclient python-masakariclient python-barbicanclient \
 && rm /tmp/upper-constraints.txt \
 && ln -s /opt/openstack/bin/openstack /usr/local/bin/openstack \
 && ln -s /opt/openstack/bin/neutron /usr/local/bin/neutron

# Static binaries, each verified against its published checksum
RUN set -eux; cd /tmp; \
    curl -fsSLO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl"; \
    echo "$(curl -fsSL https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/${TARGETARCH}/kubectl.sha256)  kubectl" | sha256sum -c -; \
    install -m 0755 kubectl /usr/local/bin/kubectl; \
    \
    h="helm-${HELM_VERSION}-linux-${TARGETARCH}.tar.gz"; \
    curl -fsSLO "https://get.helm.sh/${h}"; \
    curl -fsSL "https://get.helm.sh/${h}.sha256sum" | sha256sum -c -; \
    tar -xzf "$h" "linux-${TARGETARCH}/helm"; \
    install -m 0755 "linux-${TARGETARCH}/helm" /usr/local/bin/helm; \
    \
    y="yq_linux_${TARGETARCH}"; \
    curl -fsSLO "https://github.com/mikefarah/yq/releases/download/${YQ_VERSION}/${y}"; \
    curl -fsSL "https://github.com/mikefarah/yq/releases/download/${YQ_VERSION}/checksums-bsd" | grep "(${y}) " | sed -E 's/^SHA256 \(([^)]+)\) = ([0-9a-f]+)$/\2  \1/' | sha256sum -c -; \
    install -m 0755 "$y" /usr/local/bin/yq; \
    \
    t="talosctl-linux-${TARGETARCH}"; \
    curl -fsSLO "https://github.com/siderolabs/talos/releases/download/${TALOSCTL_VERSION}/${t}"; \
    curl -fsSL "https://github.com/siderolabs/talos/releases/download/${TALOSCTL_VERSION}/sha256sum.txt" | grep " ${t}$" | sha256sum -c -; \
    install -m 0755 "$t" /usr/local/bin/talosctl; \
    \
    rm -rf /tmp/*

# Shell completion
RUN kubectl completion bash > /etc/bash_completion.d/kubectl \
 && helm completion bash > /etc/bash_completion.d/helm \
 && talosctl completion bash > /etc/bash_completion.d/talosctl \
 && openstack complete > /etc/bash_completion.d/openstack 2>/dev/null || true

# Reuse uid 1000 (the default "ubuntu" user) so mounted credentials stay readable
RUN usermod -l ops -d /home/ops -m -G "" ubuntu && groupmod -n ops ubuntu
USER ops
WORKDIR /home/ops

LABEL org.opencontainers.image.title="ops-toolbox" \
      org.opencontainers.image.description="OpenStack, Ceph, Kubernetes and Talos CLI tools in one image" \
      org.opencontainers.image.source="https://github.com/mcrespov/Dockerfiles" \
      org.opencontainers.image.licenses="MIT"

CMD ["bash", "-l"]
