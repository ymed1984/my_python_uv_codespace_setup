# .devcontainer/Dockerfile
FROM mcr.microsoft.com/devcontainers/python:1-3.12-bookworm

RUN curl -LsSf https://astral.sh/uv/install.sh \
  | env UV_UNMANAGED_INSTALL="/usr/local/bin" sh

RUN uv --version