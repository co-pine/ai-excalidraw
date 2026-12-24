# AI Excalidraw

**简体中文** | [English](./README.en.md)

[![CI](https://github.com/co-pine/ai-excalidraw/actions/workflows/ci.yml/badge.svg)](https://github.com/co-pine/ai-excalidraw/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Bun](https://img.shields.io/badge/Bun-%E2%89%A51.0-fbf0df?logo=bun&logoColor=black)](https://bun.sh/)
[![在线版 构图AI](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E7%89%88-%E6%9E%84%E5%9B%BEAI-0f766e)](https://draw.lzkz.top)

用自然语言描述，让 AI 绘制手绘风格流程图、架构图、示意图。

纯前端应用 · 浏览器直连 OpenAI 兼容 API · 数据保存在本地

> [!TIP]
> **不想折腾本地部署与 API Key？** 可以直接使用作者维护的在线版 **[构图AI（draw.lzkz.top）](https://draw.lzkz.top)**：免配置开箱即用，内置 12 种专业图类型规范（架构图 / 时序图 / 流程图 / ER 图 / 拓扑图等）、真实示例库与持续迭代的新版工作台。

---

## 功能特性

**绘图**

- 自然语言描述即可生成 Excalidraw 元素
- 流式响应，边生成边渲染到画布
- 选中元素后可让 AI 局部修改（同 id 更新）

**会话与工具**

- 多会话管理；新会话使用独立画布
- 多轮对话上下文（自动清洗历史中的 JSON / 思考内容）
- 工具调用：查询画布、删除元素、批量更新元素

**体验**

- 桌面端与移动端共用同一套绘图会话逻辑
- 中英文界面；暗色模式跟随 Excalidraw 主题
- 导入 / 导出本地备份（会话、画布、API 配置）

---

## 开源版 vs 在线版（构图AI）

本仓库定位为**轻量自部署开源版**，适合希望自行托管、自带 API Key 或学习实现原理的开发者；如果你希望免配置直接用于日常工作出图，可以直接使用作者维护的在线托管版 **[构图AI](https://draw.lzkz.top)**：

| 对比项 | 开源版（本仓库） | 在线版 · [构图AI](https://draw.lzkz.top) |
|--------|------------------|----------------------------------------|
| 使用方式 | 本地启动 / 自部署静态站 | 浏览器打开即用，免部署、免配 Key |
| AI 模型接入 | 需自备 OpenAI 兼容 API Key | 服务端内置调优模型（登录可免费体验） |
| 图类型规范 | 通用基座 Prompt | 内置 **12 种专业图类型技能**（架构/时序/ER/拓扑/状态机等） |
| 模板与参考 | 空白画布起步 | 内置[真实示例库](https://draw.lzkz.top/examples)与 Prompt 指南，一键带入画布生成 |
| 工作台体验 | 轻量极简编辑器 | 新版单层工作台、实时落笔进度/撤回、移动端抽屉与一键导出 |
| 导出与开源引擎 | Excalidraw 引擎 · 本地存储 | Excalidraw 引擎 · 支持 PNG / SVG / `.excalidraw` 无损导出 |

👉 立即体验：[开始画图](https://draw.lzkz.top/draw) · [浏览示例库](https://draw.lzkz.top/examples) · [查看 12 种绘图技能](https://draw.lzkz.top/skills)

---

## 快速开始

需要 [Bun](https://bun.sh/) >= 1.0（推荐）或 Node.js >= 18。

```bash
git clone https://github.com/co-pine/ai-excalidraw.git
cd ai-excalidraw
bun install
bun run dev
```

打开 [http://localhost:5173](http://localhost:5173)。

| 命令 | 说明 |
|------|------|
| `bun run build` | 生产构建，产物在 `dist/` |
| `bun run preview` | 预览生产构建 |
| `bun run lint` | ESLint 检查 |
| `bun run test` | 单元测试 |

---

## 配置 AI API

首次启动会弹出设置对话框，也可通过环境变量配置（见 [`.env.example`](./.env.example)）：

| 配置项 | 说明 | 示例 |
|--------|------|------|
| API Key | API 密钥 | `sk-xxx` |
| Base URL | OpenAI 兼容地址 | `https://api.openai.com/v1` |
| Model | 模型名称 | `gpt-4o` |

**常用兼容服务**

| 服务 | Base URL |
|------|----------|
| OpenAI | `https://api.openai.com/v1` |
| 智谱 AI | `https://open.bigmodel.cn/api/paas/v4` |
| 阿里百炼 | `https://dashscope.aliyuncs.com/compatible-mode/v1` |

> `VITE_*` 会打进前端包，不要把真实密钥提交进仓库。页面设置里的配置保存在浏览器 `localStorage`。

---

## 使用示例

试试在聊天框输入：

- 「画一个简单的流程图：开始 → 处理 → 结束」
- 「画一个前后端分离的架构图」
- 「把选中的框改成红色」
- 「在现有图下方补充一个数据库节点」

---

## 技术栈

React 19 · TypeScript · Vite 7 · Tailwind CSS v4 · [Excalidraw](https://excalidraw.com/) · Radix UI · Bun · Vitest · GitHub Actions

<details>
<summary><strong>目录结构</strong></summary>

```
ai-excalidraw/
├── src/
│   ├── components/
│   │   ├── excalidraw/          # 编辑器、画布、聊天、流式解析
│   │   │   ├── index.tsx        # 桌面 / 移动布局入口
│   │   │   ├── wrapper.tsx      # Excalidraw 封装与本地画布存储
│   │   │   ├── chat-panel.tsx   # 桌面端聊天
│   │   │   ├── mobile-input.tsx # 移动端输入与会话
│   │   │   ├── use-ai-draw.ts   # 共享发送 / 工具调用逻辑
│   │   │   ├── element-parser.ts
│   │   │   └── use-chat-history.ts
│   │   ├── settings-dialog.tsx  # API、语言、备份
│   │   └── ui/
│   ├── lib/
│   │   ├── ai.ts                # SSE、工具调用、多轮历史
│   │   ├── prompt.ts            # 系统提示词 / 输出协议
│   │   ├── message-content.ts   # 消息清洗
│   │   ├── storage.ts           # 防抖写入与配额错误
│   │   ├── backup.ts            # 导入导出
│   │   └── i18n.ts
│   ├── App.tsx
│   └── main.tsx
├── .github/workflows/ci.yml
├── CONTRIBUTING.md
└── package.json
```

</details>

---

## 部署

构建后为静态站点，可部署到任意静态托管（GitHub Pages、Cloudflare Pages、Vercel、Netlify 等）：

```bash
bun run build
# 上传 dist/
```

自托管时如需预置 API，可设置构建期环境变量 `VITE_AI_API_KEY` / `VITE_AI_BASE_URL` / `VITE_AI_MODEL`（注意密钥会暴露给浏览器）。

---

## 贡献

见 [CONTRIBUTING.md](./CONTRIBUTING.md)。提交 PR 前请确保：

```bash
bun run lint && bun run test && bun run build
```

## 开源协议

[MIT](./LICENSE)

## 支持作者

如果这个项目对你有帮助，欢迎点个 Star、试用在线版 **[构图AI](https://draw.lzkz.top)**，或请作者喝瓶水：

<img src="./assets/donate.jpg" alt="赞赏码" width="200" />

## 其他作品

做自媒体必备工具：[一站式自媒体看板工作台](https://songguo.lzkz.top/)

<img width="1208" height="850" alt="松果看板首页" src="https://github.com/user-attachments/assets/2d1b0c64-80ca-470d-9c5a-59f08a3e6bbb" />


免费在线公众号排版编辑工具：[免费公众号排版编辑器](https://songguo.lzkz.top/tools/wechat-formatter)

<img width="1651" height="933" alt="免费公众号排版编辑工具" src="https://github.com/user-attachments/assets/94c9c3d4-841a-4486-9757-4dba14ff110f" />


