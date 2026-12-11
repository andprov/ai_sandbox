FROM node:22-bookworm-slim

ARG USER_UID=1000
ARG USER_GID=1000

RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates git docker.io \
 && npm install --global --prefix /opt/agent @moonshot-ai/kimi-code \
 && test -x /usr/bin/docker \
 && /opt/agent/bin/kimi --version \
 && rm -rf /var/lib/apt/lists/* /root/.npm

RUN groupmod --new-name kimi --gid "${USER_GID}" node \
 && usermod --login kimi --uid "${USER_UID}" --gid kimi --home /home/kimi --move-home --shell /bin/bash node

COPY --chmod=755 agent-workdir /usr/local/bin/kimi

USER kimi
WORKDIR /workspace

ENTRYPOINT ["kimi"]
