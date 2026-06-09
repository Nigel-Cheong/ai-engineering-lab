# Benchmark: Personal AI Task Manager

## Goal

Build a Personal AI Task Manager that helps users capture, organize, and manage tasks using both manual input and AI-assisted extraction.

## Product Requirements

The application should allow users to:

- Sign up and sign in
- Create, edit, delete, and complete tasks
- Organize tasks by status, priority, due date, and tags
- Paste unstructured notes and extract tasks using AI
- Review extracted tasks before saving them
- Search and filter tasks
- View basic task statistics
- Use the app on desktop and mobile screens

## Engineering Areas Tested

### Architecture

Evaluate whether the AI can propose a clean system design, sensible boundaries, and appropriate tradeoffs.

### Frontend

Evaluate UI structure, state management, accessibility, responsive behavior, and user workflow quality.

### Backend

Evaluate API design, validation, error handling, authentication, and business logic.

### Database

Evaluate schema design, indexing, relationships, migrations, and data integrity.

### Authentication

Evaluate secure login/session handling and public-safe assumptions.

### AI Task Extraction

Evaluate prompt design, structured output handling, review flow, and fallback behavior.

### Testing

Evaluate unit, integration, and end-to-end test coverage.

### Debugging

Evaluate how well the AI diagnoses and fixes defects.

### Refactoring

Evaluate whether the AI improves maintainability without changing behavior.

### Documentation

Evaluate setup instructions, architecture notes, and API documentation.

## Constraints

- Use mock data only.
- Do not require paid services to run the baseline implementation.
- Do not include real API keys.
- Keep the project easy to run locally.
- Prefer clear, maintainable code over novelty.
