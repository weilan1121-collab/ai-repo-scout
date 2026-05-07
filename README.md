# Mimo Repo Scout

Mimo Repo Scout is a tiny Agent/AI command-line demo for understanding unfamiliar repositories. It scans a repo, compresses the README, package metadata, source tree, and language mix into structured context, then generates a Markdown technical report.

The project is intentionally small: it is easy to review, easy to run, and concrete enough to show an AI-driven build artifact for a Mimo free quota application.

## Agent Workflow

1. **Scanner Agent** reads repository structure and extracts useful signals while skipping noisy folders such as `.git`, `node_modules`, `dist`, and `coverage`.
2. **Report Agent** turns the structured context into a summary, core module list, risks, and next actions.
3. **CLI Runner** writes the report to Markdown so it can be committed, shared, or attached to an application.

## Run

```bash
npm start
```

This writes:

```text
reports/demo-report.md
```

Scan another repository:

```bash
node src/cli.js --repo ../some-project --out reports/some-project-report.md
```

## Optional AI Mode

Without an API key, the tool uses a deterministic local fallback report. To enable model reasoning:

```bash
OPENAI_API_KEY=your_api_key node src/cli.js --repo . --out reports/demo-report.md
```

You can override the model with:

```bash
OPENAI_MODEL=gpt-4o-mini
```

## Test

```bash
npm test
```

The tests use Node's built-in `node:test` runner and do not require third-party dependencies.

## Project Structure

```text
src/
  cli.js
  repoScanner.js
  reportAgent.js
tests/
  cli.test.js
  repoScanner.test.js
  reportAgent.test.js
reports/
  demo-report.md
```

## Mimo Application Description

我构建了一个名为 Mimo Repo Scout 的轻量级 Agent/AI CLI 工具，用于自动分析 GitHub 仓库并生成技术理解报告。它会先扫描 README、package.json、目录结构和关键源码文件，压缩成结构化上下文，再由 Report Agent 生成项目摘要、核心模块、潜在风险和下一步开发建议。若配置 OpenAI API Key，会调用模型进行推理；没有 Key 时也能使用本地启发式规则生成可复现报告。这个项目解决的是开发者接手陌生仓库时信息分散、重复询问 AI、输出不稳定的问题，可作为代码审查、项目交接和 Agent 辅助开发的基础工具。

See `APPLICATION.md` for copy-ready application notes and proof suggestions.

## License

MIT
