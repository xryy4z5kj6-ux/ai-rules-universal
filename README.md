# AI 协作规则（跨平台通用版）

一套从 Trae IDE 实战环境中提炼的 AI 协作规则，去掉了平台特有依赖，任何 AI 都能直接用。

## 文件说明

| 文件 | 内容 | 适用场景 |
|------|------|----------|
| `00-core.md` | 通用思维原则（最小上下文、反幻觉、先观察再操作、输出质量） | 所有任务，始终生效 |
| `10-legal-research.md` | 法学论文写作流程和学术规范 | 法学学术写作时激活 |
| `11-workflow-reliability.md` | 工作流可靠性（先交付再完善、防卡死、防空转） | 多步骤复杂任务时激活 |

## 各平台使用方法

### Claude Code
```bash
cat 00-core.md >> CLAUDE.md
cat 10-legal-research.md >> CLAUDE.md
cat 11-workflow-reliability.md >> CLAUDE.md
```

### Cursor
```bash
cat 00-core.md 10-legal-research.md 11-workflow-reliability.md > .cursorrules
```

### Trae IDE
```bash
cp *.md .trae/rules/
```

### ChatGPT / 任意对话式 AI
把 `00-core.md` 的内容粘贴到 System Prompt 或 Custom Instructions 中。

### GitHub Copilot
在 `.github/copilot-instructions.md` 中写入规则内容。

## 规则优先级

1. 用户指令 > 一切规则
2. 核心层（00-core） > 领域层（10-、11-）
3. 后加载的规则 > 先加载的规则

## 规则来源

这些规则来自 Trae IDE 的实战环境，经过法学论文写作、飞书自动化、多文件处理等场景的反复验证。