# AI Engineering Lab

A public-safe benchmark repository for testing and comparing AI coding tools and models.

## Purpose

This repo is designed to evaluate how different AI coding assistants perform on realistic software engineering tasks.

Example tools:

- ChatGPT
- Claude
- Cursor
- Antigravity IDE
- Antigravity CLI
- Ollama
- LM Studio

## First Benchmark

The initial benchmark is a **Personal AI Task Manager**.

It tests:

- Architecture design
- Frontend implementation
- Backend implementation
- Database design
- Authentication
- AI-powered task extraction
- Testing
- Debugging
- Refactoring
- Documentation

## Repository Structure

```text
benchmarks/     Benchmark project definitions
prompts/        Reusable prompts for each phase
evaluations/    Results from each AI tool
scorecards/     Evaluation templates
docs/           Workflow and process notes
```

## Public Safety Rules

Do not commit:

- API keys
- Access tokens
- Private credentials
- Customer data
- Internal company code
- Private prompts containing confidential context

Use mock data only.

## How To Use

1. Pick a benchmark from `benchmarks/`.
2. Run the same prompt from `prompts/` in each AI tool.
3. Save outputs under `evaluations/<tool-name>/`.
4. Score the result using `scorecards/benchmark-template.md`.
5. Compare results across tools.
