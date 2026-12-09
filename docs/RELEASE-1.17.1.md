# 商务通讯 1.17.1 发布说明

发布日期：2026-12-09
适用系统：Windows 10 / 11（x64）
安装形态：NSIS 安装包 / U 盘绿色版（免安装）/ 源码包
上一版：1.17.0（已删除），唯一回滚点 `商务通讯_1.2.0_x64-setup.exe`

## 这一版改了什么

1.17.1 是 1.17.0 的加深版，两版合起来就是「主窗体 + 聊天窗口背景梯度配色」：

- 整窗 158° 浅蓝渐变：左上 `#eaf2fd` → 中段 `#e0e9f8` → 右下 `#d5e0f4`
- 会话列表：`#ffffff → #f0f7ff → #e3edfc`，自上而下过渡
- 聊天区：`#f4f8fe → #e7effb → #dae6f8`，顶栏 `#ffffff → #f1f7ff` 衔接
- 自己的气泡由 `#dfeaff` 加深到 `#cfe2ff`，在蓝底上仍然分得清
- 深色主题同向压深：`#272c34 → #14171c` 一线，只压亮度不换方向
- 颜色全部收敛在 `src/styles/theme.css` 的四个 `--biz-grad-*` 变量里，深浅各一套

## 怎么装

1. 常规安装：双击 `商务通讯_1.17.1_x64-setup.exe`，一路下一步；首次运行若被 SmartScreen 拦，点「更多信息 → 仍要运行」（未做代码签名）。
2. 绿色版：解压 `商务通讯-U盘版-1.17.1.zip` 到任意目录（U 盘也行），双击 `商务通讯.exe`。
3. 数据位置：`%APPDATA%\com.bizcomm.desktop\`，换电脑整目录拷走即可，设备指纹不变。

## 下载链接

- 安装包：https://aka.doubaocdn.com/s/CAKhH7V5IP
- U 盘绿色版：https://aka.doubaocdn.com/s/eULdQl7qMY
- 源码包（125 文件）：https://aka.doubaocdn.com/s/3Df953y6mo
- 整包（含说明与校验和）：https://aka.doubaocdn.com/s/18iG6Vorww

## 校验和（SHA256）

```
08FC7785FB9BFF5C5C8E1344C977897B9B93EF567A3F8DD1DBA507F29CE7FEEB  商务通讯.exe
79E40071016067DA0BE61E6741C939080643F1CC80DC44D249541CDA68B67691  商务通讯_1.17.1_x64-setup.exe
9557B2772FEAE5B73C8B0EF8AE169134DC39C7427B538C356E7FF6D97F300A54  商务通讯-U盘版-1.17.1.zip
4C04361FF71DE0503990DE47FF668CCA8CBD5BBF836A2935FA02601F7B3C1E03  商务通讯-源码-1.17.1.zip
```

## 验证记录

- `npx vue-tsc --noEmit`：0 错
- `npx vite build`：6.08 s
- `tauri build`：`BUILD_EXIT=0`
- exe FileVersion：1.17.1
- 真机（1920×1080 @125%）：群聊渐变、单聊 13 行连读、深色/浅色切换均正常；本轮零写入

## 已知问题

- 未做代码签名，SmartScreen 会提示一次
- 绿色版系统通知显示名为 `com.bizcomm.desktop`（Tauri 包标识）
- 局域网直连，不支持跨网段 / 中继
