# Day 2: Design Document - Tool System

> This document is for OpenClaw and other AI agents, containing precise technical specifications

## Task Overview

Implement the tool system so Claude can perform actual operations.

### Goals
- Define tool interface and types
- Implement three basic tools: ReadFile, WriteFile, Bash
- Modify API calls to support tool use
- Implement tool call loop

### Non-Goals (Not for Day 2)
- Permission checking
- Tool execution timeout
- Streaming output
- Tool result caching

## Project Structure (Building on Day 1)

```
my-claude/
├── src/
│   ├── index.ts
│   ├── api/
│   │   └── claude.ts        # Modified: support tool calls
│   ├── cli/
│   │   └── repl.ts
│   ├── tools/               # New: tools directory
│   │   ├── index.ts         # Tool registration and exports
│   │   ├── types.ts         # Tool type definitions
│   │   ├── registry.ts      # Tool registry
│   │   ├── ReadFileTool.ts  # Read file tool
│   │   ├── WriteFileTool.ts # Write file tool
│   │   └── BashTool.ts      # Execute command tool
│   └── types/
│       └── message.ts       # Modified: add tool-related types
```

## Type Definitions

### src/tools/types.ts

```typescript
/**
 * Tool parameter JSON Schema definition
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
 * Tool definition (format sent to Claude)
 */
export interface ToolDefinition {
  name: string;
  description: string;
  input_schema: ToolInputSchema;
}

/**
 * Tool execution context
 */
export interface ToolContext {
  workingDirectory: string;
}

/**
 * Tool execution result
 */
export interface ToolResult {
  success: boolean;
  output: string;
  error?: string;
}

/**
 * Tool interface
 */
export interface Tool {
  /** Tool name */
  name: string;

  /** Tool description (Claude uses this to decide when to use it) */
  description: string;

  /** Parameter definition */
  inputSchema: ToolInputSchema;

  /**
   * Execute tool
   * @param input - Tool parameters
   * @param context - Execution context
   * @returns Execution result
   */
  execute(input: Record<string, unknown>, context: ToolContext): Promise<ToolResult>;
}

/**
 * Tool call returned by Claude
 */
export interface ToolUseBlock {
  type: 'tool_use';
  id: string;
  name: string;
  input: Record<string, unknown>;
}

/**
 * Tool result (format sent back to Claude)
 */
export interface ToolResultBlock {
  type: 'tool_result';
  tool_use_id: string;
  content: string;
  is_error?: boolean;
}
```

## Tool Implementations

### src/tools/ReadFileTool.ts

```typescript
import * as fs from 'fs/promises';
import * as path from 'path';
import type { Tool, ToolContext, ToolResult } from './types';

/**
 * Read File Tool
 *
 * Reads content of a file at specified path
 */
export const ReadFileTool: Tool = {
  name: 'ReadFile',

  description: `Read content of a file at the specified path.
- Supports reading text files (code, config, docs, etc.)
- Path can be relative or absolute
- Relative paths resolved from current working directory
- Returns error message if file doesn't exist or can't be read`,

  inputSchema: {
    type: 'object',
    properties: {
      path: {
        type: 'string',
        description: 'Path to the file to read (relative or absolute)'
      }
    },
    required: ['path']
  },

  async execute(input, context): Promise<ToolResult> {
    const filePath = input.path as string;

    try {
      // Resolve path
      const absolutePath = path.isAbsolute(filePath)
        ? filePath
        : path.resolve(context.workingDirectory, filePath);

      // Check file exists
      await fs.access(absolutePath);

      // Read file
      const content = await fs.readFile(absolutePath, 'utf-8');

      // Limit output size (prevent reading huge files)
      const MAX_SIZE = 100000; // 100KB
      const truncated = content.length > MAX_SIZE;
      const output = truncated
        ? content.slice(0, MAX_SIZE) + '\n\n[File too large, truncated]'
        : content;

      return {
        success: true,
        output: output
      };
    } catch (error) {
      const errorMessage = error instanceof Error ? error.message : 'Unknown error';

      if (errorMessage.includes('ENOENT')) {
        return {
          success: false,
          output: '',
          error: `File not found: ${filePath}`
        };
      }

      if (errorMessage.includes('EACCES')) {
        return {
          success: false,
          output: '',
          error: `Permission denied: ${filePath}`
        };
      }

      return {
        success: false,
        output: '',
        error: `Failed to read file: ${errorMessage}`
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
 * Write File Tool
 *
 * Creates new file or overwrites existing file
 */
export const WriteFileTool: Tool = {
  name: 'WriteFile',

  description: `Create or overwrite a file at the specified path.
- If file exists, it will be overwritten
- If parent directory doesn't exist, it will be created
- Supports writing any text content
- Note: This overwrites existing files, use with caution`,

  inputSchema: {
    type: 'object',
    properties: {
      path: {
        type: 'string',
        description: 'Path to the file to write'
      },
      content: {
        type: 'string',
        description: 'Content to write'
      }
    },
    required: ['path', 'content']
  },

  async execute(input, context): Promise<ToolResult> {
    const filePath = input.path as string;
    const content = input.content as string;

    try {
      // Resolve path
      const absolutePath = path.isAbsolute(filePath)
        ? filePath
        : path.resolve(context.workingDirectory, filePath);

      // Ensure parent directory exists
      const dir = path.dirname(absolutePath);
      await fs.mkdir(dir, { recursive: true });

      // Write file
      await fs.writeFile(absolutePath, content, 'utf-8');

      return {
        success: true,
        output: `File written: ${filePath} (${content.length} characters)`
      };
    } catch (error) {
      const errorMessage = error instanceof Error ? error.message : 'Unknown error';

      return {
        success: false,
        output: '',
        error: `Failed to write file: ${errorMessage}`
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
 * Bash Command Execution Tool
 *
 * Executes command in shell and returns output
 */
export const BashTool: Tool = {
  name: 'Bash',

  description: `Execute command in shell.
- For running terminal commands like ls, git, npm, etc.
- Command runs in current working directory
- Returns stdout and stderr
- Command timeout is 30 seconds
- Note: Be careful with potentially dangerous commands`,

  inputSchema: {
    type: 'object',
    properties: {
      command: {
        type: 'string',
        description: 'Shell command to execute'
      }
    },
    required: ['command']
  },

  async execute(input, context): Promise<ToolResult> {
    const command = input.command as string;

    try {
      const { stdout, stderr } = await execAsync(command, {
        cwd: context.workingDirectory,
        timeout: 30000, // 30 second timeout
        maxBuffer: 1024 * 1024, // 1MB output limit
        shell: '/bin/bash'
      });

      // Combine output
      let output = '';
      if (stdout) output += stdout;
      if (stderr) output += (output ? '\n' : '') + stderr;

      return {
        success: true,
        output: output || '(Command succeeded with no output)'
      };
    } catch (error: unknown) {
      // exec errors usually contain stdout/stderr
      if (error && typeof error === 'object' && 'killed' in error) {
        const execError = error as { killed: boolean; stdout?: string; stderr?: string; message?: string };
        if (execError.killed) {
          return {
            success: false,
            output: execError.stdout || '',
            error: 'Command timed out (exceeded 30 seconds)'
          };
        }
        // Command failed but has output
        return {
          success: false,
          output: execError.stdout || '',
          error: execError.stderr || execError.message || 'Command failed'
        };
      }

      const errorMessage = error instanceof Error ? error.message : 'Unknown error';
      return {
        success: false,
        output: '',
        error: `Failed to execute command: ${errorMessage}`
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
 * Tool Registry
 *
 * Manages registration and lookup of all available tools
 */
export class ToolRegistry {
  private tools: Map<string, Tool> = new Map();

  constructor() {
    // Register default tools
    this.register(ReadFileTool);
    this.register(WriteFileTool);
    this.register(BashTool);
  }

  /**
   * Register a tool
   */
  register(tool: Tool): void {
    this.tools.set(tool.name, tool);
  }

  /**
   * Get tool by name
   */
  get(name: string): Tool | undefined {
    return this.tools.get(name);
  }

  /**
   * Get all tool definitions (for sending to Claude)
   */
  getDefinitions(): ToolDefinition[] {
    return Array.from(this.tools.values()).map(tool => ({
      name: tool.name,
      description: tool.description,
      input_schema: tool.inputSchema
    }));
  }

  /**
   * Get all tool names
   */
  getNames(): string[] {
    return Array.from(this.tools.keys());
  }
}

// Export singleton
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

## API Client Update

### src/api/claude.ts (Updated)

```typescript
import Anthropic from '@anthropic-ai/sdk';
import type { Message, ConversationHistory } from '../types/message';
import { toolRegistry, type ToolContext, type ToolUseBlock } from '../tools';

/**
 * Claude API Client Class (with tool support)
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
   * Send message and handle tool calls
   */
  async sendMessage(userMessage: string): Promise<string> {
    // Add user message
    this.conversationHistory.push({
      role: 'user',
      content: userMessage
    });

    // Call API and handle possible tool call loop
    let response = await this.callAPI();

    // Handle tool call loop
    while (this.hasToolUse(response)) {
      // Execute tool calls
      const toolResults = await this.executeToolCalls(response);

      // Add assistant message (containing tool calls)
      this.conversationHistory.push({
        role: 'assistant',
        content: response.content
      });

      // Add tool results
      this.conversationHistory.push({
        role: 'user',
        content: toolResults
      });

      // Continue API call
      response = await this.callAPI();
    }

    // Extract final text response
    const finalResponse = this.extractTextContent(response);

    // Add final assistant message
    this.conversationHistory.push({
      role: 'assistant',
      content: response.content
    });

    return finalResponse;
  }

  /**
   * Call Claude API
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
   * Check if response contains tool use
   */
  private hasToolUse(response: Anthropic.Message): boolean {
    return response.stop_reason === 'tool_use' ||
           response.content.some(block => block.type === 'tool_use');
  }

  /**
   * Execute all tool calls
   */
  private async executeToolCalls(response: Anthropic.Message): Promise<Anthropic.ToolResultBlockParam[]> {
    const toolUseBlocks = response.content.filter(
      (block): block is Anthropic.ToolUseBlock => block.type === 'tool_use'
    );

    const results: Anthropic.ToolResultBlockParam[] = [];

    for (const toolUse of toolUseBlocks) {
      console.log(`\n[Executing tool: ${toolUse.name}]`);

      const tool = toolRegistry.get(toolUse.name);

      if (!tool) {
        results.push({
          type: 'tool_result',
          tool_use_id: toolUse.id,
          content: `Error: Unknown tool "${toolUse.name}"`,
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
          console.log(`[Tool succeeded]`);
          results.push({
            type: 'tool_result',
            tool_use_id: toolUse.id,
            content: result.output
          });
        } else {
          console.log(`[Tool failed: ${result.error}]`);
          results.push({
            type: 'tool_result',
            tool_use_id: toolUse.id,
            content: result.error || 'Execution failed',
            is_error: true
          });
        }
      } catch (error) {
        const errorMessage = error instanceof Error ? error.message : 'Unknown error';
        console.log(`[Tool exception: ${errorMessage}]`);
        results.push({
          type: 'tool_result',
          tool_use_id: toolUse.id,
          content: `Tool execution exception: ${errorMessage}`,
          is_error: true
        });
      }
    }

    return results;
  }

  /**
   * Extract text content from response
   */
  private extractTextContent(response: Anthropic.Message): string {
    const textBlocks = response.content.filter(
      (block): block is Anthropic.TextBlock => block.type === 'text'
    );
    return textBlocks.map(block => block.text).join('\n');
  }

  /**
   * Clear conversation history
   */
  clearHistory(): void {
    this.conversationHistory = [];
  }
}
```

## Acceptance Criteria

1. **ReadFile tool works**
   - Can read existing files
   - Returns friendly error when file doesn't exist

2. **WriteFile tool works**
   - Can create new files
   - Can overwrite existing files
   - Auto-creates parent directories

3. **Bash tool works**
   - Can execute simple commands (ls, pwd)
   - Returns command output
   - Returns error info on failure

4. **Tool call loop works**
   - Claude decides when to use tools
   - Tool results return to Claude
   - Claude can continue conversation based on results

## OpenClaw Execution Steps

1. **Create tools directory**
   ```bash
   mkdir -p src/tools
   ```

2. **Create files in order**
   - src/tools/types.ts
   - src/tools/ReadFileTool.ts
   - src/tools/WriteFileTool.ts
   - src/tools/BashTool.ts
   - src/tools/registry.ts
   - src/tools/index.ts

3. **Update API client**
   - Modify src/api/claude.ts

4. **Test run**
   ```bash
   bun run src/index.ts
   ```

5. **Verify functionality**
   - Refer to [TEST.md](./TEST.md)
