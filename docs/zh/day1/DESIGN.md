# Day 1: 设计文档 - 最小对话框架

> 本文档供OpenClaw等AI agent阅读，包含精确的技术规格

## 📋 任务概述

创建一个最小化的CLI程序，实现与LLM API的基本对话功能。

### 目标
- 实现终端输入/输出循环（REPL）
- 支持多种API提供商（OpenAI兼容、Anthropic、Kimi、Minimax）
- 维护对话历史
- 支持优雅退出

### 非目标（Day 1不做）
- 工具调用（Tool Use）
- 流式输出
- 权限系统

## 🔑 重要：API配置

### 给OpenClaw Agent的说明

**在实现这个项目时，请将API配置为与你当前使用的模型配置相同。**

如果你（OpenClaw）运行在：
- **OpenAI兼容API**：使用 `openai` provider，配置你的 base_url, api_key, model
- **Anthropic API**：使用 `anthropic` provider
- **Kimi API**：使用 `openai` provider，配置 Kimi 的 base_url
- **Minimax API**：使用 `openai` provider，配置 Minimax 的 base_url

**把你自己的配置**（base_url, api_key, model_name）复制到项目的 config.json 文件中。

## 📁 项目结构

```
my-claude/
├── package.json
├── tsconfig.json
├── config.json               # API配置
├── config.example.json       # 配置示例
├── src/
│   ├── index.ts              # 主入口
│   ├── api/
│   │   ├── client.ts         # 统一API客户端
│   │   ├── openai.ts         # OpenAI兼容提供商
│   │   └── anthropic.ts      # Anthropic提供商
│   ├── cli/
│   │   └── repl.ts           # REPL交互循环
│   └── types/
│       ├── message.ts        # 消息类型
│       └── config.ts         # 配置类型
└── .env.example              # 环境变量示例
```

## 📦 配置说明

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

### 环境变量方式

```bash
# 提供商选择
LLM_PROVIDER=openai  # openai | anthropic

# OpenAI兼容设置
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_API_KEY=sk-xxx
OPENAI_MODEL=gpt-4o

# Anthropic设置（如果使用anthropic provider）
ANTHROPIC_API_KEY=sk-ant-xxx
ANTHROPIC_MODEL=claude-sonnet-4-20250514
```

## 📝 类型定义

### src/types/config.ts

```typescript
import * as fs from 'fs';
import * as path from 'path';

/**
 * API提供商类型
 */
export type APIProvider = 'openai' | 'anthropic';

/**
 * OpenAI兼容配置
 * 适用于：OpenAI, Kimi, Minimax, DeepSeek 等
 */
export interface OpenAIConfig {
  baseUrl: string;
  apiKey: string;
  model: string;
}

/**
 * Anthropic配置
 */
export interface AnthropicConfig {
  apiKey: string;
  model: string;
  baseUrl?: string;  // 可选，用于代理
}

/**
 * 完整配置
 */
export interface Config {
  provider: APIProvider;
  openai?: OpenAIConfig;
  anthropic?: AnthropicConfig;
}

/**
 * 从文件或环境变量加载配置
 */
export function loadConfig(): Config {
  // 首先尝试config.json
  try {
    const configPath = path.join(process.cwd(), 'config.json');
    if (fs.existsSync(configPath)) {
      const config = JSON.parse(fs.readFileSync(configPath, 'utf-8'));
      return config;
    }
  } catch (e) {
    // 继续使用环境变量
  }

  // 回退到环境变量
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
 * 消息角色类型
 */
export type MessageRole = 'user' | 'assistant' | 'system';

/**
 * 单条消息（统一格式）
 */
export interface Message {
  role: MessageRole;
  content: string;
}

/**
 * 对话历史
 */
export type ConversationHistory = Message[];
```

## 🔧 API客户端实现

### src/api/openai.ts

```typescript
/**
 * OpenAI兼容API客户端
 *
 * 适用于：
 * - OpenAI (api.openai.com)
 * - Kimi (api.moonshot.cn)
 * - Minimax (api.minimax.chat)
 * - DeepSeek (api.deepseek.com)
 * - 任何OpenAI兼容端点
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
    // 添加用户消息到历史
    this.conversationHistory.push({
      role: 'user',
      content: userMessage
    });

    // 调用API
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
      throw new Error(`API错误: ${response.status} - ${error}`);
    }

    const data = await response.json();
    const assistantMessage = data.choices[0].message.content;

    // 添加助手消息到历史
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
 * Anthropic API客户端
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
    // 添加用户消息到历史
    this.conversationHistory.push({
      role: 'user',
      content: userMessage
    });

    // 调用API
    const response = await this.client.messages.create({
      model: this.model,
      max_tokens: 4096,
      messages: this.conversationHistory.map(msg => ({
        role: msg.role as 'user' | 'assistant',
        content: msg.content
      }))
    });

    // 提取文本响应
    const assistantMessage = response.content
      .filter((block): block is Anthropic.TextBlock => block.type === 'text')
      .map(block => block.text)
      .join('\n');

    // 添加助手消息到历史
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
 * 统一API客户端
 *
 * 根据配置自动选择正确的提供商
 */

import { OpenAIClient } from './openai';
import { AnthropicClient } from './anthropic';
import { loadConfig, type Config } from '../types/config';

export interface LLMClient {
  sendMessage(userMessage: string): Promise<string>;
  clearHistory(): void;
}

/**
 * 根据配置创建LLM客户端
 */
export function createClient(config?: Config): LLMClient {
  const cfg = config || loadConfig();

  switch (cfg.provider) {
    case 'anthropic':
      if (!cfg.anthropic?.apiKey) {
        throw new Error('Anthropic API key未配置');
      }
      console.log(`使用Anthropic: ${cfg.anthropic.model}`);
      return new AnthropicClient(cfg.anthropic);

    case 'openai':
    default:
      if (!cfg.openai?.apiKey) {
        throw new Error('OpenAI API key未配置');
      }
      console.log(`使用OpenAI兼容: ${cfg.openai.baseUrl} / ${cfg.openai.model}`);
      return new OpenAIClient(cfg.openai);
  }
}
```

### src/cli/repl.ts

```typescript
import * as readline from 'readline';
import { createClient, type LLMClient } from '../api/client';

/**
 * REPL（Read-Eval-Print Loop）交互类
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
      const input = await this.prompt('你: ');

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
    console.log('\n再见！👋');
    this.rl.close();
  }

  private printWelcome(): void {
    console.log('═'.repeat(50));
    console.log('  My Claude - 你的AI助手');
    console.log('  输入 exit 或 quit 退出');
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
      process.stdout.write('助手: ');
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
        console.error('\n❌ 错误: API Key无效或未设置');
        console.error('请检查 config.json 或环境变量');
      } else if (error.message.includes('rate limit') || error.message.includes('429')) {
        console.error('\n❌ 错误: 请求太频繁，请稍后再试');
      } else {
        console.error(`\n❌ 错误: ${error.message}`);
      }
    } else {
      console.error('\n❌ 发生未知错误');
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
  // 验证配置
  try {
    const config = loadConfig();

    if (config.provider === 'openai' && !config.openai?.apiKey) {
      console.error('❌ 错误: OpenAI API key未配置');
      console.error('请设置 OPENAI_API_KEY 或配置 config.json');
      process.exit(1);
    }

    if (config.provider === 'anthropic' && !config.anthropic?.apiKey) {
      console.error('❌ 错误: Anthropic API key未配置');
      console.error('请设置 ANTHROPIC_API_KEY 或配置 config.json');
      process.exit(1);
    }
  } catch (error) {
    console.error('❌ 配置错误:', error);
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
    console.error('程序崩溃:', error);
    process.exit(1);
  }
}

main();
```

## 📦 依赖配置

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

## 🔑 OpenClaw: 配置你的模型

**OpenClaw Agent 重要说明：**

当你实现这个项目时，用你当前的模型配置创建 `config.json`：

1. 确认你当前使用的是什么API（你的 base_url, api_key, model）
2. 用这些完全相同的设置创建 config.json
3. 设置正确的 provider 类型

示例 - 如果你运行在 Kimi：
```json
{
  "provider": "openai",
  "openai": {
    "baseUrl": "https://api.moonshot.cn/v1",
    "apiKey": "你的KIMI_API_KEY",
    "model": "moonshot-v1-8k"
  }
}
```

示例 - 如果你运行在 OpenAI：
```json
{
  "provider": "openai",
  "openai": {
    "baseUrl": "https://api.openai.com/v1",
    "apiKey": "你的OPENAI_API_KEY",
    "model": "gpt-4o"
  }
}
```

示例 - 如果你运行在 Anthropic：
```json
{
  "provider": "anthropic",
  "anthropic": {
    "apiKey": "你的ANTHROPIC_API_KEY",
    "model": "claude-sonnet-4-20250514"
  }
}
```

## 🎯 验收标准

1. **程序能用配置的提供商启动**
2. **能用任何支持的API聊天**
3. **对话有上下文**
4. **优雅处理API错误**

## 📝 OpenClaw执行步骤

1. **创建项目目录**
   ```bash
   mkdir my-claude && cd my-claude
   bun init
   ```

2. **安装依赖**
   ```bash
   bun add @anthropic-ai/sdk
   bun add -d typescript @types/bun
   ```

3. **创建目录结构**
   ```bash
   mkdir -p src/{api,cli,types}
   ```

4. **用你的模型设置创建 config.json**

5. **编写所有源文件**

6. **测试运行**
   ```bash
   bun run src/index.ts
   ```
