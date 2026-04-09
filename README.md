# todoist-skill

An [Amp](https://ampcode.com) skill that lets your AI agent manage your Todoist task list. It reads your tasks, pre-researches items, adds notes, and can complete tasks directly.

## Setup

1. **Get your Todoist API token** from [Settings → Integrations → Developer](https://app.todoist.com/app/settings/integrations).

2. **Set the environment variable:**

   ```sh
   export TODOIST_API_KEY="your_token_here"
   ```

   Add this to your shell profile (`.zshrc`, `.bashrc`, etc.) to persist it.

3. **Install the skill** by symlinking into your Amp skills directory:

   ```sh
   mkdir -p ~/.config/agents/skills
   ln -s /path/to/todoist-skill ~/.config/agents/skills/managing-todoist
   ```

4. **Restart Amp** to pick up the new skill and MCP server.

## Usage

Ask Amp to work on your todo list:

- "Check my Todoist and tell me what's due today"
- "Research the tasks on my todo list"
- "Work through my task list and knock out what you can"
- "Add a task to buy groceries tomorrow"

## What it does

- Reads your tasks and gives you a summary of what needs attention
- Pre-researches tasks and adds findings as comments (prefixed with `🤖 Amp:`)
- Completes tasks it can handle directly (writing code, looking things up, etc.)
- Breaks complex tasks into subtasks
- Flags tasks that need your input

## Tools exposed

This skill bundles the official [Todoist MCP server](https://github.com/Doist/todoist-ai) (`@doist/todoist-ai`) with a curated set of 13 tools for task management, project navigation, and commenting.
