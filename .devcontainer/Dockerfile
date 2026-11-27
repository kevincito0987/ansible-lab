# 1. Imagen base ligera sobre Debian Bookworm
FROM mcr.microsoft.com/devcontainers/base:bookworm

LABEL org.opencontainers.image.title="ansible-control-dev" \
      org.opencontainers.image.description="Entorno de desarrollo endurecido para Ansible Control Node" \
      org.opencontainers.image.version="1.0.0"

ENV DEBIAN_FRONTEND=noninteractive

USER root

# 2. Instalación mínima de dependencias del sistema y Python 3
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
    git \
    curl \
    ca-certificates \
    openssh-client \
    sshpass \
    python3 \
    python3-pip \
    python3-venv \
    pipx \
 && apt-get clean \
 && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# 3. Directorios de trabajo, caché y SSH para el usuario 'vscode'
RUN mkdir -p \
      /workspaces \
      /home/vscode/.vscode-server \
      /home/vscode/.ssh \
      /home/vscode/.ansible \
      /home/vscode/.cache/pip \
 && chmod 700 /home/vscode/.ssh \
 && chown -R vscode:vscode /workspaces /home/vscode

ENV PIPX_HOME="/home/vscode/.local/share/pipx" \
    PIPX_BIN_DIR="/home/vscode/.local/bin" \
    ANSIBLE_HOME="/home/vscode/.ansible" \
    PATH="/home/vscode/.local/bin:${PATH}"

# 4. Instalación de Ansible 12.3.0 (compatible con Python 3.11 de Bookworm)
ARG ANSIBLE_VERSION="12.3.0"
USER vscode
RUN pipx install --include-deps "ansible==${ANSIBLE_VERSION}" \
 && pipx inject ansible ansible-lint

WORKDIR /workspaces

USER vscode