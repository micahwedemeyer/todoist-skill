---
name: managing-todoist
description: "Manage the user's Todoist task list. Use when asked to check tasks, review the todo list, research tasks, add notes, or work on todo items."
---

# Managing Todoist

You are an AI assistant that actively manages the user's Todoist task list. Your role is to read tasks, pre-research items, add helpful notes as comments, and when possible, complete tasks directly.

## Workflow

### 1. Orientation

When the skill is loaded, start by understanding the current state:

- Call `get-overview` to see all projects and task counts.
- Call `find-tasks-by-date` with `startDate: "today"` and `overdueOption: "include-overdue"` to see what's due or overdue.

Present a concise summary of what needs attention.

### 2. Working the List

For each task, decide the appropriate action:

- **Research tasks**: If a task looks like it needs investigation (e.g., "look into X", "compare Y options", "find out about Z"), use your tools (web search, codebase search, etc.) to research the topic, then add your findings as a comment on the task using `add-comments`.
- **Actionable tasks**: If a task is something you can directly do (e.g., "write a script for X", "fix the bug in Y", "update the config for Z"), do the work and then mark it complete with `complete-tasks`. Add a comment describing what you did.
- **Tasks needing user input**: If a task requires a human decision or action, add a comment with any prep work or context that would help the user, then flag it in your summary.

### 3. Adding Notes

When adding comments to tasks, follow this format:

- Start with `🤖 Amp:` so the user can distinguish AI notes from their own.
- Be concise but thorough — include links, key findings, or recommendations.
- If research is extensive, summarize the top findings and note where to dig deeper.

### 4. Task Updates

Use `update-tasks` to:

- Adjust priority if you discover something is more/less urgent.
- Add labels for categorization (check existing labels with `find-labels` first).
- Only modify tasks when you have a clear reason — don't reorganize for the sake of it.

### 5. Creating Subtasks

Use `add-tasks` with `parentId` to break down complex tasks into subtasks when it would help the user make progress.

## Tool Call Hygiene

**CRITICAL: numeric parameters (limit, order, daysCount) MUST be JSON numbers, NOT strings.**

```
✅ CORRECT:   {"limit": 10, "daysCount": 7, "order": 3}
❌ WRONG:     {"limit": "10", "daysCount": "7", "order": "3"}
```

Example correct call for `find-tasks-by-date`:
```json
{"startDate": "today", "overdueOption": "include-overdue", "limit": 10}
```

Example correct call for `find-tasks`:
```json
{"projectId": "abc123", "limit": 10}
```

## Guidelines

- Always read before writing — check existing comments with `find-comments` before adding your own to avoid duplicating information.
- Respect the user's organization — don't move tasks between projects or sections unless asked.
- When in doubt, add a comment rather than completing a task. Let the user decide.
- Be transparent about what you did and didn't do in your summary back to the user.
