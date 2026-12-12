FROM node:22-bookworm-slim

ARG USER_UID=1000
ARG USER_GID=1000

RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates git docker.io \
 && npm install --global --prefix /opt/agent @opencode/cli \
 && test -x /usr/bin/docker \
 && /opt/agent/bin/opencode --version \
 && rm -rf /var/lib/apt/lists/* /root/.npm

RUN groupmod --new-name opencode --gid "${USER_GID}" node \
 && usermod --login opencode --uid "${USER_UID}" --gid opencode --home /home/opencode --move-home --shell /bin/bash node

COPY --chmod=755 agent-workdir /usr/local/bin/opencode

USER opencode
WORKDIR /workspace

ENTRYPOINT ["opencode"]
