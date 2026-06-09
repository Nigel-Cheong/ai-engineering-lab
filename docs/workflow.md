# Benchmark Workflow

## Goal

Run the same benchmark across multiple AI coding tools and compare results fairly.

## Tools To Compare

- ChatGPT
- Claude
- Cursor
- Antigravity IDE
- Antigravity CLI
- Ollama
- LM Studio

## Recommended Process

### 1. Choose A Benchmark

Start with:

```text
benchmarks/task-manager/README.md
```

Read the benchmark before prompting any tool.

### 2. Use The Same Prompt

Use the same prompt file for each tool.

Suggested order:

1. `prompts/architecture.md`
2. `prompts/implementation.md`
3. `prompts/testing.md`
4. `prompts/bug-fixing.md`
5. `prompts/refactoring.md`

### 3. Record Tool Outputs

Save notes and generated output under:

```text
evaluations/<tool-name>/
```

Example:

```text
evaluations/chatgpt/task-manager-notes.md
evaluations/claude/task-manager-notes.md
```

### 4. Use The Same Starting Conditions

For fair comparison:

- Use the same benchmark description
- Use the same prompt text
- Use the same time limit if applicable
- Use the same target tech stack if you specify one
- Use a fresh branch or fresh copy for each tool
- Do not manually fix one tool's output more than another's

### 5. Run The Project

For each generated implementation, record:

- Install command
- Dev server command
- Test command
- Build command
- Any errors encountered

Example:

```bash
npm install
npm run dev
npm test
npm run build
```

Commands may differ by stack. Record the exact commands used.

### 6. Score The Result

Copy:

```text
scorecards/benchmark-template.md
```

into the relevant evaluation folder and fill it out.

Example:

```text
evaluations/chatgpt/task-manager-scorecard.md
```

### 7. Compare Results

Compare tools on:

- Correctness
- Completeness
- Code quality
- Ease of setup
- Test quality
- Debugging ability
- Refactoring quality
- Documentation quality

## Public Safety Checklist

Before committing results:

- Remove API keys
- Remove tokens
- Remove private URLs
- Remove customer or company data
- Replace real credentials with placeholders
- Confirm generated code is safe to publish

## Suggested Evaluation Naming

Use consistent filenames:

```text
evaluations/<tool>/task-manager-architecture.md
evaluations/<tool>/task-manager-implementation.md
evaluations/<tool>/task-manager-test-results.md
evaluations/<tool>/task-manager-scorecard.md
```
