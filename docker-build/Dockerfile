# 2026-11-23 multi-arch index for 5.3.0_v2.1.3-ls489. Same digest as latest that day.
# Do not float the tag. A rebuild must not silently change qBittorrent.
FROM linuxserver/qbittorrent:5.3.0_v2.1.3-ls489@sha256:a8083a3337a175e84374e3c8cf34ab76566c54502a2e8580e53b6deaa5b2f619

# gcompat and libc6-compat are needed for the glibc AdGuard binary on Alpine.
# iproute2 is required to pin the interface MAC before the CLI reads it.
RUN apk add --no-cache \
    curl \
    gcompat \
    libc6-compat \
    tar \
    gzip \
    ca-certificates \
    sed \
    grep \
    gawk \
    dos2unix \
    iproute2

ENV USER=root

# The v1.8.2 install.sh still downloads 1.7.12. Fetch the release archive.
# AdGuard published no checksum file. These are SHA256 of the official v1.8.2
# assets. Change them in the same edit as ADGUARD_VERSION.
ARG ADGUARD_VERSION=1.8.2
RUN set -eu; \
    case "$(uname -m)" in \
      x86_64) asset="linux-x86_64"; sum="7e78aff6e890435ec8f67390a228282cabfa16d39a8fefbf908a5a0176bc61cb" ;; \
      aarch64) asset="linux-aarch64"; sum="3de54a9f31352d4d9a1262efc17c979dc5fdeca6c5ae8d06242b3438b38a5575" ;; \
      armv7l) asset="linux-armv7"; sum="87dd75e8d76871b1ef99911c43a147740f6f5d906010a238f8409cb345849f50" ;; \
      *) echo "unsupported arch: $(uname -m)"; exit 1 ;; \
    esac; \
    curl -fsSL -o /tmp/adguard.tgz \
      "https://github.com/AdguardTeam/AdGuardVPNCLI/releases/download/v${ADGUARD_VERSION}/adguardvpn-cli-${ADGUARD_VERSION}-${asset}.tar.gz"; \
    got="$(sha256sum /tmp/adguard.tgz | awk '{print $1}')"; \
    if [ "$got" != "$sum" ]; then \
      echo "AdGuard CLI hash mismatch for ${asset}"; \
      echo "expected ${sum}"; \
      echo "got      ${got}"; \
      exit 1; \
    fi; \
    mkdir -p /opt/adguardvpn_cli; \
    tar -xzf /tmp/adguard.tgz -C /opt/adguardvpn_cli --strip-components=1; \
    ln -sf /opt/adguardvpn_cli/adguardvpn-cli /usr/local/bin/adguardvpn-cli; \
    rm -f /tmp/adguard.tgz; \
    adguardvpn-cli --version

COPY root/ /

RUN dos2unix \
        /etc/s6-overlay/s6-rc.d/adguardvpn/type \
        /etc/s6-overlay/s6-rc.d/adguardvpn/run \
        /etc/s6-overlay/s6-rc.d/vpn-tun-up/type \
        /etc/s6-overlay/s6-rc.d/vpn-tun-up/up \
        /custom-cont-init.d/01-adguard-setup \
        /usr/local/lib/adguard-persist.sh \
        /usr/local/bin/adguard-login \
    && chmod +x \
        /custom-cont-init.d/* \
        /etc/s6-overlay/s6-rc.d/adguardvpn/run \
        /etc/s6-overlay/s6-rc.d/vpn-tun-up/up \
        /usr/local/lib/adguard-persist.sh \
        /usr/local/bin/adguard-login
