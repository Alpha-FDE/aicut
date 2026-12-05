<p align="center">
  <img src="assets/alphafde-logo.jpeg" alt="AlphaFDE" width="96" />
</p>

<h1 align="center">AICUT</h1>

<p align="center">
  本地优先、Agent 原生的口播短视频剪辑工作台
</p>

<p align="center">
  简体中文 · <a href="README.en.md">English</a>
</p>

<p align="center">
  <img alt="Type" src="https://img.shields.io/static/v1?label=type&message=product--showcase&labelColor=333333&color=666666" />
  <img alt="Deployment" src="https://img.shields.io/static/v1?label=deployment&message=local--first&labelColor=333333&color=666666" />
  <img alt="Export" src="https://img.shields.io/static/v1?label=export&message=Jianying%205.9&labelColor=333333&color=666666" />
  <img alt="Org" src="https://img.shields.io/static/v1?label=org&message=AlphaFDE&labelColor=333333&color=666666" />
</p>

---

> **说明**：本仓库为 **AICUT** 的公开产品展示与说明文档。核心源码由 [AlphaFDE](https://github.com/Alpha-FDE) 私有维护，面向新媒体、电商与外贸团队提供本地部署及 FDE 现场工程（Forward Deployed Engineering）交付服务。

## 产品定位

**AICUT** 是一款面向口播与带货短视频团队的本地优先（Local-First）、Agent 原生剪辑工作台。它把口播文案按语义拆解为带时间轴的镜头节拍，在本地素材库中逐句完成景别与内容匹配，并直接生成可继续精细精修的**剪映专业版（5.9+）**原生草稿。

通过内嵌 **AICUT Agent** 与标准化工具接口，剪辑师与 AI Agent 在同一条时间轴与资产库上协同工作——素材、脚本、转写、工程记录与模型凭据默认全部留在本机环境。

## 界面预览

### 剪辑工作台与 Agent 协同

左侧为资产、剪辑、运行日志与 CLI 入口，中部为 9:16 竖屏实时预览与五轨时间轴（字幕、视频、配音、音效、音乐），右侧内嵌 AICUT Agent 面板，支持基于文案一键驱动配音、字幕、镜头匹配、转场与音效写入时间线。

![AICUT 剪辑工作台与 Agent 协同界面](assets/workbench.png)

### 本地素材资产库

支持按资产类型（视频、文案、音频、草稿）、拍摄内容标签与文件夹素材组进行多维筛选与本地语义入库，帮助团队把历史实拍素材沉淀为可复用的结构化片库。

![AICUT 本地素材资产库界面](assets/asset-workbench.png)

## 核心能力

- **口播文案驱动素材匹配**：将逐字稿或口播脚本自动切分为节奏节拍，结合景别、动作与语义标签匹配最佳实拍片段并精选段内入点，先生成可审阅方案再写入时间线。
- **剪映 5.9 原生草稿导出**：一键导出包含主视频、画中画、字幕、配音、音效与转场的剪映原生工程，直接衔接人工二创与终版调色。
- **Agent 原生时间轴协同**：将时间轴编辑、素材检索与草稿检查能力统一暴露为可调用工具，支持多模型路由与桌面端/命令行 Agent 联动。
- **本地素材语义分析**：在本地环境完成视频分镜、标签提取与文案关联索引，避免原始未发布商业素材反复上传外部网盘。
- **多模型路由与本地凭据隔离**：按模型配置推理能力与接入渠道，支持系统钥匙串级凭据隔离与环境变量接管。
- **本地与受控远程协同**：默认仅监听本地工作站，需要跨设备审片或协作时可按需启用带鉴权的网关访问。

## 工作流概览

1. **素材入库与本地分析**：在资产库中导入实拍视频、文案模板与工程草稿，本地生成景别与语义标签。
2. **口播拆拍与智能匹配**：输入或导入产品口播稿，系统按句匹配最契合的镜头片段并对齐节奏。
3. **Agent 协同微调**：在右侧 AICUT Agent 面板或时间轴中微调入点、字幕、转场、音效与 BGM。
4. **导出剪映草稿**：生成可直接在剪映专业版打开和二次精剪的标准草稿目录。

## 数据与隐私边界

- 原始视频、项目数据库、分析索引与导出的剪映草稿全部存储于用户本机工作目录。
- 仅当工作流主动触发远端大模型推理或语音合成时，才向已配置的模型服务商发起请求。
- 默认不开启任何远端遥测或未授权访问入口。

## 获取与合作

如需了解 AICUT 企业本地部署、素材库定制或 FDE 现场工程交付方案，欢迎访问官网：

- 产品矩阵：[alphafde.cn/products](https://alphafde.cn/products)
- 咨询与合作：[alphafde.cn/contact](https://alphafde.cn/contact)

## 致谢与声明

AICUT 的产品时间轴交互与工程架构思路借鉴自开源视频剪辑社区生态。本公开仓库仅用于产品功能展示与架构文档介绍，不提供源代码下载或源码构建分发。
