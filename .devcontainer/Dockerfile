#. devcontainer/Dockerfile
FROM mcr.microsoft.com/devcontainers/python:1-3.12-bookworm

# uv を /usr/local/binに“非管理”インストール
RUN curl -LsSf https://astral.sh/uv/install.sh | env UV_UNMANAGED_INSTALL="usr/local/bin"

# uv version確認
RUN uv --version