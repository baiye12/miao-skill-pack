# MIAO Skill Pack · AI 视频制作技能合集

面向 AI Agent（Claude / Cowork / Cursor / WorkBuddy 等）的技能合集仓库。

- **作者**：[baiye12](https://github.com/baiye12)
- **仓库**：https://github.com/baiye12/miao-skill-pack
- **版本**：1.0.0
- **许可**：MIT

每个技能条目包含：**技能名称 · 描述 · GitHub 链接 · 安装方式**；技能组（Skill Set）把多个技能串成完整工作流。

---

## 仓库结构

```
miao-skill-pack/
├── README.md              # 本文件
├── CATALOG.md             # 完整技能目录（名称/描述/链接）
├── catalog.json           # 机器可读目录（可被工具消费）
├── LICENSE
├── owned/                 # 作者自有技能索引（指向独立仓库）
│   ├── ai-short-ad/
│   ├── douyin-download/
│   ├── skill-improver/
│   ├── workbuddy-session-manager/
│   └── agent-memory-dist/
├── skillsets/             # 技能组工作流（按场景串联）
│   ├── media-video-editing.md
│   ├── media-storyboard-design.md
│   ├── media-script-breakdown.md
│   ├── media-short-video-copy.md
│   ├── marketing-social-media-operation.md
│   ├── marketing-ad-copywriting.md
│   ├── marketing-content-deai.md
│   └── hr-weekly-daily-report.md
└── docs/
    └── PUSH.md            # 推送到 GitHub 的步骤
```

---

## 作者自有技能

| 名称 | 描述 | GitHub |
|---|---|---|
| `ai-short-ad` | AI短视频广告制作：15-20s走量卖货剧本、合规审核、即梦 Seedance 提示词 | [baiye12/ai-short-ad](https://github.com/baiye12/ai-short-ad) |
| `douyin-download` | 抖音无水印下载，支持短链/完整 URL | [baiye12/douyin-download](https://github.com/baiye12/douyin-download) |
| `skill-improver` | 技能改良：Negation 体检、Negative Space 诊断、标杆对照 | [baiye12/skill-improver](https://github.com/baiye12/skill-improver) |
| `workbuddy-session-manager` | WorkBuddy 会话与工作区 CLI 管理 | [baiye12/workbuddy-session-manager](https://github.com/baiye12/workbuddy-session-manager) |
| `agent-memory-dist` | Agent Memory 分发包：MCP + 多框架配置 + recall hooks | [baiye12/agent-memory-dist](https://github.com/baiye12/agent-memory-dist) |

### 安装自有技能

```bash
# 推荐：skills.sh
npx skills add baiye12/ai-short-ad
npx skills add baiye12/skill-improver

# 或 git clone 到 agent skills 目录
SKILLS_DIR="${HOME}/.claude/skills"   # 按实际 agent 路径调整
git clone https://github.com/baiye12/ai-short-ad.git "$SKILLS_DIR/ai-short-ad"
git clone https://github.com/baiye12/douyin-download.git "$SKILLS_DIR/douyin-download"
git clone https://github.com/baiye12/skill-improver.git "$SKILLS_DIR/skill-improver"
git clone https://github.com/baiye12/workbuddy-session-manager.git "$SKILLS_DIR/workbuddy-session-manager"
git clone https://github.com/baiye12/agent-memory-dist.git "$SKILLS_DIR/agent-memory-dist"
```

---

## 技能组（Skill Sets）

| 技能组 | 场景 | 说明 |
|---|---|---|
| [视频剪辑](skillsets/media-video-editing.md) | media | FFmpeg / Remotion / 自动精彩片段 |
| [分镜设计](skillsets/media-storyboard-design.md) | media | 分镜表、运镜、Seedance、提示词 |
| [脚本拆解](skillsets/media-script-breakdown.md) | media | 短剧、分镜脚本、剧情图谱 |
| [短视频文案](skillsets/media-short-video-copy.md) | media | 口播、爆款脚本、标题、文案提取 |
| [社媒运营](skillsets/marketing-social-media-operation.md) | marketing | 抖音/小红书/公众号运营闭环 |
| [广告文案](skillsets/marketing-ad-copywriting.md) | marketing | 信息流/电商/A-B 测试文案 |
| [内容去AI味](skillsets/marketing-content-deai.md) | marketing | 中英去 AI 痕迹与润色 |
| [周报日报](skillsets/hr-weekly-daily-report.md) | hr | 日报周报月报与汇报 PPT |

完整条目（含本地已安装技能索引）见 **[CATALOG.md](CATALOG.md)**，机器可读版见 **[catalog.json](catalog.json)**。

---

## 字段约定

每条技能在 `catalog.json` 中至少包含：

```json
{
  "name": "ai-short-ad",
  "description": "一句话描述（触发场景 + 能力）",
  "github": "https://github.com/baiye12/ai-short-ad",
  "install": "npx skills add baiye12/ai-short-ad",
  "category": "media",
  "tags": ["广告", "短视频"]
}
```

技能组在 `skillsets/*.md` 中声明：

```yaml
scene: "media"
sub_scene: "video-editing"
skills:
  - "video-clip-assistant"
  - "ffmpeg-video-editor"
```

---

## 适用 Agent

Claude Code / Claude Desktop Cowork、Cursor、Codex、WorkBuddy，以及其他遵循 [Agent Skills](https://agentskills.io/) 规范（`SKILL.md` frontmatter）的工具。

---

## 推送到 GitHub

见 [docs/PUSH.md](docs/PUSH.md)。

---

## License

MIT © [baiye12](https://github.com/baiye12)
