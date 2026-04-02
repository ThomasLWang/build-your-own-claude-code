# Day 2: 设计文档 - 工具系统

> 本文档供OpenClaw等AI agent阅读，包含精确的技术规格

## 📋 任务概述

实现工具系统，让Claude能够执行实际操作。

### 目标
- 定义工具接口和类型
- 实现三个基础工具：ReadFile、WriteFile、Bash
- 修改API调用以支持工具使用
- 实现工具调用循环

### 非目标（Day 2不做）
- 权限检查
- 工具执行超时
- 流式输出
- 工具结果缓存

## 📁 项目结构（在Day 1基础上新增）

```
my-claude/
├── src/
│   ├── index.ts
│   ├── api/
│   │   └── claude.ts        # 修改：支持工具调用
│   ├── cli/
│   │   └── repl.ts
│   ├── tools/               # 新增：工具目录
│   │   ├── index.ts         # 工具注册和导出
│   │   ├── types.ts         # 工具类型定义
│   │   ├── registry.ts      # 工具注册表
│   │   ├── ReadFileTool.ts  # 读文件工具
│   │   ├── WriteFileTool.ts # 写文件工具
│   │   └── BashTool.ts      # 执行命令工具
│   └── types/
│       └── message.ts       # 修改：添加工具相关类型
```

## 📝 类型定义

### src/tools/types.ts

```typescript
/**
 * 工具参数的JSON Schema定义
 */
export interface ToolInputSchema {
  type: 'object';
  properties: Record<string, {
    type: string;
    description: string;
    enum?: string[];
  }>;
  required?: string[];
}

/**
 * 工具定义（发送给Claude的格式）
 */
export interface ToolDefinition {
  name: string;
  description: string;
  input_schema: ToolInputSchema;
}

/**
 * 工具执行上下文
 */
export interface ToolContext {
  workingDirectory: string;
}

/**
 * 工具执行结果
 */
export interface ToolResult {
  success: boolean;
  output: string;
  error?: string;
}

/**
 * 工具接口
 */
export interface Tool {
  /** 工具名称 */
  name: string;

  /** 工具描述（Claude用来决定什么时候使用） */
  description: string;

  /** 参数定义 */
  inputSchema: ToolInputSchema;

  /**
   * 执行工具
   * @param input - 工具参数
   * @param context - 执行上下文
   * @returns 执行结果
   */
  execute(input: Record<string, unknown>, context: ToolContext): Promise<ToolResult>;
}

/**
 * Claude返回的工具调用
 */
export interface ToolUseBlock {
  type: 'tool_use';
  id: string;
  name: string;
  input: Record<string, unknown>;
}

/**
 * 工具结果（发回给Claude的格式）
 */
export interface ToolResultBlock {
  type: 'tool_result';
  tool_use_id: string;
  content: string;
  is_error?: boolean;
}
```

### src/types/message.ts（更新）

```typescript
// ... 保留Day 1的类型，新增：

/**
 * 消息内容块类型
 */
export type ContentBlock =
  | { type: 'text'; text: string }
  | { type: 'tool_use'; id: string; name: string; input: Record<string, unknown> }
  | { type: 'tool_result'; tool_use_id: string; content: string; is_error?: boolean };

/**
 * 带工具调用的消息
 */
export interface MessageWithTools {
  role: MessageRole;
  content: ContentBlock[] | string;
}
```

## 🔧 工具实现

### src/tools/ReadFileTool.ts

```typescript
import * as fs from 'fs/promises';
import * as path from 'path';
import type { Tool, ToolContext, ToolResult } from './types';

/**
 * 读取文件工具
 *
 * 读取指定路径的文件内容并返回
 */
export const ReadFileTool: Tool = {
  name: 'ReadFile',

  description: `读取指定路径的文件内容。
- 支持读取文本文件（代码、配置、文档等）
- 路径可以是相对路径或绝对路径
- 相对路径基于当前工作目录解析
- 如果文件不存在或无法读取，会返回错误信息`,

  inputSchema: {
    type: 'object',
    properties: {
      path: {
        type: 'string',
        description: '要读取的文件路径（相对或绝对路径）'
      }
    },
    required: ['path']
  },

  async execute(input, context): Promise<ToolResult> {
    const filePath = input.path as string;

    try {
      // 解析路径
      const absolutePath = path.isAbsolute(filePath)
        ? filePath
        : path.resolve(context.workingDirectory, filePath);

      // 检查文件是否存在
      await fs.access(absolutePath);

      // 读取文件
      const content = await fs.readFile(absolutePath, 'utf-8');

      // 限制输出大小（防止读取超大文件）
      const MAX_SIZE = 100000; // 100KB
      const truncated = content.length > MAX_SIZE;
      const output = truncated
        ? content.slice(0, MAX_SIZE) + '\n\n[文件过大，已截断]'
        : content;

      return {
        success: true,
        output: output
      };
    } catch (error) {
      const errorMessage = error instanceof Error ? error.message : '未知错误';

      if (errorMessage.includes('ENOENT')) {
        return {
          success: false,
          output: '',
          error: `文件不存在: ${filePath}`
        };
      }

      if (errorMessage.includes('EACCES')) {
        return {
          success: false,
          output: '',
          error: `没有权限读取: ${filePath}`
        };
      }

      return {
        success: false,
        output: '',
        error: `读取文件失败: ${errorMessage}`
      };
    }
  }
};
```

### src/tools/WriteFileTool.ts

```typescript
import * as fs from 'fs/promises';
import * as path from 'path';
import type { Tool, ToolContext, ToolResult } from './types';

/**
 * 写入文件工具
 *
 * 创建新文件或覆盖已有文件
 */
export const WriteFileTool: Tool = {
  name: 'WriteFile',

  description: `创建或覆盖指定路径的文件。
- 如果文件已存在，会被覆盖
- 如果父目录不存在，会自动创建
- 支持写入任何文本内容
- 注意：这会覆盖已有文件，请谨慎使用`,

  inputSchema: {
    type: 'object',
    properties: {
      path: {
        type: 'string',
        description: '要写入的文件路径'
      },
      content: {
        type: 'string',
        description: '要写入的内容'
      }
    },
    required: ['path', 'content']
  },

  async execute(input, context): Promise<ToolResult> {
    const filePath = input.path as string;
    const content = input.content as string;

    try {
      // 解析路径
      const absolutePath = path.isAbsolute(filePath)
        ? filePath
        : path.resolve(context.workingDirectory, filePath);

      // 确保父目录存在
      const dir = path.dirname(absolutePath);
      await fs.mkdir(dir, { recursive: true });

      // 写入文件
      await fs.writeFile(absolutePath, content, 'utf-8');

      return {
        success: true,
        output: `文件已写入: ${filePath} (${content.length} 字符)`
      };
    } catch (error) {
      const errorMessage = error instanceof Error ? error.message : '未知错误';

      return {
        success: false,
        output: '',
        error: `写入文件失败: ${errorMessage}`
      };
    }
  }
};
```

### src/tools/BashTool.ts

```typescript
import { exec } from 'child_process';
import { promisify } from 'util';
import type { Tool, ToolContext, ToolResult } from './types';

const execAsync = promisify(exec);

/**
 * Bash命令执行工具
 *
 * 在shell中执行命令并返回输出
 */
export const BashTool: Tool = {
  name: 'Bash',

  description: `在shell中执行命令。
- 用于运行终端命令，如 ls, git, npm 等
- 命令在当前工作目录执行
- 返回命令的标准输出和标准错误
- 命令执行时间限制为30秒
- 注意：请谨慎执行可能有危险的命令`,

  inputSchema: {
    type: 'object',
    properties: {
      command: {
        type: 'string',
        description: '要执行的shell命令'
      }
    },
    required: ['command']
  },

  async execute(input, context): Promise<ToolResult> {
    const command = input.command as string;

    try {
      const { stdout, stderr } = await execAsync(command, {
        cwd: context.workingDirectory,
        timeout: 30000, // 30秒超时
        maxBuffer: 1024 * 1024, // 1MB输出限制
        shell: '/bin/bash'
      });

      // 合并输出
      let output = '';
      if (stdout) output += stdout;
      if (stderr) output += (output ? '\n' : '') + stderr;

      return {
        success: true,
        output: output || '(命令执行成功，无输出)'
      };
    } catch (error: unknown) {
      // exec错误通常包含stdout/stderr
      if (error && typeof error === 'object' && 'killed' in error) {
        const execError = error as { killed: boolean; stdout?: string; stderr?: string; message?: string };
        if (execError.killed) {
          return {
            success: false,
            output: execError.stdout || '',
            error: '命令执行超时（超过30秒）'
          };
        }
        // 命令执行失败但有输出
        return {
          success: false,
          output: execError.stdout || '',
          error: execError.stderr || execError.message || '命令执行失败'
        };
      }

      const errorMessage = error instanceof Error ? error.message : '未知错误';
      return {
        success: false,
        output: '',
        error: `执行命令失败: ${errorMessage}`
      };
    }
  }
};
```

### src/tools/registry.ts

```typescript
import type { Tool, ToolDefinition } from './types';
import { ReadFileTool } from './ReadFileTool';
import { WriteFileTool } from './WriteFileTool';
import { BashTool } from './BashTool';

/**
 * 工具注册表
 *
 * 管理所有可用工具的注册和查找
 */
export class ToolRegistry {
  private tools: Map<string, Tool> = new Map();

  constructor() {
    // 注册默认工具
    this.register(ReadFileTool);
    this.register(WriteFileTool);
    this.register(BashTool);
  }

  /**
   * 注册一个工具
   */
  register(tool: Tool): void {
    this.tools.set(tool.name, tool);
  }

  /**
   * 获取工具
   */
  get(name: string): Tool | undefined {
    return this.tools.get(name);
  }

  /**
   * 获取所有工具定义（用于发送给Claude）
   */
  getDefinitions(): ToolDefinition[] {
    return Array.from(this.tools.values()).map(tool => ({
      name: tool.name,
      description: tool.description,
      input_schema: tool.inputSchema
    }));
  }

  /**
   * 获取所有工具名称
   */
  getNames(): string[] {
    return Array.from(this.tools.keys());
  }
}

// 单例导出
export const toolRegistry = new ToolRegistry();
```

### src/tools/index.ts

```typescript
export * from './types';
export * from './registry';
export { ReadFileTool } from './ReadFileTool';
export { WriteFileTool } from './WriteFileTool';
export { BashTool } from './BashTool';
```

## 🔧 API客户端更新

### src/api/claude.ts（更新）

```typescript
import Anthropic from '@anthropic-ai/sdk';
import type { Message, ConversationHistory } from '../types/message';
import { toolRegistry, type ToolContext, type ToolUseBlock } from '../tools';

/**
 * Claude API 客户端类（支持工具调用）
 */
export class ClaudeClient {
  private client: Anthropic;
  private conversationHistory: Anthropic.MessageParam[] = [];
  private toolContext: ToolContext;

  private readonly MODEL = 'claude-sonnet-4-20250514';
  private readonly MAX_TOKENS = 4096;

  constructor(workingDirectory: string = process.cwd()) {
    this.client = new Anthropic();
    this.toolContext = { workingDirectory };
  }

  /**
   * 发送消息并处理工具调用
   */
  async sendMessage(userMessage: string): Promise<string> {
    // 添加用户消息
    this.conversationHistory.push({
      role: 'user',
      content: userMessage
    });

    // 调用API并处理可能的工具调用循环
    let response = await this.callAPI();

    // 处理工具调用循环
    while (this.hasToolUse(response)) {
      // 执行工具调用
      const toolResults = await this.executeToolCalls(response);

      // 添加助手消息（包含工具调用）
      this.conversationHistory.push({
        role: 'assistant',
        content: response.content
      });

      // 添加工具结果
      this.conversationHistory.push({
        role: 'user',
        content: toolResults
      });

      // 继续调用API
      response = await this.callAPI();
    }

    // 提取最终文本响应
    const finalResponse = this.extractTextContent(response);

    // 添加最终助手消息
    this.conversationHistory.push({
      role: 'assistant',
      content: response.content
    });

    return finalResponse;
  }

  /**
   * 调用Claude API
   */
  private async callAPI(): Promise<Anthropic.Message> {
    return await this.client.messages.create({
      model: this.MODEL,
      max_tokens: this.MAX_TOKENS,
      tools: toolRegistry.getDefinitions(),
      messages: this.conversationHistory
    });
  }

  /**
   * 检查响应是否包含工具调用
   */
  private hasToolUse(response: Anthropic.Message): boolean {
    return response.stop_reason === 'tool_use' ||
           response.content.some(block => block.type === 'tool_use');
  }

  /**
   * 执行所有工具调用
   */
  private async executeToolCalls(response: Anthropic.Message): Promise<Anthropic.ToolResultBlockParam[]> {
    const toolUseBlocks = response.content.filter(
      (block): block is Anthropic.ToolUseBlock => block.type === 'tool_use'
    );

    const results: Anthropic.ToolResultBlockParam[] = [];

    for (const toolUse of toolUseBlocks) {
      console.log(`\n[执行工具: ${toolUse.name}]`);

      const tool = toolRegistry.get(toolUse.name);

      if (!tool) {
        results.push({
          type: 'tool_result',
          tool_use_id: toolUse.id,
          content: `错误: 未知工具 "${toolUse.name}"`,
          is_error: true
        });
        continue;
      }

      try {
        const result = await tool.execute(
          toolUse.input as Record<string, unknown>,
          this.toolContext
        );

        if (result.success) {
          console.log(`[工具执行成功]`);
          results.push({
            type: 'tool_result',
            tool_use_id: toolUse.id,
            content: result.output
          });
        } else {
          console.log(`[工具执行失败: ${result.error}]`);
          results.push({
            type: 'tool_result',
            tool_use_id: toolUse.id,
            content: result.error || '执行失败',
            is_error: true
          });
        }
      } catch (error) {
        const errorMessage = error instanceof Error ? error.message : '未知错误';
        console.log(`[工具异常: ${errorMessage}]`);
        results.push({
          type: 'tool_result',
          tool_use_id: toolUse.id,
          content: `工具执行异常: ${errorMessage}`,
          is_error: true
        });
      }
    }

    return results;
  }

  /**
   * 从响应中提取文本内容
   */
  private extractTextContent(response: Anthropic.Message): string {
    const textBlocks = response.content.filter(
      (block): block is Anthropic.TextBlock => block.type === 'text'
    );
    return textBlocks.map(block => block.text).join('\n');
  }

  /**
   * 清空对话历史
   */
  clearHistory(): void {
    this.conversationHistory = [];
  }
}
```

## 🔄 数据流图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          工具调用循环                                   │
│                                                                         │
│  用户输入: "读取package.json"                                          │
│       │                                                                 │
│       ▼                                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │              发送给Claude (带工具定义)                          │    │
│  │  {                                                              │    │
│  │    messages: [..., {role: "user", content: "读取..."}],        │    │
│  │    tools: [ReadFile, WriteFile, Bash]                          │    │
│  │  }                                                              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│       │                                                                 │
│       ▼                                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │              Claude响应 (包含工具调用)                          │    │
│  │  {                                                              │    │
│  │    stop_reason: "tool_use",                                    │    │
│  │    content: [                                                   │    │
│  │      { type: "text", text: "我来读取..." },                    │    │
│  │      { type: "tool_use", name: "ReadFile",                     │    │
│  │        input: { path: "package.json" } }                        │    │
│  │    ]                                                            │    │
│  │  }                                                              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│       │                                                                 │
│       ▼                                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │              执行工具                                           │    │
│  │  ReadFileTool.execute({ path: "package.json" })                │    │
│  │  → { success: true, output: "{ \"name\": ... }" }              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│       │                                                                 │
│       ▼                                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │              发送工具结果给Claude                               │    │
│  │  messages: [                                                    │    │
│  │    ...,                                                         │    │
│  │    { role: "assistant", content: [工具调用] },                 │    │
│  │    { role: "user", content: [                                  │    │
│  │      { type: "tool_result", content: "{ \"name\": ... }" }     │    │
│  │    ]}                                                           │    │
│  │  ]                                                              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│       │                                                                 │
│       ▼                                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │              Claude最终响应                                     │    │
│  │  {                                                              │    │
│  │    stop_reason: "end_turn",                                    │    │
│  │    content: [                                                   │    │
│  │      { type: "text", text: "这是一个Node.js项目..." }         │    │
│  │    ]                                                            │    │
│  │  }                                                              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│       │                                                                 │
│       ▼                                                                 │
│  显示给用户: "这是一个Node.js项目..."                                  │
└─────────────────────────────────────────────────────────────────────────┘
```

## 🎯 验收标准

1. **ReadFile工具正常工作**
   - 能读取存在的文件
   - 文件不存在时返回友好错误

2. **WriteFile工具正常工作**
   - 能创建新文件
   - 能覆盖已有文件
   - 自动创建父目录

3. **Bash工具正常工作**
   - 能执行简单命令（如ls, pwd）
   - 能返回命令输出
   - 命令失败时返回错误信息

4. **工具调用循环正常**
   - Claude能决定何时使用工具
   - 工具结果能返回给Claude
   - Claude能基于结果继续对话

## 📝 OpenClaw执行步骤

1. **创建工具目录**
   ```bash
   mkdir -p src/tools
   ```

2. **按顺序创建文件**
   - src/tools/types.ts
   - src/tools/ReadFileTool.ts
   - src/tools/WriteFileTool.ts
   - src/tools/BashTool.ts
   - src/tools/registry.ts
   - src/tools/index.ts

3. **更新API客户端**
   - 修改 src/api/claude.ts

4. **测试运行**
   ```bash
   bun run src/index.ts
   ```

5. **验证功能**
   - 参考 [TEST.md](./TEST.md)
