# Day 1: Minimal Chat Framework

> Goal: Create a program that can chat with Claude in the terminal

## What are we building today?

A basic CLI program that can:
1. Receive text input from the terminal
2. Send it to Claude API
3. Display Claude's response

Like this:
```
$ my-claude
You: Hello!
Claude: Hello! How can I help you today?
You: What's 1+1?
Claude: 1+1 equals 2.
```

## Concepts Explained (Plain English)

### What is an API?

Imagine going to a restaurant:
- **You**: The customer
- **Waiter**: The API
- **Kitchen**: Claude's brain

You don't need to enter the kitchen. Just tell the waiter what you want, and they'll bring you the food.

An API is like this "waiter" - it receives your request, passes it to Claude, and returns the result.

### What is a CLI?

CLI = Command Line Interface

It's that black window where you type commands. We're building a program that runs in this window.

### How does conversation work?

```
┌─────────────────────────────────────────────────────────────┐
│  Your Computer                     Anthropic's Server       │
│                                                              │
│  ┌──────────┐                      ┌──────────────┐         │
│  │Your App  │ ──── HTTP Request ──→│  Claude API  │         │
│  │          │                      │              │         │
│  │          │ ←─── HTTP Response ──│  (Claude)    │         │
│  └──────────┘                      └──────────────┘         │
│                                                              │
│  Request:                          Response:                 │
│  {                                 {                         │
│    "model": "claude-xxx",            "content": [            │
│    "messages": [                       {                     │
│      {"role": "user",                    "type": "text",     │
│       "content": "Hello"}                "text": "Hello!"    │
│    ]                                   }                     │
│  }                                   ]                       │
│                                    }                         │
└─────────────────────────────────────────────────────────────┘
```

### Message Format

Claude uses "messages" for conversation. Each message has:
- **role**: Who said it? "user" (you) or "assistant" (Claude)
- **content**: What was said?

Conversation history is a list of messages:
```
[
  { role: "user", content: "Hello" },
  { role: "assistant", content: "Hello! How can I help?" },
  { role: "user", content: "What's the weather?" },
  { role: "assistant", content: "Sorry, I can't access real-time weather..." }
]
```

## What do we need?

### Tech Stack

| Component | Choice | Why |
|-----------|--------|-----|
| Runtime | Bun | Faster than Node.js, built-in TypeScript |
| Language | TypeScript | Type safety, easier for OpenClaw to understand |
| API Client | @anthropic-ai/sdk | Official SDK, most stable |
| Input | readline | Built into Node.js, simple enough |

### Project Structure

```
my-claude/
├── package.json          # Project config
├── tsconfig.json         # TypeScript config
├── src/
│   ├── index.ts         # Entry point
│   ├── api/
│   │   └── claude.ts    # Claude API calls
│   └── cli/
│       └── repl.ts      # Command line interaction
└── .env                  # Environment variables (API Key)
```

## Core Logic

### Main Loop

```
Program starts
    ↓
┌─→ Wait for user input
│       ↓
│   What did user type?
│       ↓
│   Is it "exit" or "quit"? ─── Yes ───→ Exit program
│       ↓ No
│   Add user input to conversation history
│       ↓
│   Call Claude API
│       ↓
│   Add Claude's response to history
│       ↓
│   Display Claude's response
│       ↓
└───────┘
```

## After Today

You should have a working program:

```bash
# Install dependencies
cd my-claude
bun install

# Set API Key
export ANTHROPIC_API_KEY="your-key-here"

# Run
bun run src/index.ts
```

Then you can chat with Claude!

## Next Steps

- Read [DESIGN.md](./DESIGN.md) for technical specifications
- Read [TEST.md](./TEST.md) to verify your implementation

Ready? Let OpenClaw start coding!

---

[← Back to Overview](../../README.md) | [Day 2: Tool System →](../day2/README.md)
