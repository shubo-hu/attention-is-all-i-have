# Attention Is All I Have

English | [简体中文](README.zh-CN.md)

A skill that keeps each formula, figure and explanation side by side.

![Before: a figure, a raw formula and a symbol list far apart, with the reader's eyes jumping between them. After: a pendulum and its formula side by side, each symbol labelled in place and in matching colours.](assets/attention.png)

This skill improves the layout of explanations when you are learning something. Now the graph, formula and explanation of the same stuff stay together.

## Install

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

**Claude app**

Download this repository, zip the folder `skills/attention-is-all-i-have`, and upload the ZIP as a custom skill. Anthropic's [help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) shows where.

**Other agents**

```bash
npx skills add shubo-hu/attention-is-all-i-have
```

It lets you pick your tool. This command and the Antigravity one use Vercel's [skills](https://github.com/vercel-labs/skills) installer, which needs Node.js. You can also copy `skills/attention-is-all-i-have` by hand.

The folder follows the open [Agent Skills](https://agentskills.io/specification) format, so tools that support it should be able to read it. I have only used it with Claude.

## Making it yours

This grew out of my own daily use, so some passages describe my experience. They are marked "the author" so that your agent doesn't mistake my preferences for yours. Change anything that doesn't suit you.

I set the ideas, the standards and the feedback, and Claude drafted most of the text with me. If something seems wrong or is missing its reason, please open an issue.

## My other skills

- [Only My Rules](https://github.com/shubo-hu/only-my-rules): finds the rules your agents made up and wrote down as if you had asked for them.
- [Stop Overprompting](https://github.com/shubo-hu/stop-overprompting): stops your agent writing 2025-style prompts for today's models.

## License

[MIT](LICENSE)
