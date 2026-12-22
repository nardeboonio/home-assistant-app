# syntax=docker/dockerfile:1
#
# Nardeboon for Home Assistant: the node (nardeboond) and its CLI (nardeboon),
# as they are in Nardeboon's own image, with a start script and a small page.
# The workflow keeps NB_VERSION at the latest stable release.

ARG NB_VERSION=0.1.82

FROM ghcr.io/nardeboonio/nardeboon:${NB_VERSION} AS nardeboon

FROM alpine:3.23

# busybox-extras has the page's web server; curl asks Home Assistant; nftables
# is what the node carries others' traffic with; iptables lets that traffic past
# Docker's own rules.
RUN apk add --no-cache \
    busybox-extras \
    ca-certificates \
    curl \
    iptables \
    iptables-legacy \
    jq \
    nftables \
    tzdata

COPY --from=nardeboon /usr/bin/nardeboon /usr/bin/nardeboon
COPY --from=nardeboon /usr/sbin/nardeboond /usr/sbin/nardeboond
COPY rootfs /

RUN nardeboon version

# What Home Assistant reads from an image that is built outside its own tools.
ARG BUILD_VERSION=dev
LABEL io.hass.version="${BUILD_VERSION}" \
      io.hass.type="app" \
      io.hass.arch="aarch64|amd64" \
      org.opencontainers.image.title="Nardeboon for Home Assistant" \
      org.opencontainers.image.description="Reach Home Assistant, and the rest of your home, from anywhere." \
      org.opencontainers.image.url="https://nardeboon.io" \
      org.opencontainers.image.documentation="https://github.com/nardeboonio/home-assistant-app/blob/main/nardeboon/DOCS.md" \
      org.opencontainers.image.source="https://github.com/nardeboonio/home-assistant-app" \
      org.opencontainers.image.vendor="Nardeboon"

# Healthy while the node answers, connected or not: a restart, which Home
# Assistant's watchdog would do, doesn't bring back a home's internet.
HEALTHCHECK --interval=60s --timeout=10s --start-period=60s \
    CMD nardeboon status --json | grep -q '"ok":true'

CMD ["/usr/bin/nardeboon-app"]
