# Day 5: Design Document - UX Polish

> Technical specifications for OpenClaw

## Task Overview

Implement UX improvements for better user experience.

### Goals
- Streaming output
- Terminal beautification (colors, icons)
- Command system
- Better error handling

## Project Structure (Final)

```
my-claude/
├── src/
│   ├── cli/
│   │   ├── repl.ts           # REPL main loop
│   │   ├── commands.ts       # Command system
│   │   ├── ui.ts             # UI beautification
│   │   └── types.ts          # Types
```

## UI Module

### src/cli/ui.ts

```typescript
// ANSI color codes
const colors = {
  reset: '\x1b[0m',
  red: '\x1b[31m',
  green: '\x1b[32m',
  yellow: '\x1b[33m',
  cyan: '\x1b[36m',
  gray: '\x1b[90m',
};

export function color(text: string, colorName: string): string {
  return `${colors[colorName]}${text}${colors.reset}`;
}

export const icons = {
  user: '👤',
  assistant: '🤖',
  file: '📄',
  folder: '📁',
  git: '🌿',
  success: '✓',
  error: '✗',
  warning: '⚠️',
  tool: '🔧',
};

export function printBanner(title: string): void {
  console.log('═'.repeat(60));
  console.log(`  ${icons.rocket} ${title}`);
  console.log('═'.repeat(60));
}

export function printCodeBlock(code: string): void {
  console.log(color('┌' + '─'.repeat(50), 'gray'));
  for (const line of code.split('\n')) {
    console.log(color('│ ', 'gray') + line);
  }
  console.log(color('└' + '─'.repeat(50), 'gray'));
}

export class Spinner {
  private frames = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];
  private interval: NodeJS.Timer | null = null;

  start(text: string): void {
    let i = 0;
    this.interval = setInterval(() => {
      process.stdout.write(`\r${this.frames[i++ % 10]} ${text}`);
    }, 80);
  }

  stop(): void {
    if (this.interval) {
      clearInterval(this.interval);
      process.stdout.write('\r' + ' '.repeat(50) + '\r');
    }
  }
}
```

## Command System

### src/cli/commands.ts

```typescript
export interface Command {
  name: string;
  aliases?: string[];
  description: string;
  execute: (args: string, context: CommandContext) => Promise<void>;
}

export const commands: Command[] = [
  {
    name: 'help',
    aliases: ['h', '?'],
    description: 'Show help',
    async execute(args, context) {
      printDivider();
      console.log('Available commands:');
      for (const cmd of commands) {
        console.log(`  /${cmd.name} - ${cmd.description}`);
      }
      printDivider();
    }
  },
  {
    name: 'clear',
    aliases: ['c'],
    description: 'Clear conversation',
    async execute(args, context) {
      context.clearHistory();
      console.clear();
    }
  },
  {
    name: 'exit',
    aliases: ['quit', 'q'],
    description: 'Exit program',
    async execute(args, context) {
      context.exit();
    }
  },
  // ... more commands
];

export async function executeCommand(input: string, context: CommandContext): Promise<boolean> {
  if (!input.startsWith('/')) return false;

  const [cmdName, ...args] = input.slice(1).split(' ');
  const command = commands.find(c => c.name === cmdName || c.aliases?.includes(cmdName));

  if (!command) {
    console.log(`Unknown command: /${cmdName}`);
    return true;
  }

  await command.execute(args.join(' '), context);
  return true;
}
```

## Streaming Output

### src/api/claude.ts (streaming update)

```typescript
async sendMessageStreaming(
  userMessage: string,
  onText: (text: string) => void
): Promise<string> {
  this.conversationHistory.add('user', userMessage);

  let fullResponse = '';

  const stream = this.client.messages.stream({
    model: this.MODEL,
    max_tokens: this.MAX_TOKENS,
    system: this.systemPrompt,
    tools: toolRegistry.getDefinitions(),
    messages: this.conversationHistory.getMessagesForAPI()
  });

  for await (const event of stream) {
    if (event.type === 'content_block_delta' && event.delta.type === 'text_delta') {
      const text = event.delta.text;
      fullResponse += text;
      onText(text);  // Display immediately
    }
  }

  // Handle tool calls if any
  const finalMessage = await stream.finalMessage();
  if (this.hasToolUse(finalMessage)) {
    // Execute tools and continue...
  }

  this.conversationHistory.add('assistant', fullResponse);
  return fullResponse;
}
```

## REPL Update

### src/cli/repl.ts

```typescript
async handleInput(input: string): Promise<void> {
  printAssistantPrefix();

  try {
    await this.claude.sendMessageStreaming(
      input,
      (text) => process.stdout.write(text),  // Stream to terminal
      (toolName) => console.log(color(`[${toolName}]`, 'magenta'))
    );
    console.log('\n');
  } catch (error) {
    this.handleError(error);
  }
}
```

## Acceptance Criteria

1. Streaming output works (text appears gradually)
2. Colors display correctly
3. Commands work (/help, /clear, /exit, /status)
4. Error messages are friendly

## OpenClaw Execution Steps

1. Create `src/cli/ui.ts` and `src/cli/commands.ts`
2. Update API client for streaming
3. Update REPL
4. Test with [TEST.md](./TEST.md)
