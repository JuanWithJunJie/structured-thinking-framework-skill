# Structured Thinking Framework Skill

一个面向中文职场和知识工作的结构化思维 skill。它帮助 Agent 把杂乱信息、会议记录、文章素材、方案、汇报、问题分析、决策选择、复盘和创新想法整理成清晰结构。

这个仓库本身就是一个标准 skill 目录：根目录包含 `SKILL.md`，并可被 OpenClaw、Claude Code、Codex 以及其他兼容 AgentSkills 规范的工具读取。

## 能做什么

- 信息整理：会议纪要、长文、访谈、口述、零散笔记。
- 表达写作：邮件、汇报、报告、PPT 大纲、方案、演讲。
- 问题分析：定义现状、期望、差距，建立假设和验证路径。
- 决策选择：用“收-理-议-定-盘”做权衡、建议和复盘。
- 创新设计：从用户场景出发，重构问题，发散方案并设计低成本验证。
- 会议共识：整理多人观点，归类争议，收束结论和行动项。

## 安装

### OpenClaw

```bash
openclaw skills install git:JuanWithJunJie/structured-thinking-framework-skill@main --global
```

或手动克隆到 OpenClaw 可发现的 personal agent skills 目录：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/JuanWithJunJie/structured-thinking-framework-skill.git ~/.agents/skills/structured-thinking-framework
```

### Claude Code

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/JuanWithJunJie/structured-thinking-framework-skill.git ~/.claude/skills/structured-thinking-framework
```

重启 Claude Code 或开启新会话后，可以直接说：

```text
/structured-thinking-framework 帮我把这段会议记录理成结构化纪要
```

### Codex

Codex 官方更推荐把要分发给其他开发者的能力打包为 plugin；这个仓库保持为通用 AgentSkills 目录，适合本地安装、调试和被其他工具复用。

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/JuanWithJunJie/structured-thinking-framework-skill.git ~/.codex/skills/structured-thinking-framework
```

在 Codex 中也可以显式调用：

```text
$structured-thinking-framework 帮我做个决策分析
```

如果你的 Codex 环境使用共享 AgentSkills 目录，也可以安装到：

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/JuanWithJunJie/structured-thinking-framework-skill.git ~/.agents/skills/structured-thinking-framework
```

## 使用示例

```text
帮我把这段会议记录理成结构化纪要：张三说新用户留存下降，可能是新手引导太长；李四说客服最近收到很多反馈，用户不知道第一步该干嘛；王五觉得应该先做一个视频教程；赵六说别急着改产品，先看数据。最后大家没定下来。
```

```text
我要给老板写一封邮件，说明我们应该把下季度重点从拉新转到激活。背景是投放成本涨了，新增用户质量下降，但已有注册用户里还有不少没完成关键动作。帮我写得更结构化一点。
```

```text
我现在纠结要不要接一个外包项目：钱不少，但会占用两个月晚上和周末；我自己的产品刚开始有一点用户反馈，继续做可能有长期价值。帮我结构化决策。
```

## 仓库结构

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
├── evals/
│   ├── evals.json
│   └── smoke-test-output.md
└── references/
    └── research/
```

## 资料说明

本仓库只包含原创/蒸馏后的 skill 指令、测试样例和研究摘要，不包含原始书籍、PDF 或全文资料。

`references/research/` 中的文件用于说明该 skill 的模型来源和设计取舍。Agent 平时只需要读取 `SKILL.md`；当需要审查设计背景或继续改进 skill 时，再阅读这些参考文件。

## 测试

`evals/evals.json` 包含 3 个 smoke prompts，用于检查 skill 是否能覆盖：

- 会议纪要整理
- 对上邮件/汇报写作
- 个人选择题决策分析

## 许可证

MIT。见 `LICENSE`。
