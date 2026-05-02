# GitHub Actions

A collection of GitHub Actions workflows, custom actions, and automation examples for CI/CD pipelines.

## Overview

This repository serves as a practical reference for building and managing GitHub Actions workflows. It covers common automation patterns including continuous integration, deployment pipelines, scheduled jobs, and reusable workflow components.

## What's Inside

- **Workflows** — CI/CD pipeline definitions (`.github/workflows/`)
- **Custom Actions** — Reusable composite or JavaScript/Docker actions
- **Examples** — Annotated workflow snippets for common use cases

## Getting Started

### Prerequisites

- A GitHub account with access to GitHub Actions
- Basic familiarity with YAML syntax

### Using a Workflow

1. Copy the desired workflow file into your repository's `.github/workflows/` directory.
2. Adjust the trigger events, environment variables, and secrets as needed.
3. Push the changes — GitHub Actions will pick them up automatically.

## Workflow Triggers

Workflows in this repo may use the following common triggers:

| Trigger | Description |
|---|---|
| `push` | Runs on every push to a branch |
| `pull_request` | Runs when a PR is opened or updated |
| `schedule` | Runs on a cron schedule |
| `workflow_dispatch` | Manually triggered from the GitHub UI |

## Contributing

Contributions are welcome! Please open an issue or submit a pull request with your improvements or new workflow examples.

## License

This project is open source. See [LICENSE](LICENSE) for details.
