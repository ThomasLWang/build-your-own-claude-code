# Day 4: Context System

> Goal: Make AI smarter - understand your project, remember conversations

## What are we building today?

Making Claude understand you better:
1. **Project awareness**: Know current directory, Git status, project type
2. **System prompt**: Set Claude's role and rules
3. **Conversation memory**: Long chats don't forget the beginning
4. **Session persistence**: Close and resume later

Like this:
```
You: What is this project about?
Claude: This is a Node.js project (I can tell from package.json),
named "my-app", it's a web application.
Currently on main branch with 3 uncommitted changes.

You: Show me what changed
Claude: According to git status, you modified:
- src/index.ts (10 lines changed)
- src/utils.ts (new file)
- package.json (added dependency)
```

## Concepts Explained (Plain English)

### What is "Context"?

Imagine talking to a stranger:
- **No context**: They don't know who you are, where you are, what you're doing
- **With context**: They know your name, you're a programmer, working on a project

Context is "background information". More context = Claude can help better.

### Where does context come from?

```
┌─────────────────────────────────────────────────────────────┐
│                      Context Sources                        │
│                                                              │
│  ┌──────────────────┐  ┌──────────────────┐                 │
│  │  Static Context   │  │  Dynamic Context  │                 │
│  │                  │  │                  │                 │
│  │  - System prompt │  │  - Current dir   │                 │
│  │  - Role definition│  │  - Git status    │                 │
│  │  - Tool docs     │  │  - Chat history  │                 │
│  │  - Safety rules  │  │  - Project info  │                 │
│  └──────────────────┘  └──────────────────┘                 │
│           │                    │                             │
│           └────────┬───────────┘                             │
│                    ▼                                         │
│           ┌──────────────────┐                               │
│           │  Combined into    │                               │
│           │  full prompt      │                               │
│           └──────────────────┘                               │
└─────────────────────────────────────────────────────────────┘
```

### System Prompt Structure

```
[Role Definition]
You are My Claude, an AI coding assistant...

[Safety Rules]
You must follow these rules...

[Tool Documentation]
You have these tools available...

[Environment Info]
Current directory: /Users/xxx/project
Project type: Node.js
Git branch: main
...

[Behavior Guidelines]
Be concise, code-first...
```

## What to Implement Today

### 1. System Prompt Generator
Build complete system prompt with role, rules, tools, environment

### 2. Project Info Collector
Auto-collect: current dir, project type, Git status, file structure

### 3. Conversation History Manager
Add messages, compress when too long, save/load

### 4. Session Persistence
Auto-save, restore last session, multi-session management

## After Today

You should see:
```
$ my-claude

Analyzing project...
✓ Detected Node.js project
✓ Git branch: main
✓ 3 uncommitted changes

══════════════════════════════════════════════════
  My Claude - Your AI Assistant
  Project: my-app (Node.js)
  Directory: /Users/xxx/projects/my-app
══════════════════════════════════════════════════

You: What is this project?
Claude: Based on my analysis:

This is a Node.js web app project named "my-app".

Structure:
- src/: source code
- package.json: defines dependencies...

Current Git status:
- On main branch
- 3 modified files
```

## Next Steps

- Read [DESIGN.md](./DESIGN.md) for specifications
- Read [TEST.md](./TEST.md) to verify

---

[← Day 3: Permission System](../day3/README.md) | [Day 5: UX Polish →](../day5/README.md)
