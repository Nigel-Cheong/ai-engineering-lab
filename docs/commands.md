# Bash Setup Commands

These commands create the repository structure on macOS, Linux, or Git Bash on Windows.

```bash
mkdir -p ai-engineering-lab
cd ai-engineering-lab
mkdir -p benchmarks/task-manager
mkdir -p prompts
mkdir -p evaluations/{chatgpt,claude,cursor,antigravity,ollama,lmstudio}
mkdir -p scorecards
mkdir -p docs
touch README.md benchmarks/task-manager/README.md
touch prompts/{architecture,implementation,bug-fixing,testing,refactoring}.md
touch scorecards/benchmark-template.md docs/workflow.md
```

## Command Notes

- `mkdir -p` creates folders and does not fail if they already exist.
- `touch` creates empty files if they do not exist.
- Brace expansion creates several sibling folders or files in one command.
