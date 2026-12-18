# Codex 全局规则

`AGENTS.md` 用于设置 Codex 的个人工作规则。本页列出规则中引用的 Skill、插件和 MCP，以及在另一台机器上恢复配置的方法。[查看全局规则](AGENTS.md)

## 适用人群与场景

这套规则适合经常用 Codex 处理多类任务，希望在不同项目中沿用写作、文件修改、权限确认和结果验收习惯的用户。

| 适用人群 | 典型场景 |
| --- | --- |
| 研究生、科研人员 | 评估选题，检索和整理文献，写作与润色论文，检查实验结果，准备组会、开题或答辩 PPT。 |
| 开发者、科研工程人员 | 修改代码、修复问题、编写实验脚本、核验运行结果，以及更新项目文档。 |
| 经常处理办公文档或内容的用户 | 起草报告、方案和发布文案，检查 Word 或 PPT 中的图表和数据，修改已有文档或演示文稿。 |
| 用 Codex 辅助求职的用户 | 按条件查找职位。需要跟进订阅时，按规则确认授权后再更新订阅状态。 |

## 启用全局规则

1. 下载本仓库，保留 `AGENTS.md` 和 `skills/` 目录。
2. 将文件放到 Codex 用户配置目录。默认是 `~/.codex/AGENTS.md`，Windows 对应 `%USERPROFILE%\.codex\AGENTS.md`。如果已设定 `CODEX_HOME`，使用该目录下的 `AGENTS.md`。已有全局规则时，先备份并合并需要保留的内容。
3. 将 [skills](skills) 下的三个目录完整复制到同一个技能目录，保留各自的 `references/`。如果已经从论文工作流安装了同一版本，复用现有目录。
4. 如果文件中的 `D:\Codex\.codex\skills\...` 与当前机器的路径不同，将文件中的路径引用改为实际安装的 `SKILL.md` 路径。打开新的 Codex 会话，确认全局规则已加载。[Codex 官方 AGENTS.md 指南](https://github.com/openai/codex/blob/main/docs/agents_md.md)

## 按任务加载专项规则

全局规则保留日常表达、权限、工具选择和完成条件。遇到下列任务时，先读取对应 Skill 的入口，再读取与任务匹配的原文。

| 任务 | 配套规则 |
| --- | --- |
| 评估选题与创新性，起草、润色或评审论文 | [research-principles](skills/research-principles/SKILL.md) |
| 设计、跟进或验收实验，判断是否需要补充实验 | [research-experiments](skills/research-experiments/SKILL.md) |
| 阅读文档、核对图表、设计或修改幻灯片 | [office-review](skills/office-review/SKILL.md) |

安装后可以让 Codex 说明“建议补充实验前应先检查什么”，并列出读取的规则文件。应能定位到[实验设计与必要性评估](skills/research-experiments/references/experiment-design.md)，说明实验能为核心主张提供什么新证据。

## 安装 Skill

手动安装时，将包含 `SKILL.md` 的完整 Skill 目录复制到 `~/.agents/skills/`。Windows 对应 `%USERPROFILE%\.agents\skills\`。仅在一个项目中使用时，将目录放到该项目的 `.agents/skills/`。保留目录内的脚本、模板和资源，安装后在新会话里用 `$` 搜索 Skill 名称。[Codex 官方 Skills 指南](https://github.com/openai/codex/blob/main/docs/skills.md)

| Skill | 安装方式 | 来源 |
| --- | --- | --- |
| `graduate-paper-workflow` 及配套 Skill | 按项目 README 安装工作流入口和所需配套目录。项目提供 `anti-defensive-writing`、`nature-paper2ppt`、改编版 `ppt-master` 等 Skill。 | [GDZ123717/graduate-paper-workflow](https://github.com/GDZ123717/graduate-paper-workflow) |
| `caveman` | 有 Node.js 时运行下方命令，仅安装 Skill。聊天中可用 `$caveman` 调用。 | [Caveman 的 Codex 安装说明](https://github.com/JuliusBrussee/caveman/blob/main/INSTALL.md#codex) |
| `no-negative-echo` | 下载上游的 `no-negative-echo/` 目录并按手动步骤安装。 | [LB623/no-negative-echo](https://github.com/LB623/no-negative-echo) |
| `planning-with-files` | 将上游的 `.agents/skills/planning-with-files/` 整个复制到技能目录。需要文件式规划时调用 `$planning-with-files`。 | [Codex 安装说明](https://github.com/OthmanAdi/planning-with-files/blob/master/docs/codex.md) |
| 个人 `pdf` | 复制 OpenAI 仓库中的 `skills/.curated/pdf/`。需要渲染时准备 Poppler（`pdftoppm`），需要提取或生成 PDF 时按 Skill 安装相应的 Python 库。 | [OpenAI PDF Skill](https://github.com/openai/skills/tree/main/skills/.curated/pdf) |

```powershell
npx -y github:JuliusBrussee/caveman -- --only codex --no-hooks
```

## 安装插件

Codex 桌面端可在 **Plugins** 中安装可用插件。对于提供 Codex 市场的第三方插件，可以用下面的 CLI 命令。安装后新开一个会话，在插件列表或 `$` 菜单中确认插件和 Skill 已出现。[Codex 官方插件文档](https://developers.openai.com/codex/plugins)

| 插件 | 配置 | 来源 |
| --- | --- | --- |
| Ponytail | 安装 `ponytail`，用于编程任务。在满足全部明确需求和验收条件的前提下，优先选择简单实现。 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| ARS-Codex | 安装 `ars-codex`，在论文全流程或跨阶段任务中调用 `academic-research-suite`。 | [Imbad0202/academic-research-skills-codex](https://github.com/Imbad0202/academic-research-skills-codex) |
| OpenAI 办公插件 | 在客户端查找 Documents、Presentations、Spreadsheets 和 Template Creator。Spreadsheets 包含 `excel-live-control`。实时 Excel 还需要在目标工作簿中打开并登录 ChatGPT for Excel 加载项，并确认 Codex 能访问工作簿。 | [OpenAI 插件入口](https://developers.openai.com/codex/plugins) |
| GitHub | 如需让 Codex 读取或更新此仓库，在 Plugins 安装 GitHub，并连接有仓库访问权限的 GitHub 账号。 | [OpenAI GitHub 插件](https://github.com/openai/plugins/tree/main/plugins/github) |

```powershell
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
codex plugin marketplace add Imbad0202/academic-research-skills-codex --ref main
codex plugin add ars-codex@ars-codex
```

如果环境中已有同名插件，沿用现有安装。原规则按 `openai-primary-runtime`、`openai-primary-runtime-local` 的顺序选择同名办公 Skill。`openai-primary-runtime-local` 适用于已经配置该本地插件市场的环境。可运行 `codex plugin marketplace list` 检查当前可用的市场。PDF 任务优先加载上文的个人 `pdf` Skill。

## 配置 MCP

以下示例使用 Windows 原生 Codex。Word 和 PowerPoint 的实时功能需要同一台机器上安装相应的 Microsoft Office 桌面应用。安装 `uv` 后，确认终端能运行 `uvx`，再按需添加服务。[uv 安装指南](https://docs.astral.sh/uv/getting-started/installation/)

| 服务 | 配置前准备 | 上游 |
| --- | --- | --- |
| `powerpoint` | 安装 Windows 桌面版 PowerPoint。使用改编版 `ppt-master` 新建演示文稿时，按论文工作流说明准备 `python-pptx`。 | [PowerPoint MCP 中文指南](https://github.com/Ayushmaniar/powerpoint-mcp/blob/main/README.zh-CN.md) |
| `word-mcp-live` | 安装 Windows 桌面版 Word。测试实时读写前，先在 Word 中打开目标文档。 | [word-mcp-live](https://github.com/ykarapazar/word-mcp-live) |
| `zotero-mcp` | 在 Zotero 的「工具 → 附加组件」中安装上游 Releases 的 `.xpi`。重启 Zotero，在插件设置中启用 MCP 服务。示例使用默认端口 `23120`，运行时保持 Zotero 打开。 | [Zotero MCP Plugin](https://github.com/cookjohn/zotero-mcp) |
| `openhire` | 首次启动会下载公开职位索引。普通查询使用 `search_jobs`，订阅更新按全局规则处理。 | [OpenHire MCP](https://github.com/gzchenhao/openhire) |

```powershell
codex mcp add powerpoint -- cmd /c uvx powerpoint-mcp
codex mcp add word-mcp-live -- uvx word-mcp-live
codex mcp add zotero-mcp --url http://127.0.0.1:23120/mcp
codex mcp add openhire -- uvx openhire@latest serve
codex mcp list
```

`codex mcp add` 会保存到当前 Codex 用户配置。手动配置时，在同一配置目录的 `config.toml` 中使用 `[mcp_servers.<服务名>]`，命令型服务填 `command` 和 `args`，Zotero 填 `url`。已有同名服务时，先检查现有条目并按需更新，保留一份配置。[Codex 官方 MCP 文档](https://developers.openai.com/codex/mcp)

完全退出并重开 Codex 后，可用只读任务测试连接。让 Word 或 PowerPoint 列出当前文档或演示文稿，用 Zotero 查一篇已知文献，用 OpenHire 查询一个岗位。CLI 列表用于确认服务已登记，工具返回结果用于确认服务能用。
