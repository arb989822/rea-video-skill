# 视频拆解技能（rea-video-skill）

**中文名称：视频拆解技能**（底层技能 ID：`rea-video`）

视频制作方式逆向拆解 Agent Skill（`SKILL.md` 与完整 `references/` 参考文档），适用于 Antigravity、Claude Code、Codex、Cursor 等支持 Agent Skills 规范的工具。安装后，直接对 Agent 说**“用视频拆解技能拆解这条视频”**即可自动触发。

## 功能概览

- **逐镜头底层画面溯源**：判断实拍 / 影视片段 / AI 视频 / 数字人 / 3D 渲染 / 2D 动画 / 定格动画 / 代码模板渲染 / 录屏截图 / 静态图推拉 / 静帧，并识别实拍是否经过 AI 加工（换脸、对口型、风格化等）。
- **后期剪辑包装与素材识别**：拆解逐句字幕时间轴、花字、标题、贴纸/画中画，区分真实嵌入素材与复刻参考素材。
- **声音与节奏拆解**：分析人声、BGM、音效卡点与切镜节奏。
- **实拍分析与复刻方案**：拆解景别、机位、布光与调色，给出可执行复刻路线，也支持魔术揭秘、反转、高潮、穿帮的逐帧图解。

## 目录结构

```text
.
├── SKILL.md
└── references/
    ├── audio.md
    ├── capsule-cinema.md
    ├── chatcut.md
    ├── code-render.md
    ├── diy.md
    ├── materials.md
    ├── memory.md
    ├── output-template.md
    ├── remake-tools.md
    ├── remake.md
    ├── review.md
    ├── setup.md
    └── taxonomy.md
```

## 安装使用

### 1. 安装 Skill 到本地 Agent 目录

- **Antigravity**：
  ```powershell
  git clone https://github.com/arb989822/rea-video-skill.git "$HOME\.gemini\config\skills\rea-video"
  ```
- **Claude Code**：
  ```powershell
  git clone https://github.com/arb989822/rea-video-skill.git "$HOME\.claude\skills\rea-video"
  ```

### 2. 安装配套 CLI 工具

本技能配合上游命令行工具 [`JuneYaooo/rea-video`](https://github.com/JuneYaooo/rea-video) 使用（需要 `ffmpeg` 与 `Python >= 3.10`）：

```bash
pip install "rea-video[ocr] @ git+https://github.com/JuneYaooo/rea-video"
rea-video --help
```

详细安装、可选本地语音识别（ASR）及 VLM 配置见 [`references/setup.md`](./references/setup.md)。

## 来源说明

本仓库为本地已安装的 `rea-video` Skill 备份，上游完整项目及 CLI 源码归属于 [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video)。
