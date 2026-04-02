# Day 5: 设计文档 - 交互优化

> 本文档供OpenClaw等AI agent阅读，包含精确的技术规格

## 📋 任务概述

实现交互优化，提升用户体验。

### 目标
- 实现流式输出
- 实现终端美化（颜色、图标）
- 实现命令系统
- 完善错误处理

### 非目标（Day 5不做）
- 复杂的TUI组件（如Ink）
- 自定义主题
- 国际化
- 插件系统

## 📁 项目结构（最终结构）

```
my-claude/
├── package.json
├── tsconfig.json
├── src/
│   ├── index.ts              # 入口
│   ├── api/
│   │   └── claude.ts         # Claude API（支持流式）
│   ├── cli/
│   │   ├── repl.ts           # REPL主循环
│   │   ├── commands.ts       # 命令系统
│   │   └── ui.ts             # 界面美化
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

## 📝 类型定义

### src/cli/types.ts

```typescript
/**
 * 命令定义
 */
export interface Command {
  /** 命令名称（不含/） */
  name: string;
  /** 命令别名 */
  aliases?: string[];
  /** 描述 */
  description: string;
  /** 执行函数 */
  execute: (args: string, context: CommandContext) => Promise<void>;
}

/**
 * 命令执行上下文
 */
export interface CommandContext {
  /** 清空对话历史 */
  clearHistory: () => void;
  /** 获取对话历史 */
  getHistory: () => Array<{ role: string; content: string }>;
  /** 退出程序 */
  exit: () => void;
  /** 打印输出 */
  print: (text: string) => void;
  /** 获取项目信息 */
  getProjectInfo: () => Promise<any>;
}

/**
 * 颜色名称
 */
export type ColorName =
  | 'reset'
  | 'red'
  | 'green'
  | 'yellow'
  | 'blue'
  | 'magenta'
  | 'cyan'
  | 'white'
  | 'gray';
```

## 🔧 界面美化

### src/cli/ui.ts

```typescript
/**
 * ANSI颜色代码
 */
const colors: Record<string, string> = {
  reset: '\x1b[0m',
  bold: '\x1b[1m',
  dim: '\x1b[2m',

  // 前景色
  red: '\x1b[31m',
  green: '\x1b[32m',
  yellow: '\x1b[33m',
  blue: '\x1b[34m',
  magenta: '\x1b[35m',
  cyan: '\x1b[36m',
  white: '\x1b[37m',
  gray: '\x1b[90m',

  // 背景色
  bgRed: '\x1b[41m',
  bgGreen: '\x1b[42m',
  bgYellow: '\x1b[43m'
};

/**
 * 添加颜色
 */
export function color(text: string, colorName: string): string {
  const colorCode = colors[colorName];
  if (!colorCode) return text;
  return `${colorCode}${text}${colors.reset}`;
}

/**
 * 粗体
 */
export function bold(text: string): string {
  return `${colors.bold}${text}${colors.reset}`;
}

/**
 * 暗淡
 */
export function dim(text: string): string {
  return `${colors.dim}${text}${colors.reset}`;
}

/**
 * 图标
 */
export const icons = {
  user: '👤',
  assistant: '🤖',
  file: '📄',
  folder: '📁',
  git: '🌿',
  success: '✓',
  error: '✗',
  warning: '⚠️',
  info: 'ℹ️',
  tool: '🔧',
  thinking: '💭',
  rocket: '🚀'
};

/**
 * 打印带颜色的用户输入提示
 */
export function printUserPrompt(): void {
  process.stdout.write(color('你: ', 'green'));
}

/**
 * 打印Claude回复前缀
 */
export function printAssistantPrefix(): void {
  process.stdout.write(color('Claude: ', 'cyan'));
}

/**
 * 打印分隔线
 */
export function printDivider(char: string = '═', width: number = 60): void {
  console.log(color(char.repeat(width), 'gray'));
}

/**
 * 打印标题横幅
 */
export function printBanner(
  title: string,
  subtitle?: string
): void {
  printDivider();
  console.log(color(`  ${icons.rocket} ${bold(title)}`, 'cyan'));
  if (subtitle) {
    console.log(color(`  ${subtitle}`, 'gray'));
  }
  printDivider();
  console.log('');
}

/**
 * 打印项目信息栏
 */
export function printProjectBar(info: {
  name?: string;
  type?: string;
  branch?: string;
  changes?: number;
}): void {
  const parts: string[] = [];

  if (info.name) {
    parts.push(`${icons.folder} ${info.name}`);
  }
  if (info.type) {
    parts.push(`(${info.type})`);
  }
  if (info.branch) {
    parts.push(`${icons.git} ${info.branch}`);
  }
  if (info.changes) {
    parts.push(`| 📝 ${info.changes}个改动`);
  }

  if (parts.length > 0) {
    console.log(color(`  ${parts.join(' ')}`, 'gray'));
  }
}

/**
 * 打印成功消息
 */
export function printSuccess(message: string): void {
  console.log(color(`${icons.success} ${message}`, 'green'));
}

/**
 * 打印错误消息
 */
export function printError(message: string): void {
  console.log(color(`${icons.error} ${message}`, 'red'));
}

/**
 * 打印警告消息
 */
export function printWarning(message: string): void {
  console.log(color(`${icons.warning} ${message}`, 'yellow'));
}

/**
 * 打印信息消息
 */
export function printInfo(message: string): void {
  console.log(color(`${icons.info} ${message}`, 'blue'));
}

/**
 * 打印代码块
 */
export function printCodeBlock(code: string, language?: string): void {
  console.log(color('┌' + '─'.repeat(50), 'gray'));

  const lines = code.split('\n');
  for (const line of lines) {
    console.log(color('│ ', 'gray') + line);
  }

  console.log(color('└' + '─'.repeat(50), 'gray'));
}

/**
 * 打印工具执行信息
 */
export function printToolExecution(toolName: string, params?: string): void {
  const text = params
    ? `${icons.tool} 执行工具: ${toolName} (${params})`
    : `${icons.tool} 执行工具: ${toolName}`;
  console.log(color(text, 'magenta'));
}

/**
 * 思考中的spinner
 */
export class Spinner {
  private frames = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];
  private current = 0;
  private interval: NodeJS.Timer | null = null;
  private text: string;

  constructor(text: string = '思考中') {
    this.text = text;
  }

  start(): void {
    this.interval = setInterval(() => {
      process.stdout.write(
        `\r${color(this.frames[this.current], 'cyan')} ${this.text}`
      );
      this.current = (this.current + 1) % this.frames.length;
    }, 80);
  }

  stop(): void {
    if (this.interval) {
      clearInterval(this.interval);
      this.interval = null;
      process.stdout.write('\r' + ' '.repeat(this.text.length + 5) + '\r');
    }
  }

  update(text: string): void {
    this.text = text;
  }
}
```

## 🔧 命令系统

### src/cli/commands.ts

```typescript
import type { Command, CommandContext } from './types';
import { printDivider, printInfo, color, bold, icons } from './ui';

/**
 * 所有可用命令
 */
export const commands: Command[] = [
  // /help 命令
  {
    name: 'help',
    aliases: ['h', '?'],
    description: '显示帮助信息',
    async execute(args, context) {
      printDivider();
      console.log(bold('可用命令:'));
      console.log('');

      for (const cmd of commands) {
        const aliases = cmd.aliases
          ? ` (${cmd.aliases.map(a => '/' + a).join(', ')})`
          : '';
        console.log(
          `  ${color('/' + cmd.name, 'cyan')}${color(aliases, 'gray')}`
        );
        console.log(`    ${cmd.description}`);
      }

      console.log('');
      printDivider();
    }
  },

  // /clear 命令
  {
    name: 'clear',
    aliases: ['c'],
    description: '清空对话历史',
    async execute(args, context) {
      context.clearHistory();
      console.clear();
      printInfo('对话历史已清空');
    }
  },

  // /history 命令
  {
    name: 'history',
    aliases: ['hist'],
    description: '显示对话历史',
    async execute(args, context) {
      const history = context.getHistory();

      if (history.length === 0) {
        printInfo('暂无对话历史');
        return;
      }

      printDivider();
      console.log(bold('对话历史:'));
      console.log('');

      for (let i = 0; i < history.length; i++) {
        const msg = history[i];
        const prefix = msg.role === 'user'
          ? color(`[${i + 1}] 你: `, 'green')
          : color(`[${i + 1}] Claude: `, 'cyan');

        // 截断过长的消息
        const content = msg.content.length > 100
          ? msg.content.slice(0, 100) + '...'
          : msg.content;

        console.log(`${prefix}${content}`);
      }

      console.log('');
      printDivider();
    }
  },

  // /exit 命令
  {
    name: 'exit',
    aliases: ['quit', 'q'],
    description: '退出程序',
    async execute(args, context) {
      context.exit();
    }
  },

  // /status 命令
  {
    name: 'status',
    aliases: ['stat', 's'],
    description: '显示项目状态',
    async execute(args, context) {
      const info = await context.getProjectInfo();

      printDivider();
      console.log(bold('项目状态:'));
      console.log('');

      if (info.name) {
        console.log(`  ${icons.folder} 项目名: ${info.name}`);
      }
      console.log(`  📦 类型: ${info.type}`);
      console.log(`  📍 目录: ${info.rootDir}`);

      if (info.git.isRepo) {
        console.log('');
        console.log(`  ${icons.git} Git分支: ${info.git.branch}`);

        const changes = [];
        if (info.git.staged) changes.push(`${info.git.staged}个已暂存`);
        if (info.git.unstaged) changes.push(`${info.git.unstaged}个未暂存`);
        if (info.git.untracked) changes.push(`${info.git.untracked}个未追踪`);

        if (changes.length > 0) {
          console.log(`  📝 状态: ${changes.join(', ')}`);
        }

        if (info.git.lastCommit) {
          console.log(
            `  🕐 最近提交: ${info.git.lastCommit.message} (${info.git.lastCommit.time})`
          );
        }
      }

      console.log('');
      printDivider();
    }
  },

  // /new 命令
  {
    name: 'new',
    description: '开始新对话（保留项目上下文）',
    async execute(args, context) {
      context.clearHistory();
      printInfo('已开始新对话，项目上下文保留');
    }
  }
];

/**
 * 解析并执行命令
 * @returns true 如果是命令并已执行，false 如果不是命令
 */
export async function executeCommand(
  input: string,
  context: CommandContext
): Promise<boolean> {
  // 检查是否是命令
  if (!input.startsWith('/')) {
    return false;
  }

  // 解析命令和参数
  const [cmdName, ...argParts] = input.slice(1).split(' ');
  const args = argParts.join(' ');

  // 查找命令
  const command = commands.find(
    cmd => cmd.name === cmdName || cmd.aliases?.includes(cmdName)
  );

  if (!command) {
    printInfo(`未知命令: /${cmdName}，输入 /help 查看可用命令`);
    return true;
  }

  // 执行命令
  await command.execute(args, context);
  return true;
}
```

## 🔧 流式输出

### src/api/claude.ts（流式版本关键更新）

```typescript
import Anthropic from '@anthropic-ai/sdk';
import { color } from '../cli/ui';

export class ClaudeClient {
  // ... 其他代码保持不变

  /**
   * 发送消息并流式输出
   */
  async sendMessageStreaming(
    userMessage: string,
    onText: (text: string) => void,
    onToolUse?: (toolName: string, input: Record<string, unknown>) => void
  ): Promise<string> {
    // 添加用户消息到历史
    this.conversationHistory.add('user', userMessage);

    let fullResponse = '';
    let currentToolUse: { name: string; input: string } | null = null;

    // 创建流式请求
    const stream = this.client.messages.stream({
      model: this.MODEL,
      max_tokens: this.MAX_TOKENS,
      system: this.systemPrompt,
      tools: toolRegistry.getDefinitions(),
      messages: this.conversationHistory.getMessagesForAPI()
    });

    // 处理流式事件
    for await (const event of stream) {
      switch (event.type) {
        case 'content_block_start':
          if (event.content_block.type === 'tool_use') {
            currentToolUse = {
              name: event.content_block.name,
              input: ''
            };
          }
          break;

        case 'content_block_delta':
          if (event.delta.type === 'text_delta') {
            // 文本内容
            const text = event.delta.text;
            fullResponse += text;
            onText(text);
          } else if (event.delta.type === 'input_json_delta') {
            // 工具输入
            if (currentToolUse) {
              currentToolUse.input += event.delta.partial_json;
            }
          }
          break;

        case 'content_block_stop':
          if (currentToolUse) {
            // 工具调用完成
            if (onToolUse) {
              try {
                const input = JSON.parse(currentToolUse.input);
                onToolUse(currentToolUse.name, input);
              } catch {
                // JSON解析失败
              }
            }
            currentToolUse = null;
          }
          break;
      }
    }

    // 获取最终消息以检查是否有工具调用
    const finalMessage = await stream.finalMessage();

    // 如果有工具调用，需要执行并继续
    if (this.hasToolUse(finalMessage)) {
      // 执行工具调用
      const toolResults = await this.executeToolCalls(finalMessage);

      // 添加到历史
      this.conversationHistory.add('assistant', fullResponse);

      // 继续流式调用
      return this.continueWithToolResults(toolResults, onText, onToolUse);
    }

    // 添加最终响应到历史
    this.conversationHistory.add('assistant', fullResponse);

    return fullResponse;
  }

  /**
   * 使用工具结果继续流式调用
   */
  private async continueWithToolResults(
    toolResults: Anthropic.ToolResultBlockParam[],
    onText: (text: string) => void,
    onToolUse?: (toolName: string, input: Record<string, unknown>) => void
  ): Promise<string> {
    // ... 类似的流式处理逻辑
    // 这里省略，逻辑与sendMessageStreaming类似
    return '';
  }
}
```

## 🔧 REPL更新

### src/cli/repl.ts（更新版）

```typescript
import * as readline from 'readline';
import { ClaudeClient } from '../api/claude';
import { executeCommand } from './commands';
import {
  printBanner,
  printProjectBar,
  printUserPrompt,
  printAssistantPrefix,
  printError,
  Spinner,
  color
} from './ui';
import { collectProjectInfo } from '../context/projectInfo';
import { sessionManager } from '../context/session';
import type { CommandContext } from './types';

export class REPL {
  private rl: readline.Interface;
  private claude: ClaudeClient;
  private isRunning = false;
  private spinner: Spinner;

  constructor() {
    this.claude = new ClaudeClient();
    this.spinner = new Spinner();
    this.rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout
    });
  }

  async start(): Promise<void> {
    this.isRunning = true;

    // 初始化
    await this.initialize();

    // 主循环
    while (this.isRunning) {
      printUserPrompt();
      const input = await this.prompt();

      if (!input.trim()) continue;

      // 尝试执行命令
      const wasCommand = await executeCommand(input, this.getCommandContext());
      if (wasCommand) continue;

      // 发送给Claude
      await this.handleInput(input);
    }
  }

  private async initialize(): Promise<void> {
    // 显示启动信息
    console.log(color('正在初始化...', 'gray'));

    // 采集项目信息
    const projectInfo = await collectProjectInfo(process.cwd());

    // 初始化Claude客户端
    await this.claude.initContext();

    // 初始化会话
    await sessionManager.init();
    const existingSession = await sessionManager.loadRecent(process.cwd());

    if (existingSession) {
      console.log(color('已恢复上次会话', 'gray'));
    } else {
      await sessionManager.create(process.cwd());
    }

    // 清屏并显示横幅
    console.clear();
    printBanner('My Claude v1.0', '你的AI编程助手');
    printProjectBar({
      name: projectInfo.name,
      type: projectInfo.type,
      branch: projectInfo.git.branch,
      changes: (projectInfo.git.staged || 0) +
               (projectInfo.git.unstaged || 0) +
               (projectInfo.git.untracked || 0)
    });
    console.log('');
  }

  private async handleInput(input: string): Promise<void> {
    printAssistantPrefix();

    try {
      // 使用流式输出
      await this.claude.sendMessageStreaming(
        input,
        // 文本回调
        (text) => {
          process.stdout.write(text);
        },
        // 工具调用回调
        (toolName, toolInput) => {
          process.stdout.write('\n');
          console.log(
            color(`[${toolName}] `, 'magenta') +
            color(JSON.stringify(toolInput).slice(0, 50), 'gray')
          );
        }
      );

      console.log('\n');

      // 保存会话
      await sessionManager.save();
    } catch (error) {
      console.log('');
      this.handleError(error);
    }
  }

  private prompt(): Promise<string> {
    return new Promise((resolve) => {
      this.rl.question('', resolve);
    });
  }

  private getCommandContext(): CommandContext {
    return {
      clearHistory: () => this.claude.clearHistory(),
      getHistory: () => [], // TODO: 实现
      exit: () => this.stop(),
      print: console.log,
      getProjectInfo: () => collectProjectInfo(process.cwd())
    };
  }

  private handleError(error: unknown): void {
    if (error instanceof Error) {
      if (error.message.includes('API key')) {
        printError('API Key无效或未设置');
      } else if (error.message.includes('rate limit')) {
        printError('请求太频繁，请稍后再试');
      } else if (error.message.includes('network') ||
                 error.message.includes('fetch')) {
        printError('网络连接失败，请检查网络');
      } else {
        printError(error.message);
      }
    } else {
      printError('发生未知错误');
    }
  }

  stop(): void {
    this.isRunning = false;
    console.log('\n' + color('再见！👋', 'cyan'));
    this.rl.close();
  }
}
```

## 🎯 验收标准

1. **流式输出正常**
   - 文字逐字显示
   - 工具调用有提示
   - 完整响应正确

2. **界面美化**
   - 颜色正确显示
   - 图标正确显示
   - 横幅和分隔线正常

3. **命令系统**
   - /help 显示所有命令
   - /clear 清空历史
   - /exit 退出程序
   - /status 显示状态

4. **错误处理**
   - 网络错误友好提示
   - API错误正确处理
   - 程序不崩溃

## 📝 OpenClaw执行步骤

1. **创建新文件**
   - src/cli/ui.ts
   - src/cli/commands.ts
   - src/cli/types.ts

2. **更新现有文件**
   - src/api/claude.ts（添加流式支持）
   - src/cli/repl.ts（集成新功能）

3. **测试运行**

4. **验证所有功能**
