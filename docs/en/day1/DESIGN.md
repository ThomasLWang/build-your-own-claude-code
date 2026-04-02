# Day 1: Design Document - Minimal Chat Framework

> This document is for OpenClaw and other AI agents, containing precise technical specifications

## Task Overview

Create a minimal CLI program that implements basic conversation with LLM API.

### Goals
- Implement terminal input/output loop (REPL)
- Support multiple API providers (OpenAI-compatible, Anthropic, Kimi, Minimax)
- Maintain conversation history
- Support graceful exit

### Non-Goals (Not for Day 1)
- Tool Use
- Streaming output
- Permission system
- Configuration files

## Important: API Configuration

### For OpenClaw Agents

**When implementing this project, configure the API to match YOUR current model configuration.**

If you (OpenClaw) are running on:
- **OpenAI-compatible API**: Use `openai` provider with your base_url, api_key, model
- **Anthropic API**: Use `anthropic` provider
- **Kimi API**: Use `openai` provider with Kimi's base_url
- **Minimax API**: Use `openai` provider with Minimax's base_url

**Copy your own configuration** (base_url, api_key, model_name) into the project's config file.

## Project Structure

```
my-claude/
├── package.json
├── tsconfig.json
├── config.json               # API configuration
├── config.example.json       # Configuration example
├── src/
│   ├── index.ts              # Main entry
│   ├── api/
│   │   ├── client.ts         # Unified API client
│   │   ├── openai.ts         # OpenAI-compatible provider
│   │   └── anthropic.ts      # Anthropic provider
│   ├── cli/
│   │   └── repl.ts           # REPL interaction loop
│   └── types/
│       ├── message.ts        # Message types
│       └── config.ts         # Config types
└── .env.example              # Environment variable example
```

## Configuration

### config.example.json

```json
{
  "provider": "openai",
  "openai": {
    "baseUrl": "https://api.openai.com/v1",
    "apiKey": "sk-xxx",
    "model": "gpt-4o"
  },
  "anthropic": {
    "apiKey": "sk-ant-xxx",
    "model": "claude-sonnet-4-20250514"
  },
  "kimi": {
    "baseUrl": "https://api.moonshot.cn/v1",
    "apiKey": "sk-xxx",
    "model": "moonshot-v1-8k"
  },
  "minimax": {
    "baseUrl": "https://api.minimax.chat/v1",
    "apiKey": "xxx",
    "model": "abab6.5s-chat"
  }
}
```

### Environment Variables Alternative

```bash
# Provider selection
LLM_PROVIDER=openai  # openai | anthropic

# OpenAI-compatible settings
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_API_KEY=sk-xxx
OPENAI_MODEL=gpt-4o

# Anthropic settings (if using anthropic provider)
ANTHROPIC_API_KEY=sk-ant-xxx
ANTHROPIC_MODEL=claude-sonnet-4-20250514
```

## Type Definitions

### src/types/config.ts

```typescript
/**
 * API Provider type
 */
export type APIProvider = 'openai' | 'anthropic';

/**
 * OpenAI-compatible configuration
 * Works with: OpenAI, Kimi, Minimax, DeepSeek, etc.
 */
export interface OpenAIConfig {
  baseUrl: string;
  apiKey: string;
  model: string;
}

/**
 * Anthropic configuration
 */
export interface AnthropicConfig {
  apiKey: string;
  model: string;
  baseUrl?: string;  // Optional, for proxies
}

/**
 * Full configuration
 */
export interface Config {
  provider: APIProvider;
  openai?: OpenAIConfig;
  anthropic?: AnthropicConfig;
}

/**
 * Load configuration from file or environment
 */
export function loadConfig(): Config {
  // Try config.json first
  try {
    const configPath = path.join(process.cwd(), 'config.json');
    if (fs.existsSync(configPath)) {
      const config = JSON.parse(fs.readFileSync(configPath, 'utf-8'));
      return config;
    }
  } catch (e) {
    // Fall through to env vars
  }

  // Fall back to environment variables
  const provider = (process.env.LLM_PROVIDER || 'openai') as APIProvider;

  return {
    provider,
    openai: {
      baseUrl: process.env.OPENAI_BASE_URL || 'https://api.openai.com/v1',
      apiKey: process.env.OPENAI_API_KEY || '',
      model: process.env.OPENAI_MODEL || 'gpt-4o'
    },
    anthropic: {
      apiKey: process.env.ANTHROPIC_API_KEY || '',
      model: process.env.ANTHROPIC_MODEL || 'claude-sonnet-4-20250514'
    }
  };
}
```

### src/types/message.ts

```typescript
/**
 * Message role type
 */
export type MessageRole = 'user' | 'assistant' | 'system';

/**
 * Single message (unified format)
 */
export interface Message {
  role: MessageRole;
  content: string;
}

/**
 * Conversation history
 */
export type ConversationHistory = Message[];
```

## API Client Implementation

### src/api/openai.ts

```typescript
/**
 * OpenAI-compatible API Client
 *
 * Works with:
 * - OpenAI (api.openai.com)
 * - Kimi (api.moonshot.cn)
 * - Minimax (api.minimax.chat)
 * - DeepSeek (api.deepseek.com)
 * - Any OpenAI-compatible endpoint
 */

import type { Message, ConversationHistory } from '../types/message';
import type { OpenAIConfig } from '../types/config';

export class OpenAIClient {
  private config: OpenAIConfig;
  private conversationHistory: ConversationHistory = [];

  constructor(config: OpenAIConfig) {
    this.config = config;
  }

  async sendMessage(userMessage: string): Promise<string> {
    // Add user message to history
    this.conversationHistory.push({
      role: 'user',
      content: userMessage
    });

    // Call API
    const response = await fetch(`${this.config.baseUrl}/chat/completions`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${this.config.apiKey}`
      },
      body: JSON.stringify({
        model: this.config.model,
        messages: this.conversationHistory,
        max_tokens: 4096
      })
    });

    if (!response.ok) {
      const error = await response.text();
      throw new Error(`API error: ${response.status} - ${error}`);
    }

    const data = await response.json();
    const assistantMessage = data.choices[0].message.content;

    // Add assistant message to history
    this.conversationHistory.push({
      role: 'assistant',
      content: assistantMessage
    });

    return assistantMessage;
  }

  clearHistory(): void {
    this.conversationHistory = [];
  }
}
```

### src/api/anthropic.ts

```typescript
/**
 * Anthropic API Client
 */

import Anthropic from '@anthropic-ai/sdk';
import type { Message, ConversationHistory } from '../types/message';
import type { AnthropicConfig } from '../types/config';

export class AnthropicClient {
  private client: Anthropic;
  private model: string;
  private conversationHistory: ConversationHistory = [];

  constructor(config: AnthropicConfig) {
    this.client = new Anthropic({
      apiKey: config.apiKey,
      baseURL: config.baseUrl
    });
    this.model = config.model;
  }

  async sendMessage(userMessage: string): Promise<string> {
    // Add user message to history
    this.conversationHistory.push({
      role: 'user',
      content: userMessage
    });

    // Call API
    const response = await this.client.messages.create({
      model: this.model,
      max_tokens: 4096,
      messages: this.conversationHistory.map(msg => ({
        role: msg.role as 'user' | 'assistant',
        content: msg.content
      }))
    });

    // Extract text response
    const assistantMessage = response.content
      .filter((block): block is Anthropic.TextBlock => block.type === 'text')
      .map(block => block.text)
      .join('\n');

    // Add assistant message to history
    this.conversationHistory.push({
      role: 'assistant',
      content: assistantMessage
    });

    return assistantMessage;
  }

  clearHistory(): void {
    this.conversationHistory = [];
  }
}
```

### src/api/client.ts

```typescript
/**
 * Unified API Client
 *
 * Automatically selects the right provider based on configuration
 */

import { OpenAIClient } from './openai';
import { AnthropicClient } from './anthropic';
import { loadConfig, type Config } from '../types/config';

export interface LLMClient {
  sendMessage(userMessage: string): Promise<string>;
  clearHistory(): void;
}

/**
 * Create LLM client based on configuration
 */
export function createClient(config?: Config): LLMClient {
  const cfg = config || loadConfig();

  switch (cfg.provider) {
    case 'anthropic':
      if (!cfg.anthropic?.apiKey) {
        throw new Error('Anthropic API key not configured');
      }
      console.log(`Using Anthropic: ${cfg.anthropic.model}`);
      return new AnthropicClient(cfg.anthropic);

    case 'openai':
    default:
      if (!cfg.openai?.apiKey) {
        throw new Error('OpenAI API key not configured');
      }
      console.log(`Using OpenAI-compatible: ${cfg.openai.baseUrl} / ${cfg.openai.model}`);
      return new OpenAIClient(cfg.openai);
  }
}
```

### src/cli/repl.ts

```typescript
import * as readline from 'readline';
import { createClient, type LLMClient } from '../api/client';

/**
 * REPL (Read-Eval-Print Loop) Interaction Class
 */
export class REPL {
  private rl: readline.Interface;
  private client: LLMClient;
  private isRunning = false;

  private readonly EXIT_COMMANDS = ['exit', 'quit', '/exit', '/quit'];

  constructor() {
    this.client = createClient();
    this.rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout
    });
  }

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
        continue;
      }

      await this.handleInput(input);
    }
  }

  stop(): void {
    this.isRunning = false;
    console.log('\nGoodbye! 👋');
    this.rl.close();
  }

  private printWelcome(): void {
    console.log('═'.repeat(50));
    console.log('  My Claude - Your AI Assistant');
    console.log('  Type exit or quit to leave');
    console.log('═'.repeat(50));
    console.log('');
  }

  private prompt(promptText: string): Promise<string> {
    return new Promise((resolve) => {
      this.rl.question(promptText, (answer) => {
        resolve(answer);
      });
    });
  }

  private shouldExit(input: string): boolean {
    return this.EXIT_COMMANDS.includes(input.toLowerCase().trim());
  }

  private async handleInput(input: string): Promise<void> {
    try {
      process.stdout.write('Assistant: ');
      const response = await this.client.sendMessage(input);
      console.log(response);
      console.log('');
    } catch (error) {
      this.handleError(error);
    }
  }

  private handleError(error: unknown): void {
    if (error instanceof Error) {
      if (error.message.includes('API key') || error.message.includes('401')) {
        console.error('\n❌ Error: Invalid or missing API Key');
        console.error('Please check your config.json or environment variables');
      } else if (error.message.includes('rate limit') || error.message.includes('429')) {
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
import { loadConfig } from './types/config';

async function main(): Promise<void> {
  // Validate configuration
  try {
    const config = loadConfig();

    if (config.provider === 'openai' && !config.openai?.apiKey) {
      console.error('❌ Error: OpenAI API key not configured');
      console.error('Please set OPENAI_API_KEY or configure config.json');
      process.exit(1);
    }

    if (config.provider === 'anthropic' && !config.anthropic?.apiKey) {
      console.error('❌ Error: Anthropic API key not configured');
      console.error('Please set ANTHROPIC_API_KEY or configure config.json');
      process.exit(1);
    }
  } catch (error) {
    console.error('❌ Configuration error:', error);
    process.exit(1);
  }

  const repl = new REPL();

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

## OpenClaw: Configure Your Model

**IMPORTANT FOR OPENCLAW AGENTS:**

When you implement this project, create `config.json` with YOUR current model configuration:

1. Identify what API you're currently using (your base_url, api_key, model)
2. Create config.json with those exact settings
3. Set the correct provider type

Example - if you're running on Kimi:
```json
{
  "provider": "openai",
  "openai": {
    "baseUrl": "https://api.moonshot.cn/v1",
    "apiKey": "YOUR_KIMI_API_KEY",
    "model": "moonshot-v1-8k"
  }
}
```

Example - if you're running on OpenAI:
```json
{
  "provider": "openai",
  "openai": {
    "baseUrl": "https://api.openai.com/v1",
    "apiKey": "YOUR_OPENAI_API_KEY",
    "model": "gpt-4o"
  }
}
```

Example - if you're running on Anthropic:
```json
{
  "provider": "anthropic",
  "anthropic": {
    "apiKey": "YOUR_ANTHROPIC_API_KEY",
    "model": "claude-sonnet-4-20250514"
  }
}
```

## Acceptance Criteria

1. **Program starts with configured provider**
2. **Can chat using any supported API**
3. **Conversation has context**
4. **Graceful error handling for API issues**

## OpenClaw Execution Steps

1. **Create project directory**
   ```bash
   mkdir my-claude && cd my-claude
   bun init
   ```

2. **Install dependencies**
   ```bash
   bun add @anthropic-ai/sdk
   bun add -d typescript @types/bun
   ```

3. **Create directory structure**
   ```bash
   mkdir -p src/{api,cli,types}
   ```

4. **Create config.json with YOUR model settings**

5. **Write all source files**

6. **Test run**
   ```bash
   bun run src/index.ts
   ```
