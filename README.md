# 刘子骏 · AI 产品作品集（Public Showcase）

> 本仓库为**公开作品展示库**（仅含作品集主页、交互式前端 Demo、脱敏界面截图、真实模型渲染样本与演示视频，**不含私有项目完整源码及软著申请材料**）。

- 🌐 **在线作品集主页：** https://liuzijunnn-ops.github.io/portfolio/
- 🏀 **华师篮球 · 在线交互 Demo：** https://liuzijunnn-ops.github.io/portfolio/basketball-demo.html
- 📧 **联系邮箱：** liuzijunnn@gmail.com

---

## 1. 华师篮球 · 校园赛事管理平台（v3.0.0 · 在线交互 Demo）

面向高校师生的多角色体育赛事平台（**Vue 3 + FastAPI + PostgreSQL 17 + FFmpeg**，53 张数据表 / 184 个接口 / 35 个前端页面），已部署上线，并 **1:1 复刻线上真实磨砂玻璃前台视觉**与核心业务流，提取为免登录、纯模拟数据的离线交互 Demo（[`basketball-demo.html`](./basketball-demo.html)）：

- **公开前台与队长体验：** 全屏海报轮播（支持滚动缩放）、浅色/深色双主题切换、赛事中心渐变封面行、团队报名（0–99 球衣号实时查重）、**满员自动候补 & 一键退赛自动递补**、赛程积分榜、球员卡筛选、完赛四节比分与球员技术统计弹窗、成绩纠错申请。
- **赛事管理员工作区：** 右下角 / 右上角一键切换进入——砍掉冗余消息页的**层级红点待办清单**（审批实时消红点）、真实 **`circle_rounds` 圆圈轮转自动排程算法**、中文 Excel **三块表逐格校验**、**FFmpeg 视频异步转码队列模拟**（`-c copy` / `libx264` 1080p / 中文报错一键重试）、跨阶段修改留痕审计日志。
- **工程验收把关：** k6 三档并发压测（50 / 150 / 300 人，整体 P95 < 2s、异常率 < 1%）、Argon2 时序防枚举、`nh3` 富文本双重防 XSS、图片去 EXIF 隐私与 `after_rollback` 事务文件清理。

---

## 2. 拾像空间 · Pixel Object App（生成式 AI Web 应用 MVP 0.1）

将现实物品收录为可长期保存、摆放和检索的 **2.5D 像素物件**（**React + TypeScript + PixiJS + FastAPI + SQLite + 远程 4090D GPU**）。作品集主页内置**3 候选实时切换**与**可拖拽 2.5D 透视房间**（复刻 `SpaceCanvas.tsx` 纵深缩放与 `zIndex` 排序）。

- **多模态交互链路：** 手机拍照上传（自动转正 + 剥离 EXIF）→ 框选 + 正/负提示点交互分割（**SAM 2.1 Hiera Tiny**）→ 透明主体预览 → 远程 GPU **SDXL Base + Pixel Art XL LoRA + Canny ControlNet** 生成像素画。
- **AI 产出把关（解决生成不稳定痛点）：** 每次生成**“忠实 / 均衡 / 风格化”3 张候选**供用户对比确认后入库，完整保留 `segmentation_versions` 与 `render_versions` 全部历史版本。

| SAM 2.1 透明主体 | 忠实 · Faithful | 均衡 · Balanced | 风格化 · Stylized | 早期 v2 漂移废片对照 |
| :---: | :---: | :---: | :---: | :---: |
| <img src="./assets/images/pixel-cutout-coffee.png" height="110" alt="SAM 2.1 抠图" /> | <img src="./assets/images/pixel-faithful.png" width="110" alt="忠实候选" /> | <img src="./assets/images/pixel-balanced.png" width="110" alt="均衡候选" /> | <img src="./assets/images/pixel-stylized.png" width="110" alt="风格化候选" /> | <img src="./assets/images/pixel-v2-drift.png" width="110" alt="早期漂移废片" /> |

---

## 3. SportScope 本地运动视频标注与分析桌面端（v0.5.15）

> 🔒 因项目涉及软件著作权申请，完整源码托管于私有仓库；此处公开核心流程演示动图、高清演示视频与脱敏界面截图，欢迎面试现场实时演示。

### 流程演示动图（[高清 1600×900 MP4 演示视频](./assets/video/sportscope-walkthrough.mp4)）

![SportScope v0.5.15 功能演示动图](./assets/images/sportscope-preview.gif)

### 核心亮点
- **多运动模板隔离：** 内置通用赛事 / 篮球 / 摔跤（20 类） / 空白模板，避免 AI 切片与跨项目标注的标签污染。
- **AI 切片 + 人工帧级精修：** 多轨原视频时间轴、数字快捷键打点、双行烧录字幕实时预览、主客队/结果标签与备注留痕。
- **数据安全与交付：** 视频原片全程只读保护、退出前自动保存防丢、批量导出逐段与合集 MP4，已完成三轮功能核验记录与操作手册。

### 界面截图一览（已脱敏）
| 新建项目与模板隔离 | 自定义标注面板 | 多轨时间轴与帧级复核 |
|---|---|---|
| ![新建项目](./assets/images/ss-01-new-project.png) | ![标注面板](./assets/images/ss-04-template.png) | ![时间轴](./assets/images/ss-05-timeline.png) |

| 字幕、标签与备注 | 事件 × 标签统计矩阵 | 批量导出逐段 + 合集 |
|---|---|---|
| ![字幕编辑](./assets/images/ss-06-subtitle.png) | ![统计矩阵](./assets/images/ss-07-stats.png) | ![批量导出](./assets/images/ss-08-export.png) |

---

## 4. 产品调研与学术成果（公开 / 脱敏口径）
- **全球穿戴式手表 AI 能力深度调研（2026.06–07）：** 2 份深度报告（共 **3.7 万字**）+ 多轮 PPT（24–27 页），覆盖 Apple / Google Fitbit / Garmin / WHOOP / Oura / Samsung / Xiaomi / Amazfit，建立六层技术-产品框架与可信度分级，重点拆解 Gemini 健康教练与 Garmin AI Agent 的三时段主动触发与商业化。
- **赛艇终点计时原型 & 学术成果：** 线阵/面阵相机实景采集 + Web 端“AI 初判 + 人工复核”原型；SCI JCR Q2 论文第三作者（2026.08）；广东省体育局省级科研项目第四参与人（GDSS2026M003）。

---

## 本地预览
直接用浏览器打开 [`index.html`](./index.html) 即可，无需安装任何依赖或启动后端服务。
