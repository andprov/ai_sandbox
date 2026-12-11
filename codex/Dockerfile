FROM node:22-bookworm-slim

ARG USER_UID=1000
ARG USER_GID=1000

RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates git docker.io \
 && npm install --global --prefix /opt/agent @openai/codex \
 && test -x /usr/bin/docker \
 && /opt/agent/bin/codex --version \
 && rm -rf /var/lib/apt/lists/* /root/.npm

RUN groupmod --new-name codex --gid "${USER_GID}" node \
 && usermod --login codex --uid "${USER_UID}" --gid codex --home /home/codex --move-home --shell /bin/bash node

COPY --chmod=755 agent-workdir /usr/local/bin/codex

USER codex
WORKDIR /workspace

ENTRYPOINT ["codex"]
