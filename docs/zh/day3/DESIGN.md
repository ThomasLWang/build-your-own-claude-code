# Day 3: 设计文档 - 权限系统

> 本文档供OpenClaw等AI agent阅读，包含精确的技术规格

## 📋 任务概述

实现权限系统，确保工具执行前进行安全检查。

### 目标
- 实现权限规则引擎
- 实现用户确认交互
- 实现权限记忆（允许列表）
- 集成到工具执行流程

### 非目标（Day 3不做）
- AI分类器（用模型判断权限）
- 文件系统权限检查
- 沙箱执行
- 审计日志

## 📁 项目结构（在Day 2基础上新增）

```
my-claude/
├── src/
│   ├── permissions/           # 新增：权限系统
│   │   ├── index.ts          # 导出
│   │   ├── types.ts          # 类型定义
│   │   ├── rules.ts          # 权限规则
│   │   ├── checker.ts        # 权限检查器
│   │   ├── prompt.ts         # 用户确认提示
│   │   └── memory.ts         # 权限记忆
│   ├── tools/
│   │   ├── BashTool.ts       # 修改：添加权限检查
│   │   └── WriteFileTool.ts  # 修改：添加权限检查
│   └── cli/
│       └── repl.ts           # 修改：处理权限提示
```

## 📝 类型定义

### src/permissions/types.ts

```typescript
/**
 * 权限动作类型
 */
export type PermissionAction = 'allow' | 'ask' | 'deny';

/**
 * 权限规则
 */
export interface PermissionRule {
  /** 匹配模式（支持glob风格） */
  pattern: string;
  /** 权限动作 */
  action: PermissionAction;
  /** 原因说明 */
  reason: string;
  /** 规则优先级（越高越优先） */
  priority?: number;
}

/**
 * 权限检查结果
 */
export interface PermissionCheckResult {
  /** 是否允许 */
  allowed: boolean;
  /** 需要询问用户 */
  needsConfirmation: boolean;
  /** 原因说明 */
  reason: string;
  /** 匹配的规则（如果有） */
  matchedRule?: PermissionRule;
}

/**
 * 用户确认选项
 */
export type UserConfirmation =
  | { type: 'allow' }                    // 允许本次
  | { type: 'deny' }                     // 拒绝本次
  | { type: 'allowPattern'; pattern: string }  // 允许匹配的模式
  | { type: 'allowAll' };                // 允许所有（危险）

/**
 * 权限上下文
 */
export interface PermissionContext {
  /** 工具名称 */
  toolName: string;
  /** 操作描述 */
  operation: string;
  /** 操作参数 */
  parameters: Record<string, unknown>;
}
```

## 🔧 权限规则实现

### src/permissions/rules.ts

```typescript
import type { PermissionRule } from './types';

/**
 * Bash命令的权限规则
 *
 * 规则按priority从高到低匹配，第一个匹配的规则生效
 */
export const bashRules: PermissionRule[] = [
  // ===== 禁止的操作（最高优先级） =====
  {
    pattern: 'rm -rf /',
    action: 'deny',
    reason: '这会删除整个文件系统',
    priority: 1000
  },
  {
    pattern: 'rm -rf /*',
    action: 'deny',
    reason: '这会删除根目录下所有内容',
    priority: 1000
  },
  {
    pattern: 'dd if=* of=/dev/*',
    action: 'deny',
    reason: '这会覆盖磁盘设备',
    priority: 1000
  },
  {
    pattern: 'mkfs.*',
    action: 'deny',
    reason: '这会格式化文件系统',
    priority: 1000
  },
  {
    pattern: '> /etc/*',
    action: 'deny',
    reason: '不允许覆盖系统配置文件',
    priority: 1000
  },
  {
    pattern: 'chmod 777 /*',
    action: 'deny',
    reason: '不允许修改根目录权限',
    priority: 1000
  },

  // ===== 需要确认的操作 =====
  {
    pattern: 'rm *',
    action: 'ask',
    reason: '删除文件操作',
    priority: 100
  },
  {
    pattern: 'rmdir *',
    action: 'ask',
    reason: '删除目录操作',
    priority: 100
  },
  {
    pattern: 'mv *',
    action: 'ask',
    reason: '移动/重命名文件',
    priority: 100
  },
  {
    pattern: 'chmod *',
    action: 'ask',
    reason: '修改文件权限',
    priority: 100
  },
  {
    pattern: 'chown *',
    action: 'ask',
    reason: '修改文件所有者',
    priority: 100
  },
  {
    pattern: 'npm install *',
    action: 'ask',
    reason: '安装npm包（会修改node_modules）',
    priority: 100
  },
  {
    pattern: 'npm uninstall *',
    action: 'ask',
    reason: '卸载npm包',
    priority: 100
  },
  {
    pattern: 'pip install *',
    action: 'ask',
    reason: '安装Python包',
    priority: 100
  },
  {
    pattern: 'brew install *',
    action: 'ask',
    reason: '安装Homebrew包',
    priority: 100
  },
  {
    pattern: 'apt install *',
    action: 'ask',
    reason: '安装系统包',
    priority: 100
  },
  {
    pattern: 'curl * | *sh',
    action: 'ask',
    reason: '从网络下载并执行脚本',
    priority: 100
  },
  {
    pattern: 'wget * | *sh',
    action: 'ask',
    reason: '从网络下载并执行脚本',
    priority: 100
  },

  // ===== 允许的操作 =====
  {
    pattern: 'ls *',
    action: 'allow',
    reason: '列出目录内容',
    priority: 50
  },
  {
    pattern: 'pwd',
    action: 'allow',
    reason: '显示当前目录',
    priority: 50
  },
  {
    pattern: 'cat *',
    action: 'allow',
    reason: '查看文件内容',
    priority: 50
  },
  {
    pattern: 'head *',
    action: 'allow',
    reason: '查看文件头部',
    priority: 50
  },
  {
    pattern: 'tail *',
    action: 'allow',
    reason: '查看文件尾部',
    priority: 50
  },
  {
    pattern: 'grep *',
    action: 'allow',
    reason: '搜索文件内容',
    priority: 50
  },
  {
    pattern: 'find *',
    action: 'allow',
    reason: '查找文件',
    priority: 50
  },
  {
    pattern: 'echo *',
    action: 'allow',
    reason: '输出文本',
    priority: 50
  },
  {
    pattern: 'git status',
    action: 'allow',
    reason: 'Git状态查看',
    priority: 50
  },
  {
    pattern: 'git log *',
    action: 'allow',
    reason: 'Git日志查看',
    priority: 50
  },
  {
    pattern: 'git diff *',
    action: 'allow',
    reason: 'Git差异查看',
    priority: 50
  },
  {
    pattern: 'git branch *',
    action: 'allow',
    reason: 'Git分支查看',
    priority: 50
  },
  {
    pattern: 'node *',
    action: 'allow',
    reason: '运行Node.js',
    priority: 50
  },
  {
    pattern: 'bun *',
    action: 'allow',
    reason: '运行Bun',
    priority: 50
  },
  {
    pattern: 'python *',
    action: 'allow',
    reason: '运行Python',
    priority: 50
  },
  {
    pattern: 'npm run *',
    action: 'allow',
    reason: '运行npm脚本',
    priority: 50
  },
  {
    pattern: 'npm test',
    action: 'allow',
    reason: '运行测试',
    priority: 50
  }
];

/**
 * 文件写入的权限规则
 */
export const writeFileRules: PermissionRule[] = [
  // 禁止写入系统目录
  {
    pattern: '/etc/*',
    action: 'deny',
    reason: '不允许修改系统配置目录',
    priority: 1000
  },
  {
    pattern: '/usr/*',
    action: 'deny',
    reason: '不允许修改系统目录',
    priority: 1000
  },
  {
    pattern: '/bin/*',
    action: 'deny',
    reason: '不允许修改系统二进制目录',
    priority: 1000
  },
  {
    pattern: '/sbin/*',
    action: 'deny',
    reason: '不允许修改系统目录',
    priority: 1000
  },

  // 敏感文件需要确认
  {
    pattern: '*.env',
    action: 'ask',
    reason: '环境变量文件可能包含敏感信息',
    priority: 100
  },
  {
    pattern: '*.pem',
    action: 'ask',
    reason: '证书文件是敏感文件',
    priority: 100
  },
  {
    pattern: '*.key',
    action: 'ask',
    reason: '密钥文件是敏感文件',
    priority: 100
  },
  {
    pattern: '*password*',
    action: 'ask',
    reason: '文件名包含password',
    priority: 100
  },
  {
    pattern: '*secret*',
    action: 'ask',
    reason: '文件名包含secret',
    priority: 100
  },

  // 其他文件允许
  {
    pattern: '*',
    action: 'allow',
    reason: '普通文件写入',
    priority: 1
  }
];

/**
 * 危险关键词列表
 * 如果命令包含这些关键词，即使没匹配到规则也标记为需要确认
 */
export const dangerousKeywords = [
  'delete',
  'remove',
  'drop',
  'destroy',
  'format',
  'erase',
  'wipe',
  'truncate',
  '--force',
  '-f',
  'sudo',
  'su ',
  'passwd'
];
```

## 🔧 权限检查器实现

### src/permissions/checker.ts

```typescript
import type {
  PermissionRule,
  PermissionCheckResult,
  PermissionContext
} from './types';
import { bashRules, writeFileRules, dangerousKeywords } from './rules';

/**
 * 简单的glob模式匹配
 * 支持 * 匹配任意字符
 */
function matchPattern(pattern: string, text: string): boolean {
  // 转换glob模式为正则表达式
  const regexPattern = pattern
    .replace(/[.+^${}()|[\]\\]/g, '\\$&')  // 转义特殊字符
    .replace(/\*/g, '.*')                   // * -> .*
    .replace(/\?/g, '.');                   // ? -> .

  const regex = new RegExp(`^${regexPattern}$`, 'i');
  return regex.test(text);
}

/**
 * 检查文本是否包含危险关键词
 */
function containsDangerousKeyword(text: string): boolean {
  const lowerText = text.toLowerCase();
  return dangerousKeywords.some(keyword =>
    lowerText.includes(keyword.toLowerCase())
  );
}

/**
 * 权限检查器类
 */
export class PermissionChecker {
  /**
   * 检查Bash命令的权限
   */
  checkBashCommand(command: string): PermissionCheckResult {
    // 按优先级排序规则
    const sortedRules = [...bashRules].sort(
      (a, b) => (b.priority || 0) - (a.priority || 0)
    );

    // 尝试匹配规则
    for (const rule of sortedRules) {
      if (matchPattern(rule.pattern, command)) {
        return this.createResult(rule);
      }
    }

    // 没有匹配到规则，检查危险关键词
    if (containsDangerousKeyword(command)) {
      return {
        allowed: false,
        needsConfirmation: true,
        reason: '命令包含潜在危险关键词'
      };
    }

    // 默认：需要确认
    return {
      allowed: false,
      needsConfirmation: true,
      reason: '未知命令，需要确认'
    };
  }

  /**
   * 检查文件写入的权限
   */
  checkWriteFile(filePath: string): PermissionCheckResult {
    // 按优先级排序规则
    const sortedRules = [...writeFileRules].sort(
      (a, b) => (b.priority || 0) - (a.priority || 0)
    );

    // 尝试匹配规则
    for (const rule of sortedRules) {
      if (matchPattern(rule.pattern, filePath)) {
        return this.createResult(rule);
      }
    }

    // 默认允许
    return {
      allowed: true,
      needsConfirmation: false,
      reason: '普通文件操作'
    };
  }

  /**
   * 根据规则创建结果
   */
  private createResult(rule: PermissionRule): PermissionCheckResult {
    switch (rule.action) {
      case 'allow':
        return {
          allowed: true,
          needsConfirmation: false,
          reason: rule.reason,
          matchedRule: rule
        };
      case 'ask':
        return {
          allowed: false,
          needsConfirmation: true,
          reason: rule.reason,
          matchedRule: rule
        };
      case 'deny':
        return {
          allowed: false,
          needsConfirmation: false,
          reason: rule.reason,
          matchedRule: rule
        };
    }
  }
}

// 导出单例
export const permissionChecker = new PermissionChecker();
```

## 🔧 权限记忆实现

### src/permissions/memory.ts

```typescript
/**
 * 权限记忆
 *
 * 记录用户的权限决定，避免重复询问
 */
export class PermissionMemory {
  /** 允许的命令模式 */
  private allowedPatterns: Set<string> = new Set();

  /** 允许的具体命令 */
  private allowedCommands: Set<string> = new Set();

  /** 是否允许所有操作 */
  private allowAll = false;

  /**
   * 检查是否已经允许
   */
  isAllowed(command: string): boolean {
    if (this.allowAll) return true;
    if (this.allowedCommands.has(command)) return true;

    // 检查是否匹配已允许的模式
    for (const pattern of this.allowedPatterns) {
      if (this.matchPattern(pattern, command)) {
        return true;
      }
    }

    return false;
  }

  /**
   * 记住允许某个具体命令
   */
  allowCommand(command: string): void {
    this.allowedCommands.add(command);
  }

  /**
   * 记住允许某个模式
   * @param pattern - 如 "rm *" 或 "npm install *"
   */
  allowPattern(pattern: string): void {
    this.allowedPatterns.add(pattern);
  }

  /**
   * 允许所有操作（危险！）
   */
  setAllowAll(value: boolean): void {
    this.allowAll = value;
  }

  /**
   * 清除所有记忆
   */
  clear(): void {
    this.allowedPatterns.clear();
    this.allowedCommands.clear();
    this.allowAll = false;
  }

  /**
   * 简单的模式匹配
   */
  private matchPattern(pattern: string, text: string): boolean {
    const regexPattern = pattern
      .replace(/[.+^${}()|[\]\\]/g, '\\$&')
      .replace(/\*/g, '.*');
    const regex = new RegExp(`^${regexPattern}$`, 'i');
    return regex.test(text);
  }
}

// 导出单例
export const permissionMemory = new PermissionMemory();
```

## 🔧 用户确认提示实现

### src/permissions/prompt.ts

```typescript
import * as readline from 'readline';
import type { UserConfirmation, PermissionContext } from './types';

/**
 * 显示权限请求并获取用户确认
 */
export async function promptForPermission(
  context: PermissionContext,
  reason: string
): Promise<UserConfirmation> {
  const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
  });

  return new Promise((resolve) => {
    console.log('\n' + '═'.repeat(50));
    console.log('⚠️  权限请求');
    console.log('═'.repeat(50));
    console.log(`工具: ${context.toolName}`);
    console.log(`操作: ${context.operation}`);
    console.log(`原因: ${reason}`);
    console.log('─'.repeat(50));
    console.log('选项:');
    console.log('  [y] 允许本次');
    console.log('  [n] 拒绝');
    console.log('  [a] 允许所有类似操作');
    console.log('  [p] 输入允许的模式');
    console.log('─'.repeat(50));

    rl.question('你的选择 (y/n/a/p): ', (answer) => {
      rl.close();

      const choice = answer.toLowerCase().trim();

      switch (choice) {
        case 'y':
        case 'yes':
          resolve({ type: 'allow' });
          break;
        case 'n':
        case 'no':
          resolve({ type: 'deny' });
          break;
        case 'a':
        case 'all':
          resolve({ type: 'allowAll' });
          break;
        case 'p':
        case 'pattern':
          // 需要额外输入模式
          askForPattern(resolve);
          break;
        default:
          // 默认拒绝
          console.log('无效选择，默认拒绝');
          resolve({ type: 'deny' });
      }
    });
  });
}

/**
 * 询问允许的模式
 */
function askForPattern(
  resolve: (value: UserConfirmation) => void
): void {
  const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
  });

  rl.question('输入要允许的模式（如 "rm *.txt"）: ', (pattern) => {
    rl.close();
    if (pattern.trim()) {
      resolve({ type: 'allowPattern', pattern: pattern.trim() });
    } else {
      resolve({ type: 'deny' });
    }
  });
}

/**
 * 显示权限被拒绝的消息
 */
export function showDenied(reason: string): void {
  console.log('\n' + '═'.repeat(50));
  console.log('🚫 操作被禁止');
  console.log('═'.repeat(50));
  console.log(`原因: ${reason}`);
  console.log('═'.repeat(50) + '\n');
}
```

### src/permissions/index.ts

```typescript
export * from './types';
export * from './rules';
export * from './checker';
export * from './memory';
export * from './prompt';
```

## 🔧 工具集成

### src/tools/BashTool.ts（更新）

```typescript
import { exec } from 'child_process';
import { promisify } from 'util';
import type { Tool, ToolContext, ToolResult } from './types';
import {
  permissionChecker,
  permissionMemory,
  promptForPermission,
  showDenied
} from '../permissions';

const execAsync = promisify(exec);

export const BashTool: Tool = {
  name: 'Bash',

  description: `在shell中执行命令。
- 用于运行终端命令
- 危险操作会请求用户确认
- 某些操作可能被禁止`,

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

    // 1. 检查权限记忆
    if (!permissionMemory.isAllowed(command)) {
      // 2. 检查权限规则
      const check = permissionChecker.checkBashCommand(command);

      if (!check.allowed && !check.needsConfirmation) {
        // 直接禁止
        showDenied(check.reason);
        return {
          success: false,
          output: '',
          error: `操作被禁止: ${check.reason}`
        };
      }

      if (check.needsConfirmation) {
        // 3. 请求用户确认
        const confirmation = await promptForPermission(
          {
            toolName: 'Bash',
            operation: command,
            parameters: { command }
          },
          check.reason
        );

        // 4. 处理用户选择
        switch (confirmation.type) {
          case 'deny':
            return {
              success: false,
              output: '',
              error: '用户拒绝了操作'
            };
          case 'allow':
            permissionMemory.allowCommand(command);
            break;
          case 'allowPattern':
            permissionMemory.allowPattern(confirmation.pattern);
            break;
          case 'allowAll':
            permissionMemory.setAllowAll(true);
            break;
        }
      }
    }

    // 5. 执行命令
    try {
      const { stdout, stderr } = await execAsync(command, {
        cwd: context.workingDirectory,
        timeout: 30000,
        maxBuffer: 1024 * 1024,
        shell: '/bin/bash'
      });

      let output = '';
      if (stdout) output += stdout;
      if (stderr) output += (output ? '\n' : '') + stderr;

      return {
        success: true,
        output: output || '(命令执行成功，无输出)'
      };
    } catch (error: unknown) {
      if (error && typeof error === 'object' && 'killed' in error) {
        const execError = error as { killed: boolean; stdout?: string; stderr?: string; message?: string };
        if (execError.killed) {
          return {
            success: false,
            output: execError.stdout || '',
            error: '命令执行超时（超过30秒）'
          };
        }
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

## 🔄 数据流图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          权限检查流程                                   │
│                                                                         │
│  工具执行请求 (如 Bash: "rm test.txt")                                 │
│       │                                                                 │
│       ▼                                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │              检查权限记忆                                       │    │
│  │  permissionMemory.isAllowed("rm test.txt")                     │    │
│  └────────────────────────────────────────────────────────────────┘    │
│       │                                                                 │
│       ├─── 已允许 ────────────────────────────────→ 执行命令           │
│       │                                                                 │
│       ▼ 未记忆                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │              权限规则检查                                       │    │
│  │  permissionChecker.checkBashCommand("rm test.txt")             │    │
│  │  → 匹配规则 "rm *" → action: "ask"                             │    │
│  └────────────────────────────────────────────────────────────────┘    │
│       │                                                                 │
│       ├─── action: allow ──────────────────────→ 执行命令              │
│       │                                                                 │
│       ├─── action: deny ───────────────────────→ 返回错误              │
│       │                                                                 │
│       ▼ action: ask                                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │              用户确认提示                                       │    │
│  │  ⚠️ 权限请求                                                   │    │
│  │  工具: Bash                                                     │    │
│  │  操作: rm test.txt                                             │    │
│  │  [y] 允许  [n] 拒绝  [a] 允许所有                              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│       │                                                                 │
│       ├─── 用户选择 [y] ───→ 记忆命令 ──→ 执行命令                    │
│       │                                                                 │
│       ├─── 用户选择 [n] ───────────────→ 返回"用户拒绝"              │
│       │                                                                 │
│       ├─── 用户选择 [a] ───→ 记忆allowAll ─→ 执行命令                 │
│       │                                                                 │
│       └─── 用户选择 [p] ───→ 记忆模式 ──→ 执行命令                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

## 🎯 验收标准

1. **安全操作直接执行**
   - ls, pwd, cat 等命令不需要确认

2. **危险操作需要确认**
   - rm, mv 等命令显示确认提示
   - 用户可以选择允许或拒绝

3. **禁止的操作直接拒绝**
   - rm -rf / 直接被拒绝
   - 显示拒绝原因

4. **权限记忆工作正常**
   - 允许后的命令不再询问
   - 允许模式后，匹配的命令不再询问

## 📝 OpenClaw执行步骤

1. **创建权限目录**
   ```bash
   mkdir -p src/permissions
   ```

2. **按顺序创建文件**
   - src/permissions/types.ts
   - src/permissions/rules.ts
   - src/permissions/checker.ts
   - src/permissions/memory.ts
   - src/permissions/prompt.ts
   - src/permissions/index.ts

3. **更新工具文件**
   - 修改 src/tools/BashTool.ts
   - 修改 src/tools/WriteFileTool.ts（类似逻辑）

4. **测试运行**
   ```bash
   bun run src/index.ts
   ```

5. **验证功能**
   - 参考 [TEST.md](./TEST.md)
