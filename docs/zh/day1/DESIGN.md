# Day 1: 设计文档 - 最小对话框架

> 本文档供OpenClaw等AI agent阅读，包含精确的技术规格

## 📋 任务概述

创建一个最小化的CLI程序，实现与Claude API的基本对话功能。

### 目标
- 实现终端输入/输出循环（REPL）
- 集成Anthropic SDK进行API调用
- 维护对话历史
- 支持优雅退出

### 非目标（Day 1不做）
- 工具调用（Tool Use）
- 流式输出
- 权限系统
- 配置文件

## 📁 项目结构

```
my-claude/
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts              # 主入口
│   ├── api/
│   │   └── claude.ts         # Claude API 封装
│   ├── cli/
│   │   └── repl.ts           # REPL 交互循环
│   └── types/
│       └── message.ts        # 类型定义
└── .env.example              # 环境变量示例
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

## 📝 类型定义

### src/types/message.ts

```typescript
/**
 * 消息角色类型
 */
export type MessageRole = 'user' | 'assistant';

/**
 * 单条消息
 */
export interface Message {
  role: MessageRole;
  content: string;
}

/**
 * 对话历史
 */
export type ConversationHistory = Message[];

/**
 * Claude API 响应中的内容块
 */
export interface ContentBlock {
  type: 'text';
  text: string;
}

/**
 * Claude API 响应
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

## 🔧 核心模块实现

### src/api/claude.ts

```typescript
import Anthropic from '@anthropic-ai/sdk';
import type { Message, ConversationHistory } from '../types/message';

/**
 * Claude API 客户端类
 *
 * 职责：
 * - 管理API连接
 * - 发送消息并获取响应
 * - 维护对话历史
 */
export class ClaudeClient {
  private client: Anthropic;
  private conversationHistory: ConversationHistory = [];

  // 配置常量
  private readonly MODEL = 'claude-sonnet-4-20250514';
  private readonly MAX_TOKENS = 4096;

  constructor() {
    // SDK会自动从环境变量ANTHROPIC_API_KEY读取
    this.client = new Anthropic();
  }

  /**
   * 发送用户消息并获取Claude的回复
   *
   * @param userMessage - 用户输入的消息文本
   * @returns Claude的回复文本
   */
  async sendMessage(userMessage: string): Promise<string> {
    // 1. 将用户消息添加到历史
    this.conversationHistory.push({
      role: 'user',
      content: userMessage
    });

    // 2. 调用API
    const response = await this.client.messages.create({
      model: this.MODEL,
      max_tokens: this.MAX_TOKENS,
      messages: this.conversationHistory
    });

    // 3. 提取文本响应
    const assistantMessage = this.extractTextContent(response);

    // 4. 将助手消息添加到历史
    this.conversationHistory.push({
      role: 'assistant',
      content: assistantMessage
    });

    return assistantMessage;
  }

  /**
   * 从API响应中提取文本内容
   */
  private extractTextContent(response: Anthropic.Message): string {
    const textBlocks = response.content.filter(
      (block): block is Anthropic.TextBlock => block.type === 'text'
    );
    return textBlocks.map(block => block.text).join('\n');
  }

  /**
   * 获取当前对话历史
   */
  getHistory(): ConversationHistory {
    return [...this.conversationHistory];
  }

  /**
   * 清空对话历史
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
 * REPL（Read-Eval-Print Loop）交互类
 *
 * 职责：
 * - 处理终端输入/输出
 * - 管理用户会话
 * - 处理特殊命令
 */
export class REPL {
  private rl: readline.Interface;
  private claude: ClaudeClient;
  private isRunning = false;

  // 退出命令
  private readonly EXIT_COMMANDS = ['exit', 'quit', '/exit', '/quit'];

  constructor() {
    this.claude = new ClaudeClient();
    this.rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout
    });
  }

  /**
   * 启动REPL循环
   */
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
        continue; // 忽略空输入
      }

      await this.handleInput(input);
    }
  }

  /**
   * 停止REPL
   */
  stop(): void {
    this.isRunning = false;
    console.log('\n再见！👋');
    this.rl.close();
  }

  /**
   * 显示欢迎信息
   */
  private printWelcome(): void {
    console.log('═'.repeat(50));
    console.log('  My Claude - 你的AI助手');
    console.log('  输入 exit 或 quit 退出');
    console.log('═'.repeat(50));
    console.log('');
  }

  /**
   * 获取用户输入
   */
  private prompt(promptText: string): Promise<string> {
    return new Promise((resolve) => {
      this.rl.question(promptText, (answer) => {
        resolve(answer);
      });
    });
  }

  /**
   * 检查是否应该退出
   */
  private shouldExit(input: string): boolean {
    return this.EXIT_COMMANDS.includes(input.toLowerCase().trim());
  }

  /**
   * 处理用户输入
   */
  private async handleInput(input: string): Promise<void> {
    try {
      // 显示"思考中"提示
      process.stdout.write('Claude: ');

      const response = await this.claude.sendMessage(input);

      // 覆盖"思考中"并显示实际响应
      console.log(response);
      console.log(''); // 空行分隔
    } catch (error) {
      this.handleError(error);
    }
  }

  /**
   * 处理错误
   */
  private handleError(error: unknown): void {
    if (error instanceof Error) {
      if (error.message.includes('API key')) {
        console.error('\n❌ 错误: API Key无效或未设置');
        console.error('请设置环境变量: export ANTHROPIC_API_KEY="your-key"');
      } else if (error.message.includes('rate limit')) {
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

/**
 * 主入口函数
 */
async function main(): Promise<void> {
  // 检查API Key
  if (!process.env.ANTHROPIC_API_KEY) {
    console.error('❌ 错误: 请设置 ANTHROPIC_API_KEY 环境变量');
    console.error('示例: export ANTHROPIC_API_KEY="sk-ant-..."');
    process.exit(1);
  }

  const repl = new REPL();

  // 处理Ctrl+C
  process.on('SIGINT', () => {
    repl.stop();
    process.exit(0);
  });

  try {
    await repl.start();
  } catch (error) {
    console.error('程序异常退出:', error);
    process.exit(1);
  }
}

main();
```

### .env.example

```bash
# Anthropic API Key
# 从 https://console.anthropic.com/ 获取
ANTHROPIC_API_KEY=sk-ant-api03-xxxxx
```

## 🔄 数据流图

```
┌─────────────────────────────────────────────────────────────────┐
│                         REPL.start()                            │
│                              │                                  │
│                              ▼                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    主循环 (while)                         │  │
│  │                          │                                │  │
│  │    ┌─────────────────────▼─────────────────────┐         │  │
│  │    │            prompt("你: ")                  │         │  │
│  │    │         等待用户输入                       │         │  │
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
│  │                    │    打印响应到终端        │           │  │
│  │                    └────────────┬────────────┘           │  │
│  │                                 │                         │  │
│  │                                 └──── 继续循环 ────────→  │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## ⚠️ 错误处理

### 需要处理的错误类型

| 错误类型 | 原因 | 处理方式 |
|---------|------|---------|
| API Key无效 | 未设置或过期 | 提示用户设置环境变量 |
| 网络错误 | 无法连接API | 提示检查网络 |
| 速率限制 | 请求过于频繁 | 提示稍后重试 |
| 模型错误 | 输入内容问题 | 显示错误信息 |

### 错误恢复

- 单次请求错误不应该终止程序
- 显示友好的错误信息
- 允许用户继续输入

## 🎯 验收标准

完成Day 1后，必须满足以下条件：

1. **程序能正常启动**
   - 运行 `bun run src/index.ts` 无报错
   - 显示欢迎信息

2. **能发送消息并收到回复**
   - 输入任意文字
   - 收到Claude的回复

3. **对话有上下文**
   - 第一句："我叫小明"
   - 第二句："我叫什么？"
   - Claude应该回答"小明"

4. **能正常退出**
   - 输入 `exit` 或 `quit` 退出
   - 按 Ctrl+C 也能退出

5. **错误处理正常**
   - 不设置API Key时，显示友好提示
   - 网络错误不会崩溃

## 📝 OpenClaw执行步骤

1. **创建项目目录**
   ```bash
   mkdir my-claude && cd my-claude
   ```

2. **初始化项目**
   ```bash
   bun init
   ```

3. **安装依赖**
   ```bash
   bun add @anthropic-ai/sdk
   bun add -d typescript @types/bun
   ```

4. **创建目录结构**
   ```bash
   mkdir -p src/{api,cli,types}
   ```

5. **按照上述规格编写代码**
   - 先写类型定义
   - 再写API客户端
   - 然后写REPL
   - 最后写入口文件

6. **测试运行**
   ```bash
   export ANTHROPIC_API_KEY="your-key"
   bun run src/index.ts
   ```

7. **验证功能**
   - 参考 [TEST.md](./TEST.md) 进行测试
