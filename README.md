# Tengye Spool

**Tengye（藤业） · v1.0.0 第一版**

把常用的 After Effects 脚本与资源管理功能集中在两个 CEP 扩展面板中：**Tengye Toolbox** 和 **Tengye Library**。独立扩展，不需要安装 Flux、Loopy、Universal Audio 或 AE Viewer。

## 功能

- Toolbox：九宫格锚点、对齐、简单/高级错帧、全局音频参考、合成与图层长度同步、回弹、四种循环。
- 快速建层、逐字拆分、滑块绑定、查找源、AutoSway 控制器辅助。
- 内置 Duik 开源绑定引擎：自动绑定、连接器、添加控点、跨合成父子级。
- 色彩工作区：纯色与渐变色板，全桌面吸管（Windows）。
- Library：文字、形状、表达式、合成、预设与模板库；静态或 GIF 预览、播放开关、隐藏项目与文件夹、可定制资源路径。
- 数据管理：全局色板等数据文件、素材库和预览目录可查看、打开、选择新位置，已有文件保留，项目色板仍保存在 AE 项目内。

## 下载 v1.0.0

- [安装包（Windows CEP）](https://github.com/zhemulz/Tengye-Spool/releases/download/v1.0.0/Tengye.Spool.v1.0.0.zip)
- [完整可构建源码包](https://github.com/zhemulz/Tengye-Spool/releases/download/v1.0.0/Tengye.Spool.v1.0.0.source.zip)
- [Release 说明与 SHA-256](https://github.com/zhemulz/Tengye-Spool/releases/tag/v1.0.0)

请使用上述正式附件，而不是 GitHub 自动生成的 Source code ZIP。

## 安装

Windows / After Effects 2025（CEP 12）实机开发及测试；其他版本未作完整兼容测试。支持 CEP 的 AE 2022+ 为兼容目标。

下载安装压缩包，解压后将 `com.karuma.toolbox` 文件夹放入 `%APPDATA%\Adobe\CEP\extensions`，参照压缩包中的说明安装。重启 AE，在“窗口 → 扩展”中打开 **Tengye Toolbox**、**Tengye Library**。本项目为自制 CEP 扩展，未提供 Adobe 签名安装程序。GIF 预览需在 Library 设置里指定本机 FFmpeg。真实素材、预设、工程、字体和私人数据不随公开版本分发。

## 归属与许可

Tengye Spool 由 Tengye 制作。绑定功能内置 [Duik Ángela 17.1.21](https://github.com/RxLaboratory/Duik) 的 GPL-3.0-or-later 开源 API 与对应原版图标，原作者 Nicolas Dufresne、RxLaboratory 及贡献者。保留其版权、出处及源码，详见源码包中的 `LICENSE` 与第三方说明。Spool 按 GPL-3.0-or-later 发布。其他软件名称仅用于说明对应工作流；未包含其商业脚本源码或授权材料。

## English

Tengye Spool is a standalone After Effects CEP workflow suite with two dockable panels: Tengye Toolbox and Tengye Library. It consolidates common animation shortcuts, reusable assets, color and gradient tools, and selected Duik rigging functions. Windows AE 2025 was tested; other versions are not fully verified. The public distribution contains no user projects, private palette contents, presets, or data directories. FFmpeg is optional and must be configured separately for GIF generation.

First edition; no claim of full feature parity with every referenced tool.
