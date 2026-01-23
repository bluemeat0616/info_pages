# GitHub Actions 自动化部署配置指南

本文档以本项目的腾讯云部署流程为例，详细介绍如何使用 GitHub Actions 实现前端项目的自动化构建与部署。

## 1. 什么是 GitHub Actions？

GitHub Actions 是 GitHub 提供的持续集成/持续部署 (CI/CD) 服务。通过它，我们可以自动化地构建、测试和部署代码。

**核心概念：**
*   **Workflow (工作流)**: 自动化的过程，在 `.github/workflows` 目录下的 YAML 文件中定义。
*   **Event (事件)**: 触发工作流的活动，如 `push` (推送代码)、`pull_request` (提交 PR) 等。
*   **Job (任务)**: 工作流中运行的一组步骤，默认并行运行。
*   **Step (步骤)**: 任务中的具体操作，可以是执行 Shell 命令或使用 Action。
*   **Action (动作)**: 可复用的代码单元，如 `actions/checkout` (检出代码)。

## 2. 配置文件解析

本项目的部署配置文件位于：[.github/workflows/deploy-tencent.yml](file:///home/g/vibe-coding/info_pages/.github/workflows/deploy-tencent.yml)

### 2.1 触发规则 (`on`)

```yaml
on:
  push:
    branches:
      - tencent
```
*   **含义**: 当代码被推送到 `tencent` 分支时，自动触发此工作流。
*   **应用场景**: 区分生产环境 (`main` 分支) 和测试环境 (`tencent` 分支)，实现分环境部署。

### 2.2 任务定义 (`jobs`)

```yaml
jobs:
  deploy:
    name: Deploy to Server
    runs-on: ubuntu-latest  # 指定运行环境为最新的 Ubuntu 容器
```

### 2.3 核心步骤 (`steps`)

整个部署过程分为四个关键阶段：

#### 阶段一：检出代码
```yaml
- name: Checkout code
  uses: actions/checkout@v4
```
*   使用官方 Action 将仓库代码下载到运行容器中。

#### 阶段二：构建与准备 (Artifacts)
```yaml
- name: Prepare artifacts
  run: |
    mkdir dist
    rsync -av --exclude='.git' ... ./ dist/
```
*   **优化点**: 这里没有直接上传整个项目，而是先创建一个纯净的 `dist` 目录。
*   **作用**: 排除 `.git`、文档、密钥等无关文件，显著减小传输体积，提升部署速度。

#### 阶段三：文件传输 (SCP)
```yaml
- name: Copy files to server
  uses: appleboy/scp-action@v0.1.7
  with:
    host: ${{ secrets.TENCENT_HOST }}
    # ... 其他敏感信息使用 secrets 变量
    source: "dist/*"
    target: "/root/projects/info_pages"
    strip_components: 1
```
*   使用 `scp-action` 将本地准备好的 `dist` 目录内容上传到服务器指定目录。
*   **安全**: 所有敏感信息（IP、用户名、私钥）都通过 `${{ secrets.XXX }}` 引用，不直接暴露在代码中。

#### 阶段四：远程部署 (SSH + Docker)
```yaml
- name: Deploy with Docker Nginx
  uses: appleboy/ssh-action@v1.0.3
  with:
    # ... 连接信息
    script: |
      # 1. 验证 Nginx 配置 (安全检查)
      docker run --rm ... nginx:alpine nginx -t
      
      # 2. 停止旧容器 & 启动新容器
      docker stop info_pages_container
      docker run -d -p 8070:80 ... nginx:alpine
```
*   **配置验证**: 在重启服务前，先运行 `nginx -t` 检查配置文件语法。如果配置有误，部署会立即失败，避免搞挂线上服务。
*   **容器化**: 使用 Docker 运行 Nginx，隔离环境，便于管理。

## 3. 配置指南

要实现上述流程，你需要完成以下配置：

### 3.1 服务器准备
确保你的腾讯云服务器已安装 Docker：
```bash
curl -fsSL https://get.docker.com | bash
```

### 3.2 Secrets 配置 (关键)
为了安全地连接服务器，我们需要在 GitHub 仓库中配置 Secrets。

**位置**: Settings -> Secrets and variables -> Actions

需要配置的变量：
| 变量名 | 说明 |
| :--- | :--- |
| `TENCENT_HOST` | 服务器公网 IP |
| `TENCENT_USERNAME` | SSH 用户名 (如 root) |
| `TENCENT_KEY` | SSH 私钥 (生成方法见下文) |

> **详细教程**: 关于如何生成和配置 SSH Key，请阅读 [secrets/配置key.md](file:///home/g/vibe-coding/info_pages/secrets/配置key.md)

### 3.3 Nginx 配置
项目根目录下的 [nginx.conf](file:///home/g/vibe-coding/info_pages/nginx.conf) 定义了 Web 服务器的行为。
*   如果修改了端口或路径，需要同步修改 Workflow 文件中的 `docker run` 命令参数。

## 4. 常见问题排查

1.  **部署失败：Host key verification failed**
    *   原因：GitHub Actions 容器不认识你的服务器指纹。
    *   解决：`ssh-action` 通常会自动处理，如果不行，检查 `known_hosts` 配置或使用 `script` 参数手动添加。

2.  **部署成功但访问不了**
    *   检查服务器防火墙 (安全组) 是否放行了端口 (本项目为 `8070`)。
    *   检查 Nginx 容器是否在运行: `docker ps`。
    *   查看容器日志: `docker logs info_pages_container`。

3.  **权限拒绝 (Permission denied)**
    *   确保 SSH Key 对应的用户有权限操作目标目录 (`/root/projects/info_pages`)。
    *   确保该用户有权限执行 Docker 命令。
