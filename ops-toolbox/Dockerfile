# syntax=docker/dockerfile:1
# ops-toolbox: CLI tools for OpenStack, Ceph and Kubernetes operations.
FROM debian:trixie-slim

ARG TARGETARCH
ARG KUBECTL_VERSION=v1.37.4
ARG HELM_VERSION=v4.3.3
ARG VELERO_VERSION=v1.19.0
ARG YQ_VERSION=v4.54.3
ARG OPENSTACKCLIENT_VERSION=10.7.0

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Base packages, Ceph client and network basics from Debian
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      bash-completion ca-certificates ceph-common curl dnsutils git iputils-ping \
      jq less netcat-openbsd openssh-client python3 python3-venv rsync tar vim-tiny \
 && rm -rf /var/lib/apt/lists/*

# OpenStack CLI in its own virtualenv
RUN python3 -m venv /opt/openstack \
 && /opt/openstack/bin/pip install --no-cache-dir \
      "python-openstackclient==${OPENSTACKCLIENT_VERSION}" \
      python-octaviaclient python-heatclient python-designateclient \
 && ln -s /opt/openstack/bin/openstack /usr/local/bin/openstack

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
    v="velero-${VELERO_VERSION}-linux-${TARGETARCH}"; \
    curl -fsSLO "https://github.com/vmware-tanzu/velero/releases/download/${VELERO_VERSION}/${v}.tar.gz"; \
    curl -fsSL "https://github.com/vmware-tanzu/velero/releases/download/${VELERO_VERSION}/CHECKSUM" | grep " ${v}.tar.gz$" | sha256sum -c -; \
    tar -xzf "${v}.tar.gz" "${v}/velero"; \
    install -m 0755 "${v}/velero" /usr/local/bin/velero; \
    \
    y="yq_linux_${TARGETARCH}"; \
    curl -fsSLO "https://github.com/mikefarah/yq/releases/download/${YQ_VERSION}/${y}"; \
    curl -fsSL "https://github.com/mikefarah/yq/releases/download/${YQ_VERSION}/checksums-bsd" | grep "(${y}) " | sed -E 's/^SHA256 \(([^)]+)\) = ([0-9a-f]+)$/\2  \1/' | sha256sum -c -; \
    install -m 0755 "$y" /usr/local/bin/yq; \
    \
    rm -rf /tmp/*

# Shell completion
RUN kubectl completion bash > /etc/bash_completion.d/kubectl \
 && helm completion bash > /etc/bash_completion.d/helm \
 && velero completion bash > /etc/bash_completion.d/velero \
 && openstack complete > /etc/bash_completion.d/openstack 2>/dev/null || true

RUN useradd --create-home --shell /bin/bash ops
USER ops
WORKDIR /home/ops

LABEL org.opencontainers.image.title="ops-toolbox" \
      org.opencontainers.image.description="OpenStack, Ceph and Kubernetes CLI tools in one image" \
      org.opencontainers.image.source="https://github.com/mcrespov/Dockerfiles" \
      org.opencontainers.image.licenses="MIT"

CMD ["bash", "-l"]
