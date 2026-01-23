服务商：

- 腾讯云 CloudBase: https://tcb.cloud.tencent.com/dev#/overview


- 帽子云: https://www.maoziyun.com/


- 阿里云 Codeup + 静态网站托管（云效）: https://codeup.aliyun.com

## 自动化部署说明 (GitHub Actions)

本项目已配置 GitHub Actions 自动部署流程。

### 触发条件
- 代码合并到 `tencent` 分支并推送时自动触发。

### 部署环境
- 目标服务器：腾讯云服务器
- 运行环境：Docker Nginx 容器
- 端口映射：主机 8070 -> 容器 80

### 配置步骤

1. **服务器准备**
   确保目标服务器已安装 Docker。如果未安装，请在服务器执行：
   ```bash
   curl -fsSL https://get.docker.com | bash
   ```

2. **GitHub Secrets 配置**
   在项目仓库的 `Settings` -> `Secrets and variables` -> `Actions` 中添加以下 Secrets：

   | Name | Value | 说明 |
   |------|-------|------|
   | `TENCENT_HOST` | 服务器公网 IP | 例如：1.2.3.4 |
   | `TENCENT_USERNAME` | SSH 用户名 | 通常为 `root` 或 `ubuntu` |
   | `TENCENT_KEY` | SSH 私钥内容 | `~/.ssh/id_rsa` 的内容，需包含 `-----BEGIN ...` |

### 工作流详情
文件路径: `.github/workflows/deploy-tencent.yml`

流程：
1. 检出代码。
2. 通过 SCP 将文件复制到服务器 `/root/projects/info_pages` 目录。
3. 通过 SSH 远程执行命令：
   - 停止并删除旧容器 `info_pages_container`。
   - 启动新容器，挂载目录并映射端口 8070。
