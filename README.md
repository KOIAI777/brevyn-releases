# Brevyn Official

<p align="center">
  <a href="https://github.com/KOIAI777/brevyn-releases/releases/latest">
    <img alt="Latest Official release" src="https://img.shields.io/github/v/release/KOIAI777/brevyn-releases?label=Official">
  </a>
</p>

<p align="center">
  <strong>中文</strong> | <a href="./README.en.md">English</a>
</p>

Brevyn Official 是面向课程、作业与长期学习项目的桌面 AI 工作台。它把课程资料、任务、Office/PDF 预览、知识检索、来源引用、对话与 Agent 工作流放在同一个学期工作区中。

## 下载

建议从 [Brevyn 官网](https://www.brevyn.org/#download) 下载；[GitHub Latest Release](https://github.com/KOIAI777/brevyn-releases/releases/latest) 作为备用入口。

| 平台 | 安装包 | 当前状态 |
| --- | --- | --- |
| macOS Apple Silicon | `.dmg` | 支持 |
| Windows x64 | `.exe` | 支持，当前尚未进行代码签名 |
| Intel Mac | - | 暂不支持 |

![Brevyn 工作区](https://raw.githubusercontent.com/KOIAI777/brevyn/main/resources/readme/brevyn-window.png)

## 主要体验

### 检索资料并回到原文

回答中的来源可以打开对应文件、页面、幻灯片或内容区域，方便继续阅读和核查。

![检索结果与原文定位](./resources/readme/rag-evidence.png)

### 整理、预览和引用课程资料

文件树按课程、周次和任务组织资料。在预览中选中内容后，可以把它作为明确上下文交给当前会话。

![课程文件树与预览](./resources/readme/course-files.png)

![选中来源并询问 Brevyn](./resources/readme/source-selection.png)

### 预览 Office 与 PDF 文件

内置预览覆盖 PDF、DOCX、PPTX、XLSX、图片和常见文本文件，包括工作表、公式信息与常见图表。

![表格与图表预览](./resources/readme/spreadsheet-preview.png)

## Official 与 Community

| 版本 | 定位 | 获取方式 |
| --- | --- | --- |
| Brevyn Official | 官方账号、模型服务、预构建安装包与自动更新 | [官网下载](https://www.brevyn.org/#download) |
| Brevyn Community | 开源、本地优先、用户自行配置 Provider | [源码与 Community Releases](https://github.com/KOIAI777/brevyn) |

两个版本使用独立的 App ID、数据目录和更新源，可以同时安装。

## 社区与联系

- 产品使用与交流群：添加微信 `Rouget77`，备注 `GitHub` 后邀请入群。
- Community 源码、Bug 与功能建议：[KOIAI777/brevyn Issues](https://github.com/KOIAI777/brevyn/issues)
- Official 账号、订阅或服务问题请通过微信联系，不要在公开仓库提交账号信息、密钥或私人资料。

<a href="./resources/readme/wechat-contact.jpg"><img src="./resources/readme/wechat-contact.jpg" alt="添加 Brevyn 微信 Rouget77" width="260"></a>

## 发展方向

### 正在完善

- 作业要求与 Rubric 提取、核查和原文回溯。
- 多资料阅读、交叉验证、观点对比与引用定位。
- PDF 与 Office 预览、选择、高亮和跳转质量。
- 表格公式、图表对象与数据分析工作流。

### 探索方向

- LaTeX、参考文献与研究写作。
- 数据集、统计分析与可复现报告。
- 更开放的 Skill、MCP 与专业工具集成。

> 路线图表示当前产品方向，不代表发布日期或交付承诺。

## 本仓库的用途

本仓库只承载 Brevyn Official 的公开发行文件：

- macOS 与 Windows 安装包
- 自动更新所需的 `latest*.yml` 和 blockmap 文件
- 每个版本的 Release Notes

这里不存放 Brevyn Official 源码。自动更新元数据由发布流程生成，不应手动修改或删除。

## 当前状态

Brevyn 仍处于早期版本。功能、界面和内置工作流会持续迭代，安装前请查看对应版本的 Release Notes 和已知限制。
