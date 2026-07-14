# Brevyn Official

<p align="center">
  <a href="https://github.com/KOIAI777/brevyn-releases/releases/latest">
    <img alt="Latest Official release" src="https://img.shields.io/github/v/release/KOIAI777/brevyn-releases?label=Official">
  </a>
</p>

<p align="center">
  <strong>中文</strong> | <a href="./README.en.md">English</a>
</p>

Brevyn Official 是 Brevyn 的官方发行版。它把课程资料、任务、Office/PDF 预览、知识检索、对话和 Agent 工作流放在同一个学期工作区，并提供官方账号、模型服务和自动更新能力。

![Brevyn 工作区](https://raw.githubusercontent.com/KOIAI777/brevyn/main/resources/readme/brevyn-window.png)

## 下载

前往 [Latest Release](https://github.com/KOIAI777/brevyn-releases/releases/latest) 下载当前正式版本。

| 平台 | 安装包 | 当前状态 |
| --- | --- | --- |
| macOS Apple Silicon | `.dmg` | Developer ID 签名并通过 Apple 公证 |
| Windows x64 | `.exe` | 可安装使用，当前尚未进行代码签名 |
| Intel Mac | - | 暂不支持 |

## Official 与 Community

| 版本 | 定位 | 获取方式 |
| --- | --- | --- |
| Brevyn Official | 官方账号、模型服务、预构建安装包与自动更新 | [Official Releases](https://github.com/KOIAI777/brevyn-releases/releases/latest) |
| Brevyn Community | 开源、本地优先、用户自行配置 Provider | [源码与 Community Releases](https://github.com/KOIAI777/brevyn) |

两个版本使用独立的 App ID、数据目录和更新源，可以同时安装。

## 本仓库的用途

本仓库只承载 Brevyn Official 的公开发行文件：

- macOS 与 Windows 安装包
- 自动更新所需的 `latest*.yml` 和 blockmap 文件
- 每个版本的 Release Notes

这里不存放 Brevyn Official 源码。自动更新元数据由发布流程生成，不应手动修改或删除。

## 当前状态

Brevyn 仍处于早期版本，功能、界面和内置工作流会持续迭代。安装新版本前请查看对应 Release Notes 中的平台支持与已知限制。
