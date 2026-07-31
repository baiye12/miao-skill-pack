# MIAO 技能目录
> 作者：[baiye12](https://github.com/baiye12)  
> 更新：2026-07-31 · 版本 1.0.0

本目录收录技能的 **名称 / 描述 / GitHub 链接**，并按技能组（Skill Set）组织。

## 一、作者自有技能（GitHub）
| 名称 | 中文名 | 描述 | GitHub | 安装 |
|---|---|---|---|---|
| `ai-short-ad` | AI广告制作 | AI短视频广告制作技能 - 15-20s走量卖货型剧本、合规审核、即梦Seedance提示词生成 | [ai-short-ad](https://github.com/baiye12/ai-short-ad) | `npx skills add baiye12/ai-short-ad` |
| `douyin-download` | 抖音无水印下载 | 下载抖音视频，获取视频信息。支持短链接和完整URL，无水印下载。 | [douyin-download](https://github.com/baiye12/douyin-download) | `git clone https://github.com/baiye12/douyin-download.git` |
| `skill-improver` | 技能改良工具 | AI技能改良工具 - Negation体检、Negative Space诊断、标杆对照、自检验收 | [skill-improver](https://github.com/baiye12/skill-improver) | `npx skills add baiye12/skill-improver` |
| `workbuddy-session-manager` | WorkBuddy会话管理 | WorkBuddy skill - manage sessions and workspaces from CLI | [workbuddy-session-manager](https://github.com/baiye12/workbuddy-session-manager) | `git clone https://github.com/baiye12/workbuddy-session-manager.git` |
| `agent-memory-dist` | Agent Memory 分发包 | TencentDB-Agent-Memory 自包含分发包 - MCP Server + 多框架配置模板 + 自动recall hooks | [agent-memory-dist](https://github.com/baiye12/agent-memory-dist) | `git clone https://github.com/baiye12/agent-memory-dist.git` |

## 二、技能组（Skill Sets）
技能组把多个技能串成完整工作流，适合按场景批量安装/调用。

### 周报日报 (`hr-weekly-daily-report`)
- **场景**：hr / weekly-daily-report
- **摘要**：从工作周报日报月报全类型模板化生成与职场人日报周报结构化输出（含问题复盘）、飞书聊天记录与daily memory自动汇总生成周报与根据职业角色智能提炼关键信息，到工作汇报PPT自动生成与多格式多平台报告输出的完整周报日报工作流。覆盖内容收集、结构化提炼、格式输出、多平台发布全链路。
- **包含技能**：`work-report-writer`, `chinese-daily-report-generator`, `feishu-weekly-report`, `smart-weekly-report`, `work-report`, `smart-reporter`
- **详情**：[skillsets/hr-weekly-daily-report.md](skillsets/hr-weekly-daily-report.md)

### 广告文案 (`marketing-ad-copywriting`)
- **场景**：marketing / ad-copywriting
- **摘要**：从23模块营销策略体系（CRO/SEO/文案/分析/广告/发布）、AIDA/PAS/FAB等经典文案框架与说服力技巧、中文营销文案100个标题公式与痛点挖掘，到全平台广告文案生成（信息流/朋友圈/搜索/直通车/巨量引擎/Google Ads）含A/B测试、高转化落地页自动生成、电商爆款文案（淘宝/拼多多/抖音/京东）的完整广告文案工作流。
- **包含技能**：`marketing-skills`, `copywriting`, `copywriter-cn`, `ad-copywriter`, `landing-page-generator`, `ecommerce-copywriter`
- **详情**：[skillsets/marketing-ad-copywriting.md](skillsets/marketing-ad-copywriting.md)

### 内容去 AI 味 (`marketing-content-deai`)
- **场景**：marketing / content-deai
- **摘要**：从AI写作特征检测（16+类模式识别与AI概率评分）、基于维基百科指南的24种AI痕迹消除规则、绕过GPTZero等主流AI检测器的通用改写，到中文专精的机械文本人性化转换、AI高频词/过度结构化/机械连接词等7项中文专项修复、中文写作深度润色与语言优化的完整内容去AI味工作流。
- **包含技能**：`ai-text-humanizer-zh`, `humanizer`, `humanize-ai-text`, `humanize-zh`, `unclecheng-reduce-ai-perception-v2`, `writing-polish`
- **详情**：[skillsets/marketing-content-deai.md](skillsets/marketing-content-deai.md)

### 社媒运营 (`marketing-social-media-operation`)
- **场景**：marketing / social-media-operation
- **摘要**：从小红书/抖音/B站热门内容抓取与趋势分析、小红书/公众号/抖音/私域全平台运营策略与涨粉规划，到多平台发布级自媒体文案生成（小红书/知乎/公众号/抖音）、各平台内容优化与互动率提升、微信公众号爆文创作与SEO优化，再到全链路新媒体运营闭环（行业分析→竞品→养号→爆款→互动钩子）的完整社媒运营工作流。
- **包含技能**：`content-hunter`, `social-media-operator`, `content-writer`, `social-media-optimizer`, `wechat-mp-writer`, `newmedia-operations`
- **详情**：[skillsets/marketing-social-media-operation.md](skillsets/marketing-social-media-operation.md)

### 脚本拆解 (`media-script-breakdown`)
- **场景**：media / script-breakdown
- **摘要**：从专业四幕AI视频剧本与剧集拆分分镜脚本生成、电影视频剧本到分镜表格转换（镜号/景别/画面/人物/场景/音效）、短剧剧本角色塑造与剧情设计，到短视频分镜脚本撰写（黄金3秒/情绪钩子/镜头语言）、视频脚本分镜结构化输出与图谱管道式剧本生成管理的完整脚本拆解工作流。覆盖剧本创作、分镜转化、场景设计、制片规划全链路。
- **包含技能**：`seedance2-storyboard-generator`, `script-to-storyboard`, `short-drama-writer`, `ai-viral-team-script-writing`, `video-script-generator`, `story-master`
- **详情**：[skillsets/media-script-breakdown.md](skillsets/media-script-breakdown.md)

### 短视频文案 (`media-short-video-copy`)
- **场景**：media / short-video-copy
- **摘要**：从抖音快手小红书视频号短视频文案一键提取（标题/简介/口播文案/违禁词提醒）与多平台视频脚本全类型创作、爆款短视频脚本生成（抖音/B站/YouTube/小红书/视频号）与黄金3秒口播脚本方法论，到短视频脚本标题封面一站式生成与自媒体多平台爆款标题创作的完整短视频文案工作流。覆盖文案提取、脚本创作、口播生成、标题优化全链路。
- **包含技能**：`douyin-copy-extract`, `video-script-creator`, `cn-video-script-writer`, `viral-script-writer`, `short-video-script`, `viral-title-generator`
- **详情**：[skillsets/media-short-video-copy.md](skillsets/media-short-video-copy.md)

### 分镜设计 (`media-storyboard-design`)
- **场景**：media / storyboard-design
- **摘要**：从剧本文本到标准分镜表格转换（镜号/景别/拍摄角度/画面内容/人物/音效）与电影感镜头运动设计（推拉摇移/景别/构图），到AI视频提示词与分镜脚本构思（文生视频/图生视频/多模态参考）与AI绘画视频提示词参数化构建，再到专业四幕分镜脚本生成与视频脚本分镜描述画面提示词输出的完整分镜设计工作流。覆盖分镜规划、镜头设计、画面提示词、视觉预览全链路。
- **包含技能**：`script-to-storyboard`, `video-cinematography`, `seedance-shot-design`, `prompt-bozo`, `seedance2-storyboard-generator`, `ai-video-script`
- **详情**：[skillsets/media-storyboard-design.md](skillsets/media-storyboard-design.md)

### 视频剪辑 (`media-video-editing`)
- **场景**：media / video-editing
- **摘要**：从AI对话式视频剪切合并与FFmpeg自动精彩片段提取字幕生成、自然语言驱动FFmpeg命令生成（剪辑/裁剪/转换/压缩）与多功能视频编辑（剪切/合并/格式转换/提取音频/添加字幕），到自动生成视频脚本字幕标题与Remotion+React程序化视频创作的完整视频剪辑工作流。覆盖素材处理、智能剪辑、格式转换、程序化创作全链路。
- **包含技能**：`clip-editor`, `video-clip-assistant`, `ffmpeg-video-editor`, `video-editor`, `video-editor-helper`, `remotion-video-toolkit`
- **详情**：[skillsets/media-video-editing.md](skillsets/media-video-editing.md)

## 三、本地已安装技能索引
> 以下技能来自当前环境已安装列表。未标注 GitHub 的条目表示尚未发布到本仓库作者账号，仅作索引。

### 视频剪辑 (`media-video-editing`)
| 名称 | 描述 | GitHub |
|---|---|---|
| `ffmpeg-video-editor` | Generate FFmpeg commands from natural language video editing requests - cut, trim, convert, compress, change aspect r... | — |
| `remotion-video-toolkit` | Complete toolkit for programmatic video creation with Remotion + React. Covers animations, timing, rendering, caption... | — |
| `video-clip-assistant` | 视频自动剪辑助手。基于 FFmpeg 自动提取精彩片段、生成字幕、裁剪时长、制作短视频，支持多平台导出。 | — |
| `video-editor` | 多功能视频编辑工具。使用 FFmpeg 执行剪切、合并、格式转换、提取音频、添加字幕、缩放、裁剪、调速等任务。 | — |

### 分镜设计 (`media-storyboard-design`)
| 名称 | 描述 | GitHub |
|---|---|---|
| `ai-video-script` | AI视频脚本生成器。根据主题/关键词生成完整视频脚本，包含分镜描述、画面提示词、配音文案。 | — |
| `prompt-bozo` | AI绘画与AI视频制作的提示词生成助手。支持文生图、图生图、文生视频、图生视频等多种生成模式的参数化提示词构建。 | — |
| `script-to-storyboard` | 将电影/视频剧本转换为分镜脚本表格。适用于剧本文本解析为结构化分镜、根据场景描述生成拍摄计划。 | — |
| `seedance2-storyboard-generator` | Generate professional four-act AI video scripts, episode breakdowns, asset prompts, and Seedance 2.0 storyboard scripts. | — |
| `video-cinematography` | 电影感拍摄与镜头运动设计。运镜方案、景别规划、构图指导、镜头衔接节奏设计。 | — |

### 脚本拆解 (`media-script-breakdown`)
| 名称 | 描述 | GitHub |
|---|---|---|
| `ai-viral-team-script-writing` | 短视频脚本撰写与分镜设计。黄金3秒开头、分镜脚本、槽点埋梗、情绪钩子、视频生成配置推荐。 | — |
| `short-drama-writer` | 短剧剧本生成器。竖屏短剧、微短剧、剧情设计、角色塑造。 | — |
| `story-master` | 剧情生成管道流技能。多剧集连续生成、图谱管理、AI质检+人工确认双控机制。管理人物、场景、钩子关联关系。 | — |
| `video-script-generator` | 生成短视频脚本和分镜。输入产品/主题/受众/时长，输出JSON/YAML结构化脚本+分镜。支持多种模板。 | — |

### 短视频文案 (`media-short-video-copy`)
| 名称 | 描述 | GitHub |
|---|---|---|
| `cn-video-script-writer` | 短视频脚本生成专家，面向抖音、B站、YouTube、小红书、视频号内容创作者，快速生成爆款脚本和文案。 | — |
| `douyin-copy-extract` | 抖音文案一键提取。从抖音/快手/小红书/视频号分享链接提取标题、简介、口播文案，含违禁词提醒。 | — |
| `douyin_video_download` | 下载抖音视频，获取视频信息。支持短链接和完整URL。默认保存到 E:\\douyin_videos | [douyin_video_download](https://github.com/baiye12/douyin-download) |
| `short-video-script` | 短视频脚本创作技能。用于生成抖音、快手、B站、视频号等平台的短视频脚本、标题、封面建议。 | — |
| `viral-script-writer` | 爆款口播视频脚本创作专家。基于50,000+高播放量视频分析的方法论，创作符合黄金3秒原则的口播脚本。 | — |
| `viral-title-generator` | 自媒体爆款标题生成器。为小红书/公众号/抖音/知乎/B站创作者生成高点击率标题。 | — |

### 社媒运营 (`marketing-social-media`)
| 名称 | 描述 | GitHub |
|---|---|---|
| `content-hunter` | 短视频平台热门内容抓取机器人。支持小红书、抖音、B站，可分批抓取热门内容并自动生成汇报。 | — |
| `content-writer` | 自媒体内容生成器。为小红书、知乎、公众号、抖音生成发布就绪的多平台内容，含平台原生格式和风格适配。 | — |
| `newmedia-operations` | 全链路新媒体运营技能。覆盖行业分析→竞品分析→账号养号→爆款内容创作→互动钩子设计。适用抖音、视频号、小红书。 | — |
| `social-media-operator` | 自媒体运营全能助手。小红书、公众号、抖音、私域流量一站式运营指南。写爆款文案、规划内容日历、分析数据、制定涨粉策略。 | — |
| `social-media-optimizer` | 为内容创作者优化社交媒体内容。针对微信、小红书、知乎、B站、抖音提供定制化的优化建议，提高曝光率和互动率。 | — |

### 广告文案 (`marketing-ad-copy`)
| 名称 | 描述 | GitHub |
|---|---|---|
| `ad-copywriter` | 广告文案生成器。信息流、朋友圈、搜索、直通车、巨量引擎、Google Ads全平台文案，含A/B测试和ROI计算。 | — |
| `copywriting` | Write persuasive copy. Covers AIDA/PAS/FAB formulas, headline writing, emotional triggers, objection handling, and A/... | — |
| `ecommerce-copywriter` | 电商爆款文案生成器。为淘宝/拼多多/抖音/京东卖家生成高转化率的商品标题、详情页文案、卖点提炼和促销文案。 | — |
| `marketing-skills` | 23个营销模块，覆盖CRO/SEO/文案/分析/广告/发布，提供清单、框架和即用交付物。 | — |

### 内容去AI味 (`marketing-content-deai`)
| 名称 | 描述 | GitHub |
|---|---|---|
| `ai-text-humanizer-zh` | 中文AI文本检测与改写工具。检测16+类AI特征，自动改写冗余表达，输出AI概率分数和详细报告。 | — |
| `humanize-zh` | 将AI生成的机械化文本转换为自然、有人情味的人类写作风格。 | — |
| `humanizer` | Remove signs of AI-generated writing from text. Based on Wikipedia's 'Signs of AI writing' guide. Detects and fixes 2... | — |
| `unclecheng-reduce-ai-perception-v2` | 去除文本中的AI写作痕迹。检测并修复AI高频词汇、过度结构化、机械连接词、公式化结尾等问题。 | — |
| `writing-polish` | 中文写作与润色。润色文章、改写段落、优化文风、修改措辞，提升语言流畅度和表达力。 | — |

### 周报日报 (`hr-weekly-daily-report`)
| 名称 | 描述 | GitHub |
|---|---|---|
| `chinese-daily-report-generator` | 职场人日报/周报生成器。根据工作记录自动生成结构化日报周报，含问题复盘板块。 | — |
| `feishu-weekly-report` | 飞书周报生成。通过飞书API拉取聊天记录和本地daily memory自动汇总，按模板整理输出周报。 | — |
| `smart-reporter` | 智能报告生成器。自动分析数据并生成专业报告，支持日报/周报/月报/分析报告，可输出到飞书或本地文件。 | — |
| `smart-weekly-report` | 根据职业角色和工作内容，自动提炼关键信息，生成结构化、专业且有洞察力的周报，含问题分析与下周计划。 | — |
| `work-report` | 生成工作汇报PPT。使用python-pptx库，宋体排版，10页以内，适用于周报月报项目汇报。 | — |

### 办公文档 (`office-docs`)
| 名称 | 描述 | GitHub |
|---|---|---|
| `docx` | Use this skill whenever the user wants to create, read, edit, or manipulate Word documents (.docx files) or Word temp... | — |
| `pdf` | Use this skill whenever the user wants to do anything with PDF files. This includes reading or extracting text/tables... | — |
| `pdf-reading` | Use this skill when you need to read, inspect, or extract content from PDF files — especially when file content is NO... | — |
| `pptx` | Use this skill any time a .pptx or .potx file is involved in any way — as input, output, or both. This includes: crea... | — |
| `xlsx` | Use this skill any time a spreadsheet file is the primary input or output. This means any task where the user wants t... | — |

### 工具与系统 (`tooling`)
| 名称 | 描述 | GitHub |
|---|---|---|
| `agent-browser` | 用于 AI 代理的浏览器自动化 CLI。当用户需要与网站交互（浏览页面、填写表单、点击按钮、截图等）时使用。 | — |
| `aihot` | AI HOT 中文 AI 资讯查询 Skill。获取今日 AI 圈动态、AI 日报、AI 热点、最新发布信息。 | — |
| `consolidate-memory` | Reflective pass over your memory files — merge duplicates, fix stale facts, prune the index. | — |
| `find-skills` | 场景驱动+关键词双模式技能发现工具。当用户用自然语言描述场景/需求（如"我想做一个海报""帮我分析股票"），或明确说"安装技能/find skills/找个skill"时，自动从官方内置、本地已安装、SkillHub、虾评、GitHu... | — |
| `find-skills-sh` | 从 skills.sh 生态发现和安装 agent skills。当用户说'从skills.sh安装'、'找skills'、'agent skills排行'时使用。 | — |
| `frontend-design` | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aes... | — |
| `schedule` | Create or update a scheduled task that runs automatically. Use when the user says things like "every day", "each morn... | — |
| `setup-cowork` | Guided Cowork setup — install a matching plugin, try a skill, connect tools. | — |
| `skills-sh` | Agent Skills 排行榜和目录。通过 npx skills add 从 skills.sh 安装技能。当用户说'从skills.sh安装'、'找skills'、'agent skills排行'时使用。 | — |
| `use-my-browser` | 浏览器交互路由决策。当任务依赖用户实时浏览器状态、登录态页面、localhost应用、表单/上传/下载、DOM/iframe/Shadow DOM检查时使用。 | — |
| `web-tools-guide` | MANDATORY before calling web_search, web_fetch, browser, or opencli. Contains required error-handling procedures, fal... | — |

## 四、快速安装
### 安装作者自有技能
```bash
# 方式 A：skills.sh / npx
npx skills add baiye12/ai-short-ad
npx skills add baiye12/skill-improver

# 方式 B：git clone 到 agent skills 目录
SKILLS_DIR="${HOME}/.claude/skills"  # 按你的 agent 实际路径调整
git clone https://github.com/baiye12/ai-short-ad.git "$SKILLS_DIR/ai-short-ad"
git clone https://github.com/baiye12/douyin-download.git "$SKILLS_DIR/douyin-download"
git clone https://github.com/baiye12/skill-improver.git "$SKILLS_DIR/skill-improver"
git clone https://github.com/baiye12/workbuddy-session-manager.git "$SKILLS_DIR/workbuddy-session-manager"
git clone https://github.com/baiye12/agent-memory-dist.git "$SKILLS_DIR/agent-memory-dist"
```

### 克隆本合集
```bash
git clone https://github.com/baiye12/miao-skill-pack.git
cd miao-skill-pack
```
