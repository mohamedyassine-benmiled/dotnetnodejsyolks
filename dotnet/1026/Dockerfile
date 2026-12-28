# .NET 10 (LTS) SDK + Node.js 26 (LTS) + browser libraries
FROM        node:26-bookworm-slim AS node

FROM        ghcr.io/parkervcp/yolks:debian

LABEL       author="Mohamed Yassine Ben Miled" maintainer="Mohamed Yassine Ben Miled"

ARG         TARGETARCH
ARG         DOTNET_SDK_VERSION=10.0.405

ENV         DEBIAN_FRONTEND=noninteractive

USER        root

# The base image is Debian 13 (trixie), where several libraries carry a t64 suffix.
RUN         apt-get update \
            && apt-get upgrade -y \
            && apt-get install -y --no-install-recommends \
                ca-certificates \
                curl \
                git \
                iproute2 \
                libatomic1 \
                libicu76 \
                tini \
                tzdata \
                wget \
                fonts-liberation \
                libasound2t64 \
                libatk-bridge2.0-0t64 \
                libatk1.0-0t64 \
                libatspi2.0-0t64 \
                libcups2t64 \
                libdbus-1-3 \
                libdrm2 \
                libgbm1 \
                libgtk-3-0t64 \
                libnspr4 \
                libnss3 \
                libvulkan1 \
                libwayland-client0 \
                libxcomposite1 \
                libxdamage1 \
                libxfixes3 \
                libxkbcommon0 \
                libxrandr2 \
                xdg-utils \
            && curl -fsSL https://dot.net/v1/dotnet-install.sh -o /tmp/dotnet-install.sh \
            && bash /tmp/dotnet-install.sh --install-dir /usr/share --version "${DOTNET_SDK_VERSION}" \
            && ln -s /usr/share/dotnet /usr/bin/dotnet \
            && rm -rf /tmp/dotnet-install.sh /var/lib/apt/lists/*

COPY        --from=node /usr/local/bin/node /usr/local/bin/node
COPY        --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN         ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
            && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

COPY        --chown=container:container --chmod=755 entrypoint.sh /entrypoint.sh

USER        container
ENV         USER=container HOME=/home/container DOTNET_CLI_TELEMETRY_OPTOUT=1
WORKDIR     /home/container

# Fail the build if a tool cannot start. Skipped for arm64, which is emulated in CI.
RUN         if [ "${TARGETARCH}" = "amd64" ]; then \
                dotnet --version && node --version && npm --version && git --version; \
            fi

STOPSIGNAL  SIGINT

ENTRYPOINT  ["/usr/bin/tini", "-g", "--"]
CMD         ["/entrypoint.sh"]
