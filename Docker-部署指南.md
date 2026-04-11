TelegramStickerPorter 支持通过 Docker 容器化部署，提供 **linux/amd64** 和 **linux/arm64** 多架构支持。

## 目录

- [快速开始](#快速开始)
- [Docker 安装](#docker-安装)
- [部署方式](#部署方式)
- [配置说明](#配置说明)
- [管理命令](#管理命令)
- [故障排除](#故障排除)
- [支持](#支持)
- [许可证](#许可证)

## 快速开始

```bash
docker pull ghcr.io/riniba/telegramstickerporter:latest

docker run -d \
  --name telegram-sticker-porter \
  --restart unless-stopped \
  -p 5005:5005 \
  -e Telegram__BotToken="你的 BotToken" \
  ghcr.io/riniba/telegramstickerporter:latest

docker logs telegram-sticker-porter
```

> ⚠️ 注意：本项目默认监听 `5005` 端口，不包含网页界面，运行后可在日志中查看启动状态。

## Docker 安装

### Windows 用户

1. 下载并安装 [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop)
2. 按提示完成安装并重启电脑
3. 启动 Docker Desktop

系统要求：

- Windows 10/11 64位
- 启用 WSL 2 或 Hyper-V

### macOS 用户

1. 下载 Docker Desktop for Mac
   - Intel 芯片：选择 Intel 版本
   - Apple 芯片：选择 Apple Chip 版本
2. 拖入 Applications 文件夹
3. 启动 Docker Desktop

### Linux 用户

#### Ubuntu/Debian

```bash
sudo apt update
sudo apt install apt-transport-https ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
```

#### CentOS/RHEL/Rocky Linux

```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER
```

#### 验证安装

```bash
docker --version
docker run hello-world
```

> **注意**：如果遇到权限错误 `permission denied while trying to connect to the Docker daemon socket`，请执行以下命令后重新登录：
> 
> ```bash
> # 重新登录以应用用户组变更
> newgrp docker
> # 或者注销后重新登录系统
> ```

## 部署方式

### 基础部署（使用环境变量）

```bash
docker run -d \
  --name telegram-sticker-porter \
  --restart unless-stopped \
  -p 5005:5005 \
  -e ASPNETCORE_ENVIRONMENT=Production \
  -e Telegram__BotToken="你的 BotToken" \
  ghcr.io/riniba/telegramstickerporter:latest
```

### 数据持久化部署（挂载数据目录）

```bash
mkdir -p ~/telegram-sticker-porter-data

docker run -d \
  --name telegram-sticker-porter \
  --restart unless-stopped \
  -p 5005:5005 \
  -v ~/telegram-sticker-porter-data:/app \
  -e Telegram__BotToken="你的 BotToken" \
  ghcr.io/riniba/telegramstickerporter:latest
```

### Docker Compose 部署（推荐）

创建 `docker-compose.yml` 文件：

```yaml
version: '3.8'

services:
  telegram-sticker-porter:
    image: ghcr.io/riniba/telegramstickerporter:latest
    container_name: telegram-sticker-porter
    restart: unless-stopped
    ports:
      - "5005:5005"
    volumes:
      - ./data:/app
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - Telegram__BotToken=你的 BotToken
```

启动服务：

```bash
docker-compose up -d
```

## 配置说明

### 默认配置

- 监听端口：5005
- 环境：Production
- 配置文件位置：`/app/appsettings.Production.json`

### 配置项说明

以下是默认配置文件的结构示例：

```json
{
  "$schema": "https://gitee.com/dotnetchina/Furion/raw/v4/schemas/v4/furion-schema.json",
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Information"
    }
  },
  "AppSettings": {
    "InjectSpecificationDocument": false
  },
  "Telegram": {
    "BotToken": "你的 BotToken"
  },
  "AllowedHosts": "*"
}
```

### 方法 1：使用环境变量（推荐）

```bash
-e Telegram__BotToken=你的 BotToken
```

### 方法 2：挂载配置文件

```bash
cat > appsettings.Production.json << EOF
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Information"
    }
  },
  "AppSettings": {
    "InjectSpecificationDocument": false
  },
  "Telegram": {
    "BotToken": "你的 BotToken"
  },
  "AllowedHosts": "*"
}
EOF

docker run -d \
  --name telegram-sticker-porter \
  --restart unless-stopped \
  -p 5005:5005 \
  -v $(pwd)/appsettings.Production.json:/app/appsettings.Production.json \
  -v ~/telegram-sticker-porter-data:/app \
  ghcr.io/riniba/telegramstickerporter:latest
```

## 管理命令

### 基本操作

```bash
# 查看运行中的容器
docker ps

# 查看日志
docker logs telegram-sticker-porter

# 实时查看日志
docker logs -f telegram-sticker-porter

# 进入容器
docker exec -it telegram-sticker-porter /bin/sh

# 重启容器
docker restart telegram-sticker-porter

# 停止容器
docker stop telegram-sticker-porter

# 启动容器
docker start telegram-sticker-porter

# 删除容器
docker rm telegram-sticker-porter
```

### 更新应用

```bash
# 拉取最新镜像
docker pull ghcr.io/riniba/telegramstickerporter:latest

# 停止并删除旧容器
docker stop telegram-sticker-porter
docker rm telegram-sticker-porter

# 运行新容器
docker run -d \
  --name telegram-sticker-porter \
  --restart unless-stopped \
  -p 5005:5005 \
  -v ~/telegram-sticker-porter-data:/app \
  -e Telegram__BotToken="你的 BotToken" \
  ghcr.io/riniba/telegramstickerporter:latest
```

### 使用 Docker Compose 更新

```bash
# 拉取最新镜像并重启服务
docker-compose pull
docker-compose up -d
```

## 故障排除

### 常见问题及解决方案

#### 1. 端口占用问题

```bash
# 检查端口占用
netstat -tulpn | grep :5005
# 或使用 ss 命令
ss -tulpn | grep :5005

# 解决方案：更换端口
docker run -d \
  --name telegram-sticker-porter \
  --restart unless-stopped \
  -p 5001:5005 \
  -e Telegram__BotToken="你的 BotToken" \
  ghcr.io/riniba/telegramstickerporter:latest
```

#### 2. 容器启动失败

```bash
# 查看详细日志
docker logs telegram-sticker-porter

# 检查容器状态
docker ps -a

# 检查镜像是否正确
docker images | grep telegramstickerporter
```

#### 3. BotToken 配置错误

检查 BotToken 是否正确设置：

```bash
# 检查环境变量
docker exec telegram-sticker-porter env | grep Telegram
```

#### 4. 网络连接问题

```bash
# 测试网络连接
docker exec telegram-sticker-porter ping api.telegram.org

# 检查 DNS 解析
docker exec telegram-sticker-porter nslookup api.telegram.org
```

#### 5. 资源不足

```bash
# 检查容器资源使用情况
docker stats telegram-sticker-porter

# 清理 Docker 资源
docker system prune

# 清理未使用的镜像
docker image prune
```

#### 6. 权限问题

```bash
# 检查挂载目录权限
ls -la ~/telegram-sticker-porter-data

# 修复权限（如果需要）
sudo chown -R $USER:$USER ~/telegram-sticker-porter-data
```

#### 7. Docker 权限问题

如果遇到 `permission denied while trying to connect to the Docker daemon socket` 错误：

```bash
# 检查当前用户是否在 docker 组中
groups $USER

# 如果没有显示 docker 组，重新添加用户到 docker 组
sudo usermod -aG docker $USER

# 重新应用用户组变更（无需重启）
newgrp docker

# 或者重启 Docker 服务
sudo systemctl restart docker

# 验证修复
docker run hello-world
```

#### 8. Docker 服务状态问题

```bash
# 检查 Docker 服务状态
sudo systemctl status docker

# 启动 Docker 服务
sudo systemctl start docker

# 设置开机自启
sudo systemctl enable docker

# 检查 Docker socket 权限
ls -la /var/run/docker.sock
```

## 支持

- GitHub Issues: https://github.com/Riniba/TelegramStickerPorter/issues
- 项目 Wiki: https://github.com/Riniba/TelegramStickerPorter/wiki
- Telegram 联系作者: https://t.me/Riniba
- Telegram 用户交流群: https://t.me/RinibaGroup
- Telegram 发布频道: https://t.me/RinibaChannel

## 许可证

本项目基于 MIT 许可证开源。详情请查看 [LICENSE](https://github.com/Riniba/TelegramStickerPorter/blob/main/LICENSE)
