# Docker Dev Container Template

A reusable development environment template built with **Docker, Docker Compose, and Visual Studio Code Dev Containers**.

The environment comes preconfigured with **Bun and React + TypeScript (Vite)** as a starter project. It provides an isolated and reproducible development environment without requiring development tools to be installed directly on the host machine.

## Features

- **Docker:** Isolated development environment using containers.
- **Docker Compose:** Service configuration and management.
- **Dev Containers:** Integration with Visual Studio Code.
- **Bun:** JavaScript runtime and package manager.
- **React + TypeScript:** Starter project generated using the official Vite template.
- **Bind mounts:** Access project files directly from the host machine.

The project structure also allows you to add other services in the future, such as databases or APIs, depending on your project requirements.

## Requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) or Docker Engine.
- [Visual Studio Code](https://code.visualstudio.com/).
- [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).

**Windows:** Docker Desktop with the WSL 2 backend is recommended.

You don't need to install Bun on your host machine. It is already available inside the development container.

## Project Structure

```text
.
├── .devcontainer/
│   └── devcontainer.json
├── web/
│   ├── Dockerfile
│   ├── package.json
│   └── .gitignore
├── docker-compose.yaml
├── LICENSE
└── README.md
```

- `.devcontainer/`: VS Code Dev Containers configuration.
- `web/`: Application source code and Docker build context.
- `docker-compose.yaml`: Service, port, and volume definitions.

## Getting Started

### 1. Start Docker

Make sure Docker Desktop or Docker Engine is running.

### 2. Open the repository in VS Code

Open the repository's root directory in VS Code, not just the `web/` folder.

### 3. Build and open the Dev Container

Press `Ctrl + Shift + P` and run:

```text
Dev Containers: Reopen in Container
```

VS Code will use the configuration in `.devcontainer/` and Docker Compose to build and open the development environment.

### 4. Install dependencies

Once inside the container, open a terminal and run:

```bash
bun install
```

The working directory is `/app`, which corresponds to the `web/` directory on your host machine.

The `web/` directory is mounted using a **bind mount**. Therefore, dependencies are installed in `web/node_modules`, and changes made inside the container are reflected directly in your host machine.

### 5. Start the development server

```bash
bun run dev
```

The application will be available at:

http://localhost:5173

Vite is already configured to listen on `0.0.0.0`, and port `5173` is published through Docker Compose.

## Customization

This template is designed to be reused across different projects.

When starting a new project, you can customize:

- The project name in `package.json`.
- The Dev Container name, if needed.
- Services, ports, and volumes in `docker-compose.yaml`.
- The contents of `web/` according to your project's requirements.

The initial React + TypeScript application can be replaced with another project without changing the purpose of the underlying infrastructure.

## References

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [VS Code Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers)
- [Bun Documentation](https://bun.com/docs)
- [Vite Documentation](https://vite.dev/)