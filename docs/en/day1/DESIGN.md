# Day 1: Design Document - Minimal Chat Framework

> This document is for OpenClaw and other AI agents, containing precise technical specifications

## Task Overview

Create a minimal CLI program that implements basic conversation with Claude API.

### Goals
- Implement terminal input/output loop (REPL)
- Integrate Anthropic SDK for API calls
- Maintain conversation history
- Support graceful exit

### Non-Goals (Not for Day 1)
- Tool Use
- Streaming output
- Permission system
- Configuration files

## Project Structure

```
my-claude/
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts              # Main entry
│   ├── api/
│   │   └── claude.ts         # Claude API wrapper
│   ├── cli/
│   │   └── repl.ts           # REPL interaction loop
│   └── types/
│       └── message.ts        # Type definitions
└── .env.example              # Environment variable example
```

## Dependencies

### package.json

```json
{
  "name": "my-claude",
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "start": "bun run src/index.ts",
    "dev": "bun --watch run src/index.ts"
  },
  "dependencies": {
    "@anthropic-ai/sdk": "^0.32.0"
  },
  "devDependencies": {
    "@types/bun": "latest",
    "typescript": "^5.0.0"
  }
}
```

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true
  },
  "include": ["src/**/*"]
}
```

## Type Definitions

### src/types/message.ts

```typescript
/**
 * Message role type
 */
export type MessageRole = 'user' | 'assistant';

/**
 * Single message
 */
export interface Message {
  role: MessageRole;
  content: string;
}

/**
 * Conversation history
 */
export type ConversationHistory = Message[];

/**
 * Content block in Claude API response
 */
export interface ContentBlock {
  type: 'text';
  text: string;
}

/**
 * Claude API response
 */
export interface ClaudeResponse {
  id: string;
  type: 'message';
  role: 'assistant';
  content: ContentBlock[];
  model: string;
  stop_reason: string | null;
  usage: {
    input_tokens: number;
    output_tokens: number;
  };
}
```

## Core Module Implementation

### src/api/claude.ts

```typescript
import Anthropic from '@anthropic-ai/sdk';
import type { Message, ConversationHistory } from '../types/message';

/**
 * Claude API Client Class
 *
 * Responsibilities:
 * - Manage API connection
 * - Send messages and get responses
 * - Maintain conversation history
 */
export class ClaudeClient {
  private client: Anthropic;
  private conversationHistory: ConversationHistory = [];

  // Configuration constants
  private readonly MODEL = 'claude-sonnet-4-20250514';
  private readonly MAX_TOKENS = 4096;

  constructor() {
    // SDK automatically reads from ANTHROPIC_API_KEY env var
    this.client = new Anthropic();
  }

  /**
   * Send user message and get Claude's response
   *
   * @param userMessage - User input text
   * @returns Claude's response text
   */
  async sendMessage(userMessage: string): Promise<string> {
    // 1. Add user message to history
    this.conversationHistory.push({
      role: 'user',
      content: userMessage
    });

    // 2. Call API
    const response = await this.client.messages.create({
      model: this.MODEL,
      max_tokens: this.MAX_TOKENS,
      messages: this.conversationHistory
    });

    // 3. Extract text response
    const assistantMessage = this.extractTextContent(response);

    // 4. Add assistant message to history
    this.conversationHistory.push({
      role: 'assistant',
      content: assistantMessage
    });

    return assistantMessage;
  }

  /**
   * Extract text content from API response
   */
  private extractTextContent(response: Anthropic.Message): string {
    const textBlocks = response.content.filter(
      (block): block is Anthropic.TextBlock => block.type === 'text'
    );
    return textBlocks.map(block => block.text).join('\n');
  }

  /**
   * Get current conversation history
   */
  getHistory(): ConversationHistory {
    return [...this.conversationHistory];
  }

  /**
   * Clear conversation history
   */
  clearHistory(): void {
    this.conversationHistory = [];
  }
}
```

### src/cli/repl.ts

```typescript
import * as readline from 'readline';
import { ClaudeClient } from '../api/claude';

/**
 * REPL (Read-Eval-Print Loop) Interaction Class
 *
 * Responsibilities:
 * - Handle terminal I/O
 * - Manage user session
 * - Handle special commands
 */
export class REPL {
  private rl: readline.Interface;
  private claude: ClaudeClient;
  private isRunning = false;

  // Exit commands
  private readonly EXIT_COMMANDS = ['exit', 'quit', '/exit', '/quit'];

  constructor() {
    this.claude = new ClaudeClient();
    this.rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout
    });
  }

  /**
   * Start REPL loop
   */
  async start(): Promise<void> {
    this.isRunning = true;
    this.printWelcome();

    while (this.isRunning) {
      const input = await this.prompt('You: ');

      if (this.shouldExit(input)) {
        this.stop();
        break;
      }

      if (!input.trim()) {
        continue; // Ignore empty input
      }

      await this.handleInput(input);
    }
  }

  /**
   * Stop REPL
   */
  stop(): void {
    this.isRunning = false;
    console.log('\nGoodbye! 👋');
    this.rl.close();
  }

  /**
   * Display welcome message
   */
  private printWelcome(): void {
    console.log('═'.repeat(50));
    console.log('  My Claude - Your AI Assistant');
    console.log('  Type exit or quit to leave');
    console.log('═'.repeat(50));
    console.log('');
  }

  /**
   * Get user input
   */
  private prompt(promptText: string): Promise<string> {
    return new Promise((resolve) => {
      this.rl.question(promptText, (answer) => {
        resolve(answer);
      });
    });
  }

  /**
   * Check if should exit
   */
  private shouldExit(input: string): boolean {
    return this.EXIT_COMMANDS.includes(input.toLowerCase().trim());
  }

  /**
   * Handle user input
   */
  private async handleInput(input: string): Promise<void> {
    try {
      process.stdout.write('Claude: ');

      const response = await this.claude.sendMessage(input);

      console.log(response);
      console.log(''); // Empty line separator
    } catch (error) {
      this.handleError(error);
    }
  }

  /**
   * Handle errors
   */
  private handleError(error: unknown): void {
    if (error instanceof Error) {
      if (error.message.includes('API key')) {
        console.error('\n❌ Error: Invalid or missing API Key');
        console.error('Please set: export ANTHROPIC_API_KEY="your-key"');
      } else if (error.message.includes('rate limit')) {
        console.error('\n❌ Error: Rate limited, please try again later');
      } else {
        console.error(`\n❌ Error: ${error.message}`);
      }
    } else {
      console.error('\n❌ Unknown error occurred');
    }
    console.log('');
  }
}
```

### src/index.ts

```typescript
import { REPL } from './cli/repl';

/**
 * Main entry function
 */
async function main(): Promise<void> {
  // Check API Key
  if (!process.env.ANTHROPIC_API_KEY) {
    console.error('❌ Error: Please set ANTHROPIC_API_KEY environment variable');
    console.error('Example: export ANTHROPIC_API_KEY="sk-ant-..."');
    process.exit(1);
  }

  const repl = new REPL();

  // Handle Ctrl+C
  process.on('SIGINT', () => {
    repl.stop();
    process.exit(0);
  });

  try {
    await repl.start();
  } catch (error) {
    console.error('Program crashed:', error);
    process.exit(1);
  }
}

main();
```

### .env.example

```bash
# Anthropic API Key
# Get it from https://console.anthropic.com/
ANTHROPIC_API_KEY=sk-ant-api03-xxxxx
```

## Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         REPL.start()                            │
│                              │                                  │
│                              ▼                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    Main Loop (while)                      │  │
│  │                          │                                │  │
│  │    ┌─────────────────────▼─────────────────────┐         │  │
│  │    │            prompt("You: ")                 │         │  │
│  │    │         Wait for user input                │         │  │
│  │    └─────────────────────┬─────────────────────┘         │  │
│  │                          │                                │  │
│  │                          ▼                                │  │
│  │    ┌─────────────────────────────────────────┐           │  │
│  │    │        shouldExit(input)?               │           │  │
│  │    └────────────┬──────────────┬─────────────┘           │  │
│  │                 │ yes          │ no                       │  │
│  │                 ▼              ▼                          │  │
│  │           ┌─────────┐   ┌──────────────────┐             │  │
│  │           │  stop() │   │  handleInput()   │             │  │
│  │           └─────────┘   └────────┬─────────┘             │  │
│  │                                  │                        │  │
│  │                                  ▼                        │  │
│  │                    ┌─────────────────────────┐           │  │
│  │                    │ claude.sendMessage()    │           │  │
│  │                    └────────────┬────────────┘           │  │
│  │                                 │                         │  │
│  │                                 ▼                         │  │
│  │                    ┌─────────────────────────┐           │  │
│  │                    │    Print response        │           │  │
│  │                    └────────────┬────────────┘           │  │
│  │                                 │                         │  │
│  │                                 └──── Continue loop ────→ │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## Error Handling

### Error Types to Handle

| Error Type | Cause | Handling |
|------------|-------|----------|
| Invalid API Key | Not set or expired | Prompt user to set env var |
| Network Error | Can't connect to API | Prompt to check network |
| Rate Limit | Too many requests | Prompt to try later |
| Model Error | Input content issue | Show error message |

### Error Recovery

- Single request errors should not terminate the program
- Show friendly error messages
- Allow user to continue inputting

## Acceptance Criteria

After completing Day 1, must satisfy:

1. **Program starts normally**
   - Run `bun run src/index.ts` without errors
   - Shows welcome message

2. **Can send messages and receive responses**
   - Input any text
   - Receive Claude's response

3. **Conversation has context**
   - First: "My name is John"
   - Second: "What's my name?"
   - Claude should answer "John"

4. **Can exit normally**
   - Type `exit` or `quit` to exit
   - Ctrl+C also exits

5. **Error handling works**
   - Without API Key, shows friendly prompt
   - Network errors don't crash

## OpenClaw Execution Steps

1. **Create project directory**
   ```bash
   mkdir my-claude && cd my-claude
   ```

2. **Initialize project**
   ```bash
   bun init
   ```

3. **Install dependencies**
   ```bash
   bun add @anthropic-ai/sdk
   bun add -d typescript @types/bun
   ```

4. **Create directory structure**
   ```bash
   mkdir -p src/{api,cli,types}
   ```

5. **Write code according to specs above**
   - Write type definitions first
   - Then API client
   - Then REPL
   - Finally entry file

6. **Test run**
   ```bash
   export ANTHROPIC_API_KEY="your-key"
   bun run src/index.ts
   ```

7. **Verify functionality**
   - Refer to [TEST.md](./TEST.md)
