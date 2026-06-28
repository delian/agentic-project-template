# syntax=docker/dockerfile:1.7
# Build with BuildKit for cache mounts: DOCKER_BUILDKIT=1 docker build ...
FROM mcr.microsoft.com/devcontainers/base:noble

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV DEBIAN_FRONTEND=noninteractive \
    NPM_CONFIG_CACHE=/root/.npm \
    PIPX_BIN_DIR=/usr/local/bin \
    PIPX_HOME=/usr/local/pipx

ARG NODE_MAJOR=24

# Keep apt package downloads so BuildKit cache mounts accelerate rebuilds.
RUN rm -f /etc/apt/apt.conf.d/docker-clean \
  && echo 'Binary::apt::APT::Keep-Downloaded-Packages "true";' > /etc/apt/apt.conf.d/keep-cache

RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
  --mount=type=cache,target=/var/lib/apt,sharing=locked \
  apt-get update \
  && apt upgrade -y \
  && apt-get install -y --no-install-recommends ca-certificates curl gnupg wget \
  && install -m 0755 -d /etc/apt/keyrings \
  && curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key \
    | gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg \
  && chmod a+r /etc/apt/keyrings/nodesource.gpg \
  && echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_${NODE_MAJOR}.x nodistro main" \
    > /etc/apt/sources.list.d/nodesource.list \
  && wget -q https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb \
  && dpkg -i cuda-keyring_1.1-1_all.deb \
  && rm -f cuda-keyring_1.1-1_all.deb \
  && apt-get update \
  && apt-get install -y --no-install-recommends \
    astyle \
    build-essential \
    cmake \
    cmake-curses-gui \
    cppcheck \
    cpplint \
    cuda-toolkit-13 \
    doxygen \
    doxygen-gui \
    dotnet-sdk-10.0 \
    g++-13 \
    g++-14 \
    gcc-13 \
    gcc-14 \
    gdb \
    git \
    graphviz \
    lcov \
    lldb \
    libasound2-dev \
    libboost-all-dev \
    libbson-dev \
    libck-dev \
    libconfig++-dev \
    libconfig-dev \
    libcxxopts-dev \
    libeigen3-dev \
    libgbm1 \
    libgl1-mesa-dev \
    libgl1-mesa-dri \
    libglew-dev \
    libglfw3-dev \
    libglm-dev \
    libglu1-mesa-dev \
    libglx-mesa0 \
    libgtest-dev \
    libimgui-dev \
    libopencv-dev \
    libpoco-dev \
    libx11-dev \
    libxext-dev \
    libxi-dev \
    libxi6 \
    libxinerama-dev \
    libxkbcommon-dev \
    libxrandr-dev \
    libxrandr2 \
    libxrender1 \
    libxss1 \
    libxtst6 \
    libxxf86vm-dev \
    mesa-utils \
    mesa-va-drivers \
    mesa-vdpau-drivers \
    mesa-vulkan-drivers \
    ninja-build \
    nlohmann-json3-dev \
    nodejs \
    nvtop \
    pipx \
    pkg-config \
    python-is-python3 \
    python3-dev \
    python3-pip \
    python3-autopep8 \
    black \
    qt6-base-dev \
    qt6-base-dev-tools \
    texlive-full \
    uncrustify \
    x11-apps \
    x11-utils \
    x11-xserver-utils \
    xauth \
    xvfb \
  && rm -rf /var/lib/apt/lists/*

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/

# RUN --mount=type=cache,target=/root/.cache/pip,sharing=locked \
#   pipx install ruff

RUN --mount=type=cache,target=/root/.npm,sharing=locked \
  npm install -g @google/gemini-cli @kilocode/cli opencode-ai

RUN curl -fsSL https://chatgpt.com/codex/install.sh | CODEX_NON_INTERACTIVE=1 bash
RUN curl -fsSL https://cursor.com/install | bash
RUN curl -fsSL https://claude.ai/install.sh | bash

RUN touch /home/vscode/.Xauthority && chown vscode:vscode /home/vscode/.Xauthority \
  && mkdir -p /dev/dri && (chmod 666 /dev/dri/* 2>/dev/null || true)