# Day 3: Permission System

> Goal: Keep AI safe - dangerous operations require your permission

## What are we building today?

Adding "safety belts" to Claude:
1. **Identify dangerous operations**: Know which operations are risky
2. **Ask for confirmation**: Ask you before executing dangerous operations
3. **Remember permissions**: Allowed operations don't ask again

Like this:
```
You: Delete test.txt
Claude: I need to execute: rm test.txt

⚠️ This is a file deletion operation, needs your confirmation
[Allow] [Deny] [Allow all similar operations]

You: [Allow]
Claude: File deleted

You: Run npm install
Claude: OK, installing dependencies...
(Safe operation, no confirmation needed)
```

## Concepts Explained (Plain English)

### Why do we need permissions?

Imagine Claude is a new employee you just hired.

They're capable, but you just met them, so you can't let them:
- Delete your files at will
- Modify system settings
- Send network requests anywhere

You need an "approval process" - important operations need your approval.

### What operations are dangerous?

We categorize operations into three types:

| Category | Examples | Handling |
|----------|----------|----------|
| **Safe** | ls, pwd, cat, read files | Execute directly |
| **Needs Confirmation** | rm, write files, npm install | Ask user |
| **Forbidden** | rm -rf /, modify system files | Deny directly |

### Permission Check Flow

```
Claude wants to perform an operation
       │
       ▼
┌─────────────────────────────────┐
│    What type is this operation?  │
└─────────────────────────────────┘
       │
       ├─── Safe operation ─────────→ Execute directly
       │
       ├─── Needs confirmation ─────→ Ask user
       │                              │
       │                    ┌─────────┴─────────┐
       │                    │                   │
       │                 [Allow]             [Deny]
       │                    │                   │
       │                    ▼                   ▼
       │               Execute           Tell Claude denied
       │
       └─── Forbidden ──────────────→ Deny directly, don't ask
```

## Three-Layer Defense

### Layer 1: Quick Rule Matching

Use simple pattern matching for quick decisions:
```
Command: "ls -la"
  ↓
Matches rule "ls *"
  ↓
Action: allow → Execute directly
```

### Layer 2: Keyword Detection

If no rule matches, check for dangerous keywords:
```
Command: "some-script --delete"
  ↓
Contains keyword "delete"
  ↓
Mark as needs confirmation
```

### Layer 3: Hardcoded Forbidden

Operations that are never allowed:
```typescript
const FORBIDDEN_PATTERNS = [
  /rm\s+-rf\s+\/(?!\w)/,     // rm -rf /
  /dd\s+if=.*of=\/dev/,      // Overwrite disk
  /mkfs\./,                   // Format filesystem
];
```

## Permission Levels

| Level | Meaning | User Experience |
|-------|---------|-----------------|
| `allow` | Allow directly | Silent execution |
| `ask` | Need confirmation | Show prompt |
| `deny` | Forbid directly | Show error |

## After Today

You should see this effect:

```
You: Delete all txt files in temp directory
Claude: I need to execute this command:
rm temp/*.txt

⚠️ Permission Request
Operation: Delete files
Command: rm temp/*.txt
[Allow] [Deny] [Allow all rm commands]

> Allow all rm commands

Claude: OK, deleted. From now on rm commands won't ask again.
```

## Next Steps

- Read [DESIGN.md](./DESIGN.md) for technical specifications
- Read [TEST.md](./TEST.md) to verify your implementation

---

[← Day 2: Tool System](../day2/README.md) | [Day 4: Context System →](../day4/README.md)
