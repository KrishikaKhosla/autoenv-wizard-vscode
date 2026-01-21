# AutoEnv Wizard (VS Code Extension)

AutoEnv Wizard is a VS Code extension that helps developers bootstrap
ready-to-code project environments from plain-English prompts.

## What it does
You describe the kind of project you want, and AutoEnv Wizard scaffolds
the environment directly inside your workspace.

## Features
- Prompt-driven setup: describe your project and AutoEnv generates a plan.
- Scaffolds folders and starter files.
- Creates and configures a Python virtual environment or a Node.js project.
- Installs dependencies and writes VS Code configuration files
  (`.vscode/settings.json`, `tasks.json`, `launch.json`).
- Optional Dev Container template.
- Pluggable AI layer: replace the rules-based planner with any LLM provider.

## Quick Start (Development)
1. Install dependencies:
   ```bash
   npm install
