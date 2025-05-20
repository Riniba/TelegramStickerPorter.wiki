
# 💻 Windows 安装与使用指南

本项目支持在 Windows 系统下运行，提供多种架构版本（x86 / x64 / arm64）。无需安装，解压即可使用。

---

## 📦 1. 下载软件

请根据你的操作系统架构，下载对应的压缩包：

- ✅ Windows 64 位（推荐）：`TelegramStickerPorter-windows-x64.zip`
- 🧱 Windows 32 位：`TelegramStickerPorter-windows-x86.zip`
- 📱 Windows ARM64（如 Surface）：`TelegramStickerPorter-windows-arm64.zip`

所有文件均可在 [Releases 页面](../../TelegramStickerPorter/releases) 下载。

---

## 📂 2. 解压文件

将下载好的 `.zip` 文件解压到任意目录，例如：

```
D:\TelegramStickerPorter\
```

解压完成后，目录结构如下：

```
TelegramStickerPorter/
│
├── TelegramStickerPorter.exe
├── appsettings.json
└── 其他文件...
```

---

## 🌐 3. 设置代理（仅在无法连接 Telegram 时需要）

如果你的设备 **无法直接访问 Telegram**，建议使用 [v2rayN](https://github.com/2dust/v2rayN) 工具来配置代理。

### 🛠 操作步骤：

1. 下载并解压 v2rayN
2. **以管理员身份运行 v2rayN**
3. 在主界面底部点击【开启 TUN 模式】
4. 确保能正常访问 Telegram 网络（你可以测试打开 `t.me`）

📌 如果你所在的网络可以直连 Telegram，可以跳过此步骤。

---

## 🤖 4. 创建 Telegram Bot

打开 Telegram，搜索并私聊 [@BotFather](https://t.me/BotFather)，创建一个属于你的 Bot：

```
/start
/newbot
# 按提示输入 Bot 名称和用户名
# 最后会收到一串 Bot Token，复制它
```

---

## ⚙️ 5. 配置机器人 Token

编辑解压目录下的 `appsettings.json` 文件，设置你的 Bot Token：

```json
{
  "Telegram": {
    "BotToken": "YOUR_BOT_TOKEN"
  }
}
```

将 `"YOUR_BOT_TOKEN"` 替换为你从 @BotFather 获取的 Token。

---

## 🚀 6. 启动软件

双击运行：

```
TelegramStickerPorter.exe
```

启动后会弹出控制台窗口并输出日志，表示软件运行中，机器人也将上线。

---

## 🧩 附加说明

- 程序为绿色版，无需安装，直接运行即可
- 如果你希望程序随系统启动，可使用：
  - Windows 任务计划程序（Task Scheduler）
  - 启动脚本放入 `shell:startup` 启动目录
  - 第三方托盘工具

---

## ❓ 常见问题

如遇到问题，请在 [Issues](../../TelegramStickerPorter/issues) 中反馈。


 - Telegram 私聊：https://t.me/Riniba
 - Telegram 频道：https://t.me/RinibaChannel
 - Telegram 群组：https://t.me/RinibaGroup

---
---

感谢使用 TelegramStickerPorter 🙏  
欢迎 Star 项目支持开发！
```
