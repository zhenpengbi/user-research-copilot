# 🎙️ 智能用研助手 (User Research Copilot)

一款纯前端单页应用，帮助用户研究员快速将访谈录音转化为结构化调研笔记。

## ✨ 核心功能

| 功能 | 说明 |
|------|------|
| 🎵 录音上传 | 支持 MP3 / WAV / M4A / WebM 等常见音频格式 |
| 📝 语音转写 | 调用 OpenAI Whisper API 进行高精度语音转文字 |
| 🌐 中英双语对照 | 调用 LLM 生成原文 + 中文翻译的双语对照版本 |
| 🔍 智能分析 | 自动提取用户痛点、核心需求、情感倾向 |
| 📋 结构化笔记 | 输出可复制的 Markdown 格式调研报告 |

## 🚀 快速开始

1. 直接用浏览器打开 `index.html`，无需任何构建步骤
2. 点击右上角 ⚙️ 设置，填入 API Key
3. 上传录音文件，点击开始分析

## 🔑 API 配置

支持两种 API 服务商（二选一即可）：

### OpenRouter
- 官网：https://openrouter.ai
- 模型推荐：`openai/whisper-large-v3`（转写）、`openai/gpt-4o`（分析）

### 硅基流动 (SiliconFlow)
- 官网：https://siliconflow.cn
- 模型推荐：`FunAudioLLM/SenseVoiceSmall`（转写）、`deepseek-ai/DeepSeek-V3`（分析）

> ⚠️ API Key 仅保存在浏览器 `localStorage`，不会上传至任何服务器。

## 📁 项目结构

```
user-research-copilot/
├── index.html   # 完整单页应用（HTML + CSS + JS 一体）
└── README.md    # 项目说明
```

## 🖥️ 界面预览

- **暗色主题**，护眼舒适
- **三步流程**：上传 → 转写 → 分析，进度清晰可见
- **实时流式输出**，分析结果边生成边显示
- **一键复制**，快速导出 Markdown 笔记

## 🛠️ 技术栈

- 原生 HTML5 + CSS3 + Vanilla JavaScript（零依赖）
- Whisper API（语音转写）
- OpenAI Chat Completions API / 兼容接口（LLM 分析）
- LocalStorage（配置持久化）

## 📋 输出示例

```markdown
## 📋 用户访谈笔记

**访谈时长**：约 15 分钟  
**分析时间**：2026-05-16 10:30

---

### 🌐 原文转写（英文）
The app crashes every time I try to...

### 🈶 中文翻译
每次我尝试……时，应用就会崩溃……

---

### 😣 用户痛点
1. 应用稳定性差，频繁崩溃
2. 操作流程繁琐，步骤过多

### 💡 核心需求
1. 稳定可靠的基础体验
2. 简化操作路径

### 💬 情感倾向
- 总体情绪：**负面** 😞
- 挫败感强烈，但仍有使用意愿
```

## 📄 License

MIT
