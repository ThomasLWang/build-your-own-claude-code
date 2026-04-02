# Day 2: Tool System

> Goal: Let AI not just "talk" but also "do" - read files, write files, execute commands

## What are we building today?

Giving Claude "hands" to:
1. **Read files**: See what's inside a file
2. **Write files**: Create or modify files
3. **Execute commands**: Run shell commands (like `ls`, `git status`)

Like this:
```
You: Show me what's in package.json
Claude: Let me read that file...
[Calls ReadFile tool]
Claude: This is a Node.js project named "my-app", with these dependencies...

You: Create a hello.txt file with "Hello World" inside
Claude: OK, creating the file
[Calls WriteFile tool]
Claude: File created!

You: Run ls to see the current directory
Claude: OK
[Calls Bash tool]
Claude: Current directory has: hello.txt, package.json...
```

## Concepts Explained (Plain English)

### What are "Tools"?

Tools are Claude's "hands".

Claude is smart, but it's just a "brain" - it can think and talk, but can't directly touch your computer.

Tools connect Claude's brain to your computer:
- **ReadFile tool**: Lets Claude "see" files
- **WriteFile tool**: Lets Claude "write" files
- **Bash tool**: Lets Claude "execute" commands

### How do Tools work?

```
┌─────────────────────────────────────────────────────────────┐
│  You: "Read config.js"                                      │
│       │                                                      │
│       ▼                                                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  CLI sends to Claude:                               │    │
│  │  "User wants to read config.js, you have ReadFile  │    │
│  │   tool available"                                   │    │
│  └─────────────────────────────────────────────────────┘    │
│       │                                                      │
│       ▼                                                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Claude thinks and decides:                         │    │
│  │  "I need to use ReadFile tool, parameter: config.js"│    │
│  │                                                      │    │
│  │  Returns special format:                            │    │
│  │  {                                                   │    │
│  │    "tool": "ReadFile",                              │    │
│  │    "input": { "path": "config.js" }                 │    │
│  │  }                                                   │    │
│  └─────────────────────────────────────────────────────┘    │
│       │                                                      │
│       ▼                                                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  CLI executes tool:                                 │    │
│  │  Actually reads config.js file                      │    │
│  │  Gets file content                                  │    │
│  └─────────────────────────────────────────────────────┘    │
│       │                                                      │
│       ▼                                                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  CLI sends result back to Claude:                   │    │
│  │  "ReadFile result: export default { ... }"          │    │
│  └─────────────────────────────────────────────────────┘    │
│       │                                                      │
│       ▼                                                      │
│  ┌─────────────────────────────────────────────────────┐    │
│  │  Claude processes and responds:                     │    │
│  │  "config.js is a configuration file that defines..." │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### Three Parts of a Tool

Every tool has three parts:

1. **name**: What the tool is called, e.g., "ReadFile"
2. **description**: What the tool does - Claude uses this to decide when to use it
3. **inputSchema**: What information the tool needs, e.g., file path

```typescript
{
  name: "ReadFile",
  description: "Read content of a file at the specified path",
  inputSchema: {
    type: "object",
    properties: {
      path: {
        type: "string",
        description: "Path to the file to read"
      }
    },
    required: ["path"]
  }
}
```

### How does Claude know what tools exist?

We send the tool list along with the message:

```
"Hey Claude, user asked this question...
By the way, you have these tools available:
1. ReadFile - read files
2. WriteFile - write files
3. Bash - execute commands
Use them if needed, or just answer directly."
```

## Three Tools to Implement Today

### Tool 1: ReadFile

**Purpose**: Read file content

**Parameters**:
- `path`: File path

**Returns**: Text content of the file

### Tool 2: WriteFile

**Purpose**: Create or overwrite file

**Parameters**:
- `path`: File path
- `content`: Content to write

**Returns**: Success/failure message

### Tool 3: Bash

**Purpose**: Execute shell command

**Parameters**:
- `command`: Command to execute

**Returns**: Command output

## Loop Changes

Day 1 loop:
```
User input → Send to Claude → Display response
```

Day 2 loop (with tool handling):
```
User input
    ↓
Send to Claude (with tool list)
    ↓
What did Claude respond?
    │
    ├─ Plain text → Display to user
    │
    └─ Tool call → Execute tool → Send result to Claude → Claude continues
                                                              ↓
                                                        May have more tool calls...
                                                              ↓
                                                        Finally display to user
```

## Important Note

Today we're **NOT implementing** permission checks!

This means Claude can execute any command, including dangerous ones (like `rm -rf`).

**Be careful during testing** - don't let Claude execute dangerous operations.

Permission system will be implemented in Day 3.

## After Today

You should see this effect:

```
You: What files are in the current directory?
Claude: Let me check...
[Executes Bash: ls -la]
Claude: Current directory has these files:
- package.json
- src/
- README.md
...

You: Read README.md
Claude: OK
[Executes ReadFile: README.md]
Claude: This is a project documentation file, content is...

You: Create a test.txt with today's date
Claude: OK, creating
[Executes WriteFile: test.txt]
Claude: File created with content "2024-01-15"
```

## Next Steps

- Read [DESIGN.md](./DESIGN.md) for technical specifications
- Read [TEST.md](./TEST.md) to verify your implementation

---

[← Day 1: Chat Framework](../day1/README.md) | [Day 3: Permission System →](../day3/README.md)
