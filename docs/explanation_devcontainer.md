## Explanation of contents in .devcontainer

### .devcontainer/devcontainer.json

```
{
    "name": "my_python_uv_codespace_setup",
    "build": { "dockerfile": "Dockerfile"},

    // uv キャッシュを永続化
    "mounts" : [
        "source=uv-cache,target=/home/vscode/.cache/uv,type=volume"
    ],
    "containerEnv": {
        "UV_CACHE_DIR": "/home/vscode/.cache/uv",
        "UV_LINK_MODE": "copy"
    },
    // 初回もしくは再ビルド時にuv lockfileを同期する
    "onCreateCommand": "sudo mkdir -p /home/vscode/.cache/uv && sudo chown -R vscode:vscode /home/vscode/.cache/uv",
    "postCreateCommand": "uv sync --locked",

    "customizations": {
        "vscode": {
            "settings": {
                "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python",
                "python.terminal.activateEnvironment": true 
            },
            "extensions": [
                "ms-python.python",
                "charliermarsh.ruff"
            ]
        }
    },
    "remoteUser": "vscode"
}
```
**作成時の工夫**
"build", ビルドは別のDockerfileを参照している。以下に記載。<br>
"containerEnv.UV_LINK_MODE", 実施しないと以下のwarningがでて面倒だったので対応。<br>

```
warning: Failed to hardlink files; falling back to full copy. This may lead to degraded performance.
         If the cache and target directories are on different filesystems, hardlinking may not be supported.
         If this is intentional, set export UV_LINK_MODE=copy or use --link-mode=copy to suppress this warning.
```

### Dockerfile
基本的には以下リンクを参照して確認されると良い。<br>
[devcontainer Reference](https://containers.dev/implementors/json_reference/)
[Dockerfile Reference](https://docs.docker.com/reference/dockerfile/)

```
# .devcontainer/Dockerfile
FROM mcr.microsoft.com/devcontainers/python:1-3.12-bookworm

RUN curl -LsSf https://astral.sh/uv/install.sh \
  | env UV_UNMANAGED_INSTALL="/usr/local/bin" sh

RUN uv --version
```
**To be modified** <br>
二行目はcurlで引っ張ってきたinstall用のscriptを実行しているのでセキュリティ上微妙かも。社内のから使用の場合はうまく動作しないかもしれない。