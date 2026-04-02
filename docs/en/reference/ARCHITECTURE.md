# Architecture Reference

> Complete architecture overview for deeper learning

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           User Terminal                                 │
│                              │                                          │
│                              ▼                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    CLI Entry (index.ts)                         │   │
│  │                              │                                  │   │
│  │         ┌────────────────────┼────────────────────┐            │   │
│  │         ▼                    ▼                    ▼            │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐       │   │
│  │  │   Commands    │   │     REPL     │   │   Sessions   │       │   │
│  │  └──────────────┘   └──────────────┘   └──────────────┘       │   │
│  └──────────────────────────────┼──────────────────────────────────┘   │
│                                 │                                       │
│                                 ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                     Claude API Client                           │   │
│  │                              │                                  │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐       │   │
│  │  │System Prompt │   │   History    │   │  Tool Calls  │       │   │
│  │  └──────────────┘   └──────────────┘   └──────────────┘       │   │
│  └──────────────────────────────┼──────────────────────────────────┘   │
│                                 │                                       │
│                                 ▼                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                        Tool System                              │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │   │
│  │  │ ReadFile │  │WriteFile │  │   Bash   │  │  More... │       │   │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │   │
│  └─────────────────────────────┼───────────────────────────────────┘   │
│                                │                                        │
│                                ▼                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    Permission System                            │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐                      │   │
│  │  │   Rules  │→ │  Checker │→ │  Memory  │                      │   │
│  │  └──────────┘  └──────────┘  └──────────┘                      │   │
│  └─────────────────────────────┼───────────────────────────────────┘   │
│                                │                                        │
│                                ▼                                        │
│                         Filesystem / Shell                             │
└─────────────────────────────────────────────────────────────────────────┘
```

## Module Overview

### 1. CLI Layer
- `repl.ts`: Main interaction loop
- `commands.ts`: Command system
- `ui.ts`: Terminal beautification

### 2. API Layer
- `claude.ts`: Claude API client with streaming and tool support

### 3. Tool Layer
- `types.ts`: Tool interface definitions
- `registry.ts`: Tool registration
- `*Tool.ts`: Individual tool implementations

### 4. Permission Layer
- `rules.ts`: Permission rules
- `checker.ts`: Rule matching
- `memory.ts`: Remember user decisions

### 5. Context Layer
- `projectInfo.ts`: Project detection
- `systemPrompt.ts`: Prompt generation
- `history.ts`: Conversation management
- `session.ts`: Persistence

## Data Flow

### Normal Conversation
```
User Input → REPL → ClaudeClient → API → Response → Display
```

### Tool Call Flow
```
User Input
    ↓
ClaudeClient.sendMessage()
    ↓
Claude decides to use tool
    ↓
Permission check (rules → checker → memory)
    ↓
Execute tool
    ↓
Send result back to Claude
    ↓
Claude generates response
    ↓
Display to user
```

## Security Architecture

### Three-Layer Defense

```
Layer 1: Rule Matching (Fast)
    ↓ No match
Layer 2: Keyword Detection
    ↓ No dangerous keywords
Layer 3: Hardcoded Forbidden
    ↓
Decision: allow / ask / deny
```

## Complete File Structure

```
my-claude/
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts              # Entry
│   ├── api/
│   │   └── claude.ts         # API client
│   ├── cli/
│   │   ├── repl.ts           # REPL loop
│   │   ├── commands.ts       # Commands
│   │   ├── ui.ts             # UI
│   │   └── types.ts          # Types
│   ├── tools/
│   │   ├── index.ts
│   │   ├── types.ts
│   │   ├── registry.ts
│   │   ├── ReadFileTool.ts
│   │   ├── WriteFileTool.ts
│   │   └── BashTool.ts
│   ├── permissions/
│   │   ├── index.ts
│   │   ├── types.ts
│   │   ├── rules.ts
│   │   ├── checker.ts
│   │   ├── memory.ts
│   │   └── prompt.ts
│   ├── context/
│   │   ├── index.ts
│   │   ├── types.ts
│   │   ├── projectInfo.ts
│   │   ├── systemPrompt.ts
│   │   ├── history.ts
│   │   └── session.ts
│   └── types/
│       └── message.ts
└── .my-claude/
    └── sessions/
```

## Extending

### Adding a New Tool
1. Create `src/tools/NewTool.ts`
2. Implement `Tool` interface
3. Register in `registry.ts`

### Adding a New Command
1. Add to `commands` array in `commands.ts`
2. Implement `execute` function

### Adding Permission Rules
1. Add rule to `rules.ts`
2. Set appropriate `priority`

## Future Directions

- **MCP Integration**: Connect external tools
- **Multi-model**: Support GPT, Gemini, etc.
- **IDE Plugin**: VS Code integration
- **Voice**: Speech input/output
- **Images**: Screenshot analysis
