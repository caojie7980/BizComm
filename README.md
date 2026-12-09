# 商务通讯（BizComm）

局域网无服务器的即时通讯客户端，办公场景向，界面 1:1 对标微信 / 企业微信。两个人（或一群同事）在同一个局域网里，不装服务器、不连公网，打开就能聊。

- 技术栈：Tauri 2 + Vue 3 + TypeScript + Rust，前端样式全手写（无第三方 UI 库）
- 平台：Windows 10 / 11 x64（NSIS 安装包 + U 盘绿色版）
- 当前版本：**1.17.1**
- 主色：办公蓝 `#2b6fe4`，圆角统一 3px，浅色 / 深色两套主题

## 功能

**通讯**

- 单聊 / 群聊、文本与 Emoji、图片、文件、语音消息、引用回复、撤回、转发
- 局域网 UDP 广播自动发现，也可手动填 `IP:端口` 添加
- 离线消息队列：对方上线后自动补发，界面顶部显示待发条数

**协作**

- 群接龙：`#接龙` 一条消息即开团，支持报名 / 取消报名 / 截止时间（点选日期时间，到点自动锁）
- 群待办：按人查看、只看逾期、导出 CSV / Markdown / 真 xlsx
- 会议纪要：区间记录、草稿一键发群、写操作留痕
- 公告已读名单、群文件、成员管理

**体验**

- 系统通知 + 托盘 + 任务栏角标，托盘常驻、关窗最小化
- 全局搜索（Ctrl+Shift+F）、会话置顶 / 免打扰、草稿自动保存
- 主窗体与聊天窗口渐变底色，深色主题同向压暗

## 下载

| 形态 | 文件 | 说明 |
| --- | --- | --- |
| 安装包 | `商务通讯_1.17.1_x64-setup.exe` | 双击装，写入开始菜单与卸载项 |
| 绿色版 | `商务通讯-U盘版-1.17.1.zip` | 解压即用，放 U 盘也行 |
| 源码包 | `商务通讯-源码-1.17.1.zip` | 与本仓库同源，附全部构建脚本 |

下载地址见仓库 Releases 或项目发布说明；源码也可直接 `git clone` 本仓库。

## 从源码构建

前置：Node.js 20+、Rust stable、Visual Studio Build Tools（C++ 桌面开发）、WebView2 Runtime（Win10/11 一般自带）。

```bash
npm install
npm run tauri dev        # 开发
npm run tauri build      # 打包（exe 在 target/x64/release）
```

仅前端预览：`npm run dev`，浏览器打开即可看界面（原生能力降级为模拟）。

## 目录

```
src/            前端：views / components / stores / api / styles
src-tauri/      Rust：commands、局域网发现、消息存储（SQLite）
docs/           协议说明、构建报告
tools/ scripts/ 辅助脚本
```

## 数据在哪

`%APPDATA%\com.bizcomm.desktop\`：`data.db`（会话与消息）、`identity.key`（设备身份）、`files` / `images` / `logs`。整目录拷到新机器即可无缝迁移，设备指纹不变。

## 已知限制

- 未做代码签名，首次运行 SmartScreen 会提示一次
- 局域网直连，不支持跨网段 / 中继；需要开放 UDP 广播与监听端口
- 未做端到端加密（明文 + 本机存储）
