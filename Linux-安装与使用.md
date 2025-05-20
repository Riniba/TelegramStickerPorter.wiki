
# 🐧 Linux 安装与使用指南（推荐使用 1Panel 或 宝塔）

本程序支持在 Ubuntu / Debian 等 Linux 系统中运行。**推荐使用 1Panel 或 宝塔 面板部署，简单高效。**

> ⚠️ 注意：服务器必须可以直连 Telegram，否则程序将无法正常运行。请确保未被防火墙/运营商屏蔽或已配置系统代理。

---

## 📦 第一步：下载软件包

请前往 [Releases 页面](../../TelegramStickerPorter/releases)，根据服务器架构下载对应的压缩包：

- ✅ Linux x64（绝大多数服务器）：`TelegramStickerPorter-linux-x64.zip`
- 📱 Linux arm64（树莓派、部分云函数）：`TelegramStickerPorter-linux-arm64.zip`

下载后将压缩包上传至服务器目录，例如 `/opt/TelegramStickerPorter`。

---

## 🤖 第二步：申请 Bot Token

1. 在 Telegram 中搜索并进入 [`@BotFather`](https://t.me/BotFather)
2. 发送 `/newbot` 创建机器人
3. 按提示输入名称和用户名
4. 创建成功后，BotFather 会返回一段形如：

   ```
   123456789:AAEXAMPLEEXAMPLETOKENxxxxxxxxxx
   ```

5. 保存该 `Bot Token`，后续配置需要

---

## 🚀 第三步：部署方式一 - 使用 1Panel（推荐）

### 🛠 1Panel 是什么？

[1Panel](https://1panel.cn/) 是一个轻量级服务器运维面板，支持自定义服务管理，部署便捷。
[1Panel安装教程](https://1panel.cn/docs/installation/online_installation/)
安装完成后进行下一步
---

### ✅ 部署流程（详细步骤）：

#### 1. 上传并解压程序包
1. 登录 1Panel 面板后台
2. 左侧点击「**文件管理器**」
3. 进入你希望部署的目录（推荐路径：`/opt/TelegramStickerPorter`）
4. 上传你下载的 zip 包（如 `TelegramStickerPorter-linux-x64.zip`）
5. 双击解压 zip 包，解压后路径如下所示：

```
/opt/TelegramStickerPorter
```

#### 2. 配置 `appsettings.json`
1. 找到并编辑以下文件：

```
/opt/TelegramStickerPorter/appsettings.json
```

填写你的 Bot Token：

```json
{
  "Telegram": {
    "BotToken": "YOUR_BOT_TOKEN"
  }
}
```

将 `"YOUR_BOT_TOKEN"` 替换为你从 @BotFather 获取的 Token。

#### 3. 配置权限

为确保程序可执行，需设置运行权限：

1. 回到 1Panel 后台 → 左侧点击「**文件管理器**」
2. 进入目录 `/opt/TelegramStickerPorter/`
3. 选中所有文件，点击上面的编辑权限
4. 设置如下：

| 项目     | 设置值 |
| -------- | ------ |
| 权限     | `0777` |
| 所属用户 | `root` |
| 用户组   | `root` |

5. 点击「确定」保存权限

> ✅ 所有子文件和子目录将自动继承权限


#### 4. 使用进程守护（Supervisor）启动 Bot

1. 在 1Panel 左侧导航栏点击 **工具箱 > 进程守护**
2. 如未安装Supervisor请自行参考1panel教程安装-->[Supervisor教程](https://1panel.cn/docs/user_manual/toolbox/supervisor/?h=supervisor)
3. 点击右上角「创建守护进程」
4. 填写以下配置：

| 项目     | 内容                                                         |
| -------- | ------------------------------------------------------------ |
| 名称     | `TelegramStickerPorter`                                      |
| 启动用户 | `root`                                       |
| 启动命令 | `/opt/TelegramStickerPorter/TelegramStickerPorter` |
| 启动目录 | `/opt/TelegramStickerPorter`         |
| 进程数量 | `1`                                                     |


5. 点击「确认」，然后在守护进程列表中点击「启动」
6. 切换到【应用日志】，确认日志输出为：

   ```
   机器人正常运行中
   ```

表示部署成功！

---

## 🚀 第三步：部署方式二 - 使用宝塔面板

### 🛠 宝塔面板是什么？

[宝塔面板](https://www.bt.cn/) 是国内广泛使用的 Linux 可视化管理面板，支持服务、网站、任务计划等管理。
[宝塔安装教程](https://www.bt.cn/new/download.html)
安装完成后进行下一步
---

### ✅ 部署流程（详细步骤）：

#### 1. 上传并解压程序包

1. 登录宝塔面板后台
2. 左侧点击「**文件**」
3. 进入你希望部署的目录（推荐路径：`/www/server/telegram-sticker-porter`）
4. 上传你下载的 zip 包（如 `TelegramStickerPorter-linux-x64.zip`）
5. 双击解压 zip 包，解压后路径如下所示：

```
/www/server/TelegramStickerPorter
```

#### 2. 编辑 `appsettings.json`

在宝塔的文件管理器中，编辑 `appsettings.json`：

```json
{
  "Telegram": {
    "BotToken": "YOUR_BOT_TOKEN"
  }
}
```

#### 3. 配置权限

为确保程序可执行，需设置运行权限：

1. 回到 宝塔后台 → 左侧点击「**文件**」
2. 进入目录 `/www/server/TelegramStickerPorter/`
3. 选中所有文件，点击右侧「更多操作 → 权限」
4. 设置如下：

| 项目     | 设置值 |
| -------- | ------ |
| 权限     | `0777` |
| 所属用户 | `root` |
| 用户组   | `root` |


#### 4. 启动服务（推荐使用 Supervisor 插件）

1. 需要在应用商店安装宝塔的【Supervisor 管理器】插件（如未安装）
2. 打开Supervisor 管理器添加新的守护进程配置：

   - **名称**：TelegramStickerPorter
   - **运行用户**：`root`
   - **进程**：`1`
   - **优先级**：`999`
   - **运行目录**：`/www/server/TelegramStickerPorter`
   - **启动命令**：
     ```/www/server/TelegramStickerPorter/TelegramStickerPorter
     ```


3. 点击【保存并启动】
4. 查看 Supervisor 日志，确认输出成功
   ```
   机器人正常运行中
   ```

---

## ✅ 注意事项

- ❗ 本程序**必须在能够连接 Telegram 的服务器环境中运行**
- ✅ 推荐香港、新加坡、德国等地区的 VPS
- ❌ 不推荐内网环境、教育网、运营商封锁地区部署


---

如有问题请提交 [Issues](../../TelegramStickerPorter/issues)。

 - Telegram 私聊：https://t.me/Riniba
 - Telegram 频道：https://t.me/RinibaChannel
 - Telegram 群组：https://t.me/RinibaGroup


感谢使用 TelegramStickerPorter 🙏
```
