[![RU](https://img.shields.io/badge/README-RU-red.svg)](README.ru.md)

# Development Agent Sandbox

A local environment for running AI agents through the command line. OpenCode is also available through a [web interface](#open-opencode-in-a-browser). Agents can work with code and verify their changes in the specified project directory, using a shared Docker-in-Docker container to build images, start applications and databases, and run tests. Published ports let you open the running application in a browser on the host. Agent containers use the Docker API inside DinD without mounting the host Docker socket.

## Why use this setup

- **Agents’ direct access to host files is limited to the mounted workspace.** Compose mounts only `WORKSPACE_DIR` into the agent containers. Your host home directory and other projects stay outside the mount when you choose a dedicated project folder.
- **Agents are installed in container images.** The host needs Docker Engine and Compose with support for privileged containers. The images include the agents and their dependencies.
- **Keep Docker experiments separate from host projects.** DinD manages its own containers, networks, images, and volumes. Its data persists across stack restarts, so agents can reuse images they have already pulled or built.
- **Test the same files you edit on the host.** Compose mounts the selected workspace at the same absolute path in the agents and DinD. Nested containers can mount that path directly, and agents can test your edits without copying files.
- **Switch between agents on the same project.** Agents share the project workspace and can use Docker services that are already running. Each agent keeps its settings, sign-in state, and sessions in its own volume. Start only the agents you need.

## Risks and isolation limits

**Warning.** Image builds use `network: host` so Dockerfiles can reach the npm registry and other external resources directly. This reduces network isolation during builds. Build only from trusted Dockerfiles and disable this setting when the build does not require host networking.

Use this configuration for local development on trusted projects. Use a dedicated virtual machine or another isolated host to run fully untrusted code.

- `agent-dind` uses `privileged: true`, which Docker-in-Docker requires. A privileged container provides a weak security boundary, and vulnerabilities in the kernel or Docker can affect the host.
- Agent containers connect to the DinD Docker API over unencrypted `tcp://dind:2375`. The API port stays unpublished on the host and is reachable by containers on the Compose network.
- Agent containers and DinD mount `WORKSPACE_DIR` at the same absolute path. Code running inside an agent can modify files in every project in that directory, and nested containers can access the same files through bind mounts.
- `read_only`, `cap_drop`, `no-new-privileges`, `tmpfs`, and CPU, memory, and PID limits reduce the impact of errors. These settings provide limited isolation.
- Configuration volumes store agent state and tokens. Give the containers only the secrets they need and keep secret files outside `WORKSPACE_DIR`.
- Application ports bind to `127.0.0.1`. Local processes and users can reach these services.

## Start the full stack

The stack includes the following containers.

- `agent-dind` — Docker daemon
- `kimi-sandbox` — Kimi Code
- `codex-sandbox` — Codex CLI
- `opencode-sandbox` — OpenCode

Copy `.env.example` to `.env` with the command below, then set `WORKSPACE_DIR` to the absolute path of an existing workspace directory. Compose mounts it at the same path inside the containers and reports an error if the variable is unset or empty.

```bash
# Replace the example path in .env with your workspace path.
# WORKSPACE_DIR=/absolute/path/to/your/workspace
cp .env.example .env
```

Agent users default to UID and GID `1000`. Give those users write access to the workspace so they can edit files.

Start the stack from the repository root.

```bash
docker compose up -d --build
```

Stop the stack with this command.

```bash
docker compose down
```

Separate named volumes store each component’s settings and state.

## Run individual agents

Compose starts DinD if needed and waits for its health check to pass before starting the selected agent container.

To run only Kimi, use these commands.

```bash
docker compose up -d --build dind kimi
docker exec -it kimi-sandbox kimi
```

To run only Codex, use these commands.

```bash
docker compose up -d --build dind codex
docker exec -it codex-sandbox codex
```

To run only OpenCode, use these commands.

```bash
docker compose up -d --build dind opencode
docker exec -it opencode-sandbox opencode
```

To start an agent in your current host directory, run the appropriate command from `WORKSPACE_DIR` or one of its subdirectories.

```bash
docker exec -it -w "$PWD" kimi-sandbox kimi
docker exec -it -w "$PWD" codex-sandbox codex
docker exec -it -w "$PWD" opencode-sandbox opencode
```

When you use `docker exec -w`, the agent launcher checks the current directory inside the container. It accepts `WORKSPACE_DIR` and its subdirectories. This check controls where the CLI starts. Mounts and the agent’s own settings govern access to files during a session.

### Open OpenCode in a browser

On the Docker host, open [http://127.0.0.1:4096](http://127.0.0.1:4096) and sign in with the password set in `services.opencode.environment.OPENCODE_PASSWORD` in `compose.yaml`. Replace the placeholder `PASSWORD` with your own password before starting the service. The port is published on the host’s loopback address (`127.0.0.1`).

### Run commands in Codex

Starting Codex and running commands in its Linux sandbox are separate checks. The sandbox requires the container to be allowed to create namespaces. After starting the stack, check this with `docker exec codex-sandbox codex sandbox linux -- /bin/true`. If it reports `bwrap: No permissions to create a new namespace`, the CLI may open, but sandboxed commands will fail on that host.

### Sign in to Kimi

On first launch, enter `/login` in Kimi and choose an authentication method. [Kimi Code documentation](https://moonshotai.github.io/kimi-code/en/guides/getting-started.html#first-launch)

### Sign in to Codex

Browser-based Codex sign-in may fail in this setup. The browser on the host opens the callback at `127.0.0.1:1455`, which it cannot use to reach the temporary OAuth server inside the container.

Use device code sign-in instead.

1. Enable device code sign-in in your account settings.
2. In the Codex console, choose **Sign in with a device code**, or run `docker exec -it codex-sandbox codex login --device-auth` from the host terminal.
3. Open the displayed page on the host, enter the code, and finish signing in.

When Codex uses file-based credential storage, it saves sign-in data in the `codex-config` volume. [Codex authentication documentation](https://learn.chatgpt.com/docs/auth#login-on-headless-devices)

## Dedicated Docker daemon

Compose runs Docker-in-Docker in the `agent-dind` container. The host Docker daemon starts the stack. Docker commands from the agents go to the inner daemon through `DOCKER_HOST=tcp://dind:2375`.

The `docker-data` volume stores images and data managed by DinD. The daemon’s port stays unpublished on the host.

Check the daemon with these commands.

```bash
docker exec agent-dind docker version
docker exec agent-dind docker run --rm hello-world
```

When starting nested containers, use the workspace path you see inside the agent container. The workspace has the same path inside the agents and DinD.

## Access websites and databases from the host

`agent-dind` publishes these host-to-DinD port mappings on `127.0.0.1`.

- `8080 → 80` — Nginx
- `13000–13010 → 3000–3010` — frontend
- `15173–15174 → 5173–5174` — Vite
- `18000–18010 → 8000–8010` — API
- `15432 → 5432` — PostgreSQL
- `13306 → 3306` — MySQL/MariaDB
- `16379 → 6379` — Redis

On hosts running Docker Engine older than 28.0.0, other machines on the same layer-2 network segment may be able to reach ports bound to localhost. [Docker port publishing documentation](https://docs.docker.com/engine/network/port-publishing/)

This example requires the `my-site` image to be available in DinD and the application inside the container to listen on `0.0.0.0:3000`.

```bash
docker exec agent-dind docker run --rm -d -p 3000:3000 my-site
```

The site will be available at `http://localhost:13000`. If the port is already in use, change the left-hand side of the corresponding mapping in `compose.yaml`.

## Aliases

Add these aliases to `~/.bashrc`.

```bash
alias kimi='docker exec -it -w "$PWD" kimi-sandbox kimi'
alias kimi_c='docker exec -it -w "$PWD" kimi-sandbox kimi -c'
alias codex='docker exec -it -w "$PWD" codex-sandbox codex'
alias codex_c='docker exec -it -w "$PWD" codex-sandbox codex resume --last'
alias opencode='docker exec -it -w "$PWD" opencode-sandbox opencode'
alias opencode_c='docker exec -it -w "$PWD" opencode-sandbox opencode --continue'
```

- `kimi` — starts an interactive Kimi session
- `kimi_c` — resumes the most recent Kimi session in the current directory with `-c`
- `codex` — starts an interactive Codex session
- `codex_c` — resumes the most recent Codex session in the current directory with `resume --last`
- `opencode` — starts an interactive OpenCode session
- `opencode_c` — resumes the most recent OpenCode session with `--continue`

Apply the changes to your current shell.

```bash
source ~/.bashrc
type kimi
```

## Update the agents and stack

To update only Kimi, run these commands.

```bash
docker compose build --pull --no-cache kimi
docker compose up -d kimi
```

To update only Codex, run these commands.

```bash
docker compose build --pull --no-cache codex
docker compose up -d codex
```

To update only OpenCode, run these commands.

```bash
docker compose build --pull --no-cache opencode
docker compose up -d opencode
```

To update the DinD image, rebuild the agent images, and restart the stack, run these commands.

```bash
docker compose pull dind
docker compose build --pull --no-cache
docker compose up -d
```

## Open a shell in DinD

```bash
docker exec -it agent-dind sh
```

You can also use Compose.

```bash
docker compose exec dind sh
```

To leave the shell, run `exit` or press `Ctrl-D`.
