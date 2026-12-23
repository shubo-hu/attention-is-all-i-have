# Attention Is All I Have

[English](README.md) | 简体中文

一个 skill：让公式、图和解释挨在一起。

![改前：图、公式源码和符号表隔得很远，眼睛要来回跳。改后：单摆和公式挨在一起，每个符号就地标注，颜色一一对应。](assets/attention.zh-CN.png)

改善学习时讲解内容的排版，让复杂的概念更容易理解。

skill 正文是英文，中文提问时一样可用。

## 安装

**Claude Code**

```bash
claude plugin marketplace add shubo-hu/attention-is-all-i-have
claude plugin install attention-is-all-i-have@attention-is-all-i-have
```

**Codex**

```bash
codex plugin marketplace add shubo-hu/attention-is-all-i-have
codex plugin add attention-is-all-i-have@attention-is-all-i-have
```

**Antigravity**

```bash
npx skills add shubo-hu/attention-is-all-i-have -g -a antigravity
```

**Claude 应用**

下载本仓库，把 `skills/attention-is-all-i-have` 文件夹压缩成 ZIP，再作为自定义 skill 上传。具体位置见 Anthropic 的[帮助页面](https://support.claude.com/en/articles/12512180-use-skills-in-claude)。

**其他代理工具**

```bash
npx skills add shubo-hu/attention-is-all-i-have
```

装的时候可以选你用的工具。这条和 Antigravity 那条用的都是 Vercel 的 [skills](https://github.com/vercel-labs/skills) 安装器，需要先有 Node.js。也可以自己复制 `skills/attention-is-all-i-have` 文件夹。

文件夹遵循开放的 [Agent Skills](https://agentskills.io/specification) 格式，支持这个格式的工具应该都能读取。我自己只在 Claude 里用过。

## 改成适合你的样子

这个 skill 来自我自己的日常使用，所以有些段落讲的是我的经验。这些地方都标明了是“作者”（the author），免得你的代理把我的偏好当成你的。不合适的地方尽管改。

想法、标准和反馈是我的，大部分文字是 Claude 和我一起起草的。如果你觉得哪里不对，或者没讲清理由，欢迎提 issue。

## 我的其他 skill

- [Only My Rules](https://github.com/shubo-hu/only-my-rules)：找出 agent 自己编的、却写成是你要求的规则。
- [Stop Overprompting](https://github.com/shubo-hu/stop-overprompting)：别再让 agent 给现在的模型写 2025 年风格的 prompt。

## 许可证

[MIT](LICENSE)
