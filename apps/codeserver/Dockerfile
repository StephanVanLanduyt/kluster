FROM lscr.io/linuxserver/code-server:4.151.0@sha256:29477bc4db901c7067c13a028a484475bfda765058bc955c054c68ac5ae85eb1

# Define tool versions
ARG SOPS_VERSION=v3.9.4
ARG KUBESEAL_VERSION=0.40.0

# Dynamically detect architecture (amd64 / arm64) matching Debian/Ubuntu dpkg standards
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl ca-certificates tar && \
    ARCH=$(dpkg --print-architecture) && \
    \
    # 1. Download and install SOPS
    curl -Lo /usr/local/bin/sops https://github.com/getsops/sops/releases/download/${SOPS_VERSION}/sops-${SOPS_VERSION}.linux.${ARCH} && \
    chmod +x /usr/local/bin/sops && \
    \
    # 2. Download and extract Kubeseal
    curl -L https://github.com/bitnami-labs/sealed-secrets/releases/download/v${KUBESEAL_VERSION}/kubeseal-${KUBESEAL_VERSION}-linux-${ARCH}.tar.gz | tar -xz -C /usr/local/bin kubeseal && \
    chmod +x /usr/local/bin/kubeseal && \
    \
    # Clean up package lists and caches
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*