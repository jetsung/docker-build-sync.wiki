流水线 ([build-image.yml](https://github.com/jetsung/docker-build-sync/blob/main/.github/workflows/build-image.yml)): 根据 Dockerfile 构建多架构镜像并推送至 GHCR。

## 镜像列表

| 镜像名 | 镜像地址 | Dockerfile | 说明 | 当前使用 |
| :--- | :--- | :--- | :--- | :--- |
| `jetsung/python-bun-git` | `ghcr.io/jetsung/python-bun-git` | [Dockerfile](https://raw.atomgit.com/jetsung/deveco-linux/raw/main/Dockerfile) | 基镜像：`oven/bun:1.4-debian`、环境：`bun、python、zensical`   | [deveco-linux](https://atomgit.com/jetsung/deveco-linux/blob/main/.woodpecker/nightly.yml) | 