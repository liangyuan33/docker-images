# Docker Images

用于长期维护的自用 Docker 镜像。构建出的镜像托管在 GitHub Container Registry (GHCR) 和 Docker Hub。

## 镜像列表

| 镜像 | 说明 |
| --- | --- |
| [`ghcr.io/liangyuan33/caddy:latest`](https://github.com/liangyuan33/docker-images/pkgs/container/caddy) | 集成 Cloudflare DNS 插件的 Caddy 镜像 |
| [`liangyuan3/caddy:latest`](https://hub.docker.com/r/liangyuan3/caddy) | 集成 Cloudflare DNS 插件的 Caddy 镜像 |

首次推送后，在仓库的 **Packages** 页面打开对应包，进入 **Package settings**，在 **Danger Zone** 中将访问权限设为 **Public**。

构建工作流还会推送到 Docker Hub。请在 Docker Hub 创建 `caddy` 仓库，并在 GitHub 仓库的 **Settings → Secrets and variables → Actions** 中添加以下 Repository secrets：

- `DOCKERHUB_USERNAME`：Docker Hub 用户名
- `DOCKERHUB_TOKEN`：Docker Hub Access Token

`DOCKERHUB_USERNAME` 请设置为 `liangyuan3`。
