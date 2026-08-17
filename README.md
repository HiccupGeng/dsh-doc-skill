# dsh-doc-skill — 规范文档生成技能

按全局「文档生成规范」生成一篇 Markdown 文档的 DeepSeek Harness (DSH) 技能：自动在当前项目下创建/复用 `docs/` 文件夹，文件名格式 `yyyy_MM_dd_HH_<文档名>.md`，正文按文档类型展开完整章节，并在回复中附带类型感知的「落盘前可再确认」检查提示。

纯 Markdown 技能，零依赖、零代码，复制即用。

## 功能

- 自动取**真实时间戳**（`Get-Date` / `date`，禁止编造）生成文件名前缀
- 支持 7 类文档：开发实施计划、项目架构计划、上游接口说明文档、测试计划、部署说明文档、需求说明文档、变更说明等
- 类型感知的「落盘前可再确认」检查项清单（仅在回复中提示，不写入文档正文）
- 与已有规划/讨论内容「固化而非重写」地叠加落盘
- 例外文件保护（README.md / CHANGELOG.md / LICENSE 等不进 docs/）

## 安装

方式一：用户级（所有项目生效）

```bash
# Linux / macOS
mkdir -p ~/.dsh/skills
cp doc.md ~/.dsh/skills/doc.md

# Windows PowerShell
New-Item -ItemType Directory -Path "$env:USERPROFILE\.dsh\skills" -Force
Copy-Item doc.md "$env:USERPROFILE\.dsh\skills\doc.md"
```

方式二：项目级（仅当前项目生效，随仓库分发）

```bash
mkdir -p .dsh/skills
cp doc.md .dsh/skills/doc.md
```

DSH 技能目录**热加载**：文件放入后无需重启，下一次会话即可在技能目录（`<available_skills>`）与 `/` 菜单中看到 `doc`。

## 用法

```
/doc 订单系统开发实施计划
/doc 用户中心项目架构计划
/doc 支付上游接口说明文档
/doc 回归测试计划
/doc 生产环境部署说明文档
```

在 DSH Web / TUI 输入框直接输入 `/doc <文档类型或标题>`，或直接用自然语言让模型生成（如「帮我写一份回归测试计划」），模型会自动加载本技能。

## 生成的文件

`<项目根>/docs/yyyy_MM_dd_HH_<文档名>.md`，例如：

```
docs/2026_08_17_11_订单系统开发实施计划.md
```

## 兼容性

本技能由 Claude Code 自定义斜杠命令 `/doc` 适配而来，frontmatter 符合 DSH 技能规范（`name` / `description` / `whenToUse`）。DSH 兼容扫描 `.agents/skills` 目录，同一份内容稍作调整亦可用于其他支持 `SKILL.md` 约定的 agent（Claude Code / Codex 等）。

## License

[MIT](LICENSE)
