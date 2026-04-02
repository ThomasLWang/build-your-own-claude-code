# Day 4: 设计文档 - 上下文系统

> 本文档供OpenClaw等AI agent阅读，包含精确的技术规格

## 📋 任务概述

实现上下文系统，让Claude更好地理解用户的工作环境。

### 目标
- 实现系统提示生成器
- 实现项目信息采集
- 实现对话历史管理和压缩
- 实现会话持久化

### 非目标（Day 4不做）
- 多会话切换UI
- 会话搜索
- 上下文窗口优化
- RAG（检索增强生成）

## 📁 项目结构（在Day 3基础上新增）

```
my-claude/
├── src/
│   ├── context/              # 新增：上下文系统
│   │   ├── index.ts         # 导出
│   │   ├── systemPrompt.ts  # 系统提示生成
│   │   ├── projectInfo.ts   # 项目信息采集
│   │   ├── history.ts       # 对话历史管理
│   │   └── session.ts       # 会话持久化
│   ├── api/
│   │   └── claude.ts        # 修改：集成上下文
│   └── cli/
│       └── repl.ts          # 修改：显示项目信息
├── .my-claude/               # 会话存储目录
│   └── sessions/
│       └── {session-id}.json
```

## 📝 类型定义

### src/context/types.ts

```typescript
/**
 * 项目类型
 */
export type ProjectType =
  | 'nodejs'
  | 'python'
  | 'rust'
  | 'go'
  | 'java'
  | 'unknown';

/**
 * Git状态
 */
export interface GitStatus {
  /** 是否是Git仓库 */
  isRepo: boolean;
  /** 当前分支 */
  branch?: string;
  /** 未暂存的改动数 */
  unstaged?: number;
  /** 已暂存的改动数 */
  staged?: number;
  /** 未追踪的文件数 */
  untracked?: number;
  /** 最近提交 */
  lastCommit?: {
    hash: string;
    message: string;
    time: string;
  };
}

/**
 * 项目信息
 */
export interface ProjectInfo {
  /** 项目名称 */
  name?: string;
  /** 项目类型 */
  type: ProjectType;
  /** 根目录 */
  rootDir: string;
  /** 主要文件 */
  mainFiles: string[];
  /** Git状态 */
  git: GitStatus;
  /** 依赖数量 */
  dependencyCount?: number;
  /** 项目描述 */
  description?: string;
}

/**
 * 环境上下文
 */
export interface EnvironmentContext {
  /** 当前工作目录 */
  cwd: string;
  /** 操作系统 */
  os: string;
  /** 当前时间 */
  timestamp: string;
  /** 项目信息 */
  project: ProjectInfo;
}

/**
 * 会话数据
 */
export interface SessionData {
  /** 会话ID */
  id: string;
  /** 创建时间 */
  createdAt: string;
  /** 更新时间 */
  updatedAt: string;
  /** 工作目录 */
  workingDirectory: string;
  /** 对话历史 */
  messages: Array<{
    role: 'user' | 'assistant';
    content: string;
    timestamp: string;
  }>;
  /** 会话摘要（压缩后） */
  summary?: string;
}
```

## 🔧 项目信息采集

### src/context/projectInfo.ts

```typescript
import * as fs from 'fs/promises';
import * as path from 'path';
import { exec } from 'child_process';
import { promisify } from 'util';
import type { ProjectInfo, ProjectType, GitStatus } from './types';

const execAsync = promisify(exec);

/**
 * 采集项目信息
 */
export async function collectProjectInfo(rootDir: string): Promise<ProjectInfo> {
  const [type, mainFiles] = await Promise.all([
    detectProjectType(rootDir),
    findMainFiles(rootDir)
  ]);

  const git = await getGitStatus(rootDir);
  const packageInfo = await getPackageInfo(rootDir, type);

  return {
    name: packageInfo.name,
    type,
    rootDir,
    mainFiles,
    git,
    dependencyCount: packageInfo.dependencyCount,
    description: packageInfo.description
  };
}

/**
 * 检测项目类型
 */
async function detectProjectType(rootDir: string): Promise<ProjectType> {
  const checks: Array<{ file: string; type: ProjectType }> = [
    { file: 'package.json', type: 'nodejs' },
    { file: 'pyproject.toml', type: 'python' },
    { file: 'requirements.txt', type: 'python' },
    { file: 'Cargo.toml', type: 'rust' },
    { file: 'go.mod', type: 'go' },
    { file: 'pom.xml', type: 'java' },
    { file: 'build.gradle', type: 'java' }
  ];

  for (const check of checks) {
    try {
      await fs.access(path.join(rootDir, check.file));
      return check.type;
    } catch {
      // 文件不存在，继续检查下一个
    }
  }

  return 'unknown';
}

/**
 * 查找主要文件
 */
async function findMainFiles(rootDir: string): Promise<string[]> {
  const importantFiles = [
    'README.md',
    'package.json',
    'tsconfig.json',
    'pyproject.toml',
    'Cargo.toml',
    'go.mod',
    'Makefile',
    'Dockerfile',
    '.env.example'
  ];

  const found: string[] = [];

  for (const file of importantFiles) {
    try {
      await fs.access(path.join(rootDir, file));
      found.push(file);
    } catch {
      // 文件不存在
    }
  }

  // 查找源代码目录
  const srcDirs = ['src', 'lib', 'app', 'cmd', 'pkg'];
  for (const dir of srcDirs) {
    try {
      const stat = await fs.stat(path.join(rootDir, dir));
      if (stat.isDirectory()) {
        found.push(`${dir}/`);
      }
    } catch {
      // 目录不存在
    }
  }

  return found;
}

/**
 * 获取Git状态
 */
async function getGitStatus(rootDir: string): Promise<GitStatus> {
  try {
    // 检查是否是Git仓库
    await execAsync('git rev-parse --git-dir', { cwd: rootDir });
  } catch {
    return { isRepo: false };
  }

  const status: GitStatus = { isRepo: true };

  try {
    // 获取当前分支
    const { stdout: branch } = await execAsync(
      'git branch --show-current',
      { cwd: rootDir }
    );
    status.branch = branch.trim();

    // 获取状态统计
    const { stdout: statusOutput } = await execAsync(
      'git status --porcelain',
      { cwd: rootDir }
    );

    const lines = statusOutput.trim().split('\n').filter(Boolean);
    status.unstaged = lines.filter(l => l[1] !== ' ').length;
    status.staged = lines.filter(l => l[0] !== ' ' && l[0] !== '?').length;
    status.untracked = lines.filter(l => l.startsWith('??')).length;

    // 获取最近提交
    const { stdout: logOutput } = await execAsync(
      'git log -1 --format="%H|%s|%cr"',
      { cwd: rootDir }
    );

    if (logOutput.trim()) {
      const [hash, message, time] = logOutput.trim().split('|');
      status.lastCommit = {
        hash: hash.slice(0, 7),
        message,
        time
      };
    }
  } catch {
    // Git命令失败，返回基本状态
  }

  return status;
}

/**
 * 获取包信息
 */
async function getPackageInfo(
  rootDir: string,
  type: ProjectType
): Promise<{ name?: string; description?: string; dependencyCount?: number }> {
  if (type === 'nodejs') {
    try {
      const packagePath = path.join(rootDir, 'package.json');
      const content = await fs.readFile(packagePath, 'utf-8');
      const pkg = JSON.parse(content);

      const depCount =
        Object.keys(pkg.dependencies || {}).length +
        Object.keys(pkg.devDependencies || {}).length;

      return {
        name: pkg.name,
        description: pkg.description,
        dependencyCount: depCount
      };
    } catch {
      // 解析失败
    }
  }

  // 其他项目类型可以添加类似逻辑

  return {};
}

/**
 * 格式化项目信息为文本
 */
export function formatProjectInfo(info: ProjectInfo): string {
  const lines: string[] = [];

  lines.push(`项目: ${info.name || '未知'}`);
  lines.push(`类型: ${formatProjectType(info.type)}`);
  lines.push(`目录: ${info.rootDir}`);

  if (info.mainFiles.length > 0) {
    lines.push(`主要文件: ${info.mainFiles.join(', ')}`);
  }

  if (info.git.isRepo) {
    lines.push(`Git分支: ${info.git.branch || 'unknown'}`);

    const changes: string[] = [];
    if (info.git.staged) changes.push(`${info.git.staged}个已暂存`);
    if (info.git.unstaged) changes.push(`${info.git.unstaged}个未暂存`);
    if (info.git.untracked) changes.push(`${info.git.untracked}个未追踪`);

    if (changes.length > 0) {
      lines.push(`Git状态: ${changes.join(', ')}`);
    }

    if (info.git.lastCommit) {
      lines.push(`最近提交: ${info.git.lastCommit.message} (${info.git.lastCommit.time})`);
    }
  }

  if (info.dependencyCount) {
    lines.push(`依赖数量: ${info.dependencyCount}个`);
  }

  return lines.join('\n');
}

function formatProjectType(type: ProjectType): string {
  const names: Record<ProjectType, string> = {
    nodejs: 'Node.js',
    python: 'Python',
    rust: 'Rust',
    go: 'Go',
    java: 'Java',
    unknown: '未知'
  };
  return names[type];
}
```

## 🔧 系统提示生成

### src/context/systemPrompt.ts

```typescript
import type { EnvironmentContext } from './types';

/**
 * 生成完整的系统提示
 */
export function generateSystemPrompt(context: EnvironmentContext): string {
  return `${ROLE_DEFINITION}

${SAFETY_RULES}

${TOOL_GUIDELINES}

${formatEnvironmentSection(context)}

${BEHAVIOR_GUIDELINES}`;
}

/**
 * 角色定义
 */
const ROLE_DEFINITION = `# 你是谁

你是 My Claude，一个AI编程助手。你运行在用户的终端中，可以帮助用户完成各种编程任务。

你的能力：
- 读取和分析代码文件
- 创建和修改文件
- 执行终端命令
- 理解项目结构和代码逻辑
- 提供编程建议和解决方案`;

/**
 * 安全规则
 */
const SAFETY_RULES = `# 安全规则

你必须遵守以下安全规则：

1. **权限系统**：某些操作需要用户确认，某些操作被禁止
2. **不要执行危险操作**：如删除系统文件、格式化磁盘等
3. **保护敏感信息**：不要输出密码、API密钥等敏感信息
4. **谨慎修改**：在修改文件前，先确认修改内容
5. **解释你的行为**：告诉用户你要做什么，为什么这样做`;

/**
 * 工具使用指南
 */
const TOOL_GUIDELINES = `# 工具使用指南

你有以下工具可用：

1. **ReadFile**：读取文件内容
   - 用于查看代码、配置、文档等
   - 参数：path（文件路径）

2. **WriteFile**：创建或修改文件
   - 用于写入代码、配置等
   - 参数：path（文件路径）、content（内容）

3. **Bash**：执行shell命令
   - 用于运行程序、安装依赖、Git操作等
   - 参数：command（命令）

使用工具时：
- 先说明你要做什么
- 选择合适的工具
- 处理可能的错误
- 总结执行结果`;

/**
 * 格式化环境信息部分
 */
function formatEnvironmentSection(context: EnvironmentContext): string {
  const lines = [
    '# 当前环境',
    '',
    `工作目录: ${context.cwd}`,
    `操作系统: ${context.os}`,
    `当前时间: ${context.timestamp}`
  ];

  const proj = context.project;

  lines.push('');
  lines.push('## 项目信息');
  lines.push('');

  if (proj.name) {
    lines.push(`项目名称: ${proj.name}`);
  }

  lines.push(`项目类型: ${proj.type}`);

  if (proj.mainFiles.length > 0) {
    lines.push(`主要文件: ${proj.mainFiles.slice(0, 5).join(', ')}`);
  }

  if (proj.git.isRepo) {
    lines.push('');
    lines.push('## Git信息');
    lines.push('');
    lines.push(`分支: ${proj.git.branch || 'unknown'}`);

    const changes = [];
    if (proj.git.staged) changes.push(`${proj.git.staged}个已暂存`);
    if (proj.git.unstaged) changes.push(`${proj.git.unstaged}个未暂存`);
    if (proj.git.untracked) changes.push(`${proj.git.untracked}个未追踪`);

    if (changes.length > 0) {
      lines.push(`状态: ${changes.join(', ')}`);
    }
  }

  return lines.join('\n');
}

/**
 * 行为指南
 */
const BEHAVIOR_GUIDELINES = `# 行为指南

1. **简洁回复**：直接回答问题，不要过度解释
2. **代码优先**：能用代码解决的就用代码
3. **确认重要操作**：在执行会产生影响的操作前确认
4. **错误处理**：遇到错误时解释原因并提供解决方案
5. **持续上下文**：记住对话历史，保持连贯性`;
```

## 🔧 对话历史管理

### src/context/history.ts

```typescript
import Anthropic from '@anthropic-ai/sdk';

/**
 * 历史消息
 */
interface HistoryMessage {
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  tokenEstimate?: number;
}

/**
 * 对话历史管理器
 */
export class ConversationHistory {
  private messages: HistoryMessage[] = [];
  private summary: string = '';

  // 配置
  private readonly MAX_MESSAGES = 50;
  private readonly MAX_TOKENS_ESTIMATE = 100000;
  private readonly SUMMARY_THRESHOLD = 30;

  /**
   * 添加消息
   */
  add(role: 'user' | 'assistant', content: string): void {
    this.messages.push({
      role,
      content,
      timestamp: new Date(),
      tokenEstimate: this.estimateTokens(content)
    });

    // 检查是否需要压缩
    if (this.messages.length > this.SUMMARY_THRESHOLD) {
      this.compress();
    }
  }

  /**
   * 获取用于API调用的消息数组
   */
  getMessagesForAPI(): Anthropic.MessageParam[] {
    const result: Anthropic.MessageParam[] = [];

    // 如果有摘要，作为第一条用户消息
    if (this.summary) {
      result.push({
        role: 'user',
        content: `[之前对话的摘要：${this.summary}]\n\n请继续我们的对话。`
      });
      result.push({
        role: 'assistant',
        content: '好的，我记得我们之前的对话。请继续。'
      });
    }

    // 添加最近的消息
    for (const msg of this.messages) {
      result.push({
        role: msg.role,
        content: msg.content
      });
    }

    return result;
  }

  /**
   * 压缩历史（保留最近消息，其余摘要）
   */
  private compress(): void {
    // 保留最近的N条消息
    const keepCount = Math.floor(this.SUMMARY_THRESHOLD / 2);
    const toSummarize = this.messages.slice(0, -keepCount);
    const toKeep = this.messages.slice(-keepCount);

    // 生成摘要（简化版，实际应该用Claude生成）
    this.summary = this.generateSimpleSummary(toSummarize);

    // 只保留最近的消息
    this.messages = toKeep;
  }

  /**
   * 简单摘要生成（生产环境应该用Claude）
   */
  private generateSimpleSummary(messages: HistoryMessage[]): string {
    const topics: string[] = [];

    for (const msg of messages) {
      if (msg.role === 'user' && msg.content.length > 10) {
        // 提取关键词（简化版）
        const firstLine = msg.content.split('\n')[0].slice(0, 100);
        topics.push(firstLine);
      }
    }

    if (topics.length === 0) {
      return '';
    }

    const existingSummary = this.summary ? `${this.summary}; ` : '';
    return existingSummary + `讨论了: ${topics.slice(0, 5).join('; ')}`;
  }

  /**
   * 估算token数量（粗略估计：1个字符≈0.5个token）
   */
  private estimateTokens(text: string): number {
    return Math.ceil(text.length * 0.5);
  }

  /**
   * 获取总token估计
   */
  getTotalTokenEstimate(): number {
    return this.messages.reduce(
      (sum, msg) => sum + (msg.tokenEstimate || 0),
      0
    );
  }

  /**
   * 清空历史
   */
  clear(): void {
    this.messages = [];
    this.summary = '';
  }

  /**
   * 导出为可序列化格式
   */
  export(): { messages: HistoryMessage[]; summary: string } {
    return {
      messages: this.messages,
      summary: this.summary
    };
  }

  /**
   * 从导出数据恢复
   */
  import(data: { messages: HistoryMessage[]; summary: string }): void {
    this.messages = data.messages;
    this.summary = data.summary;
  }
}
```

## 🔧 会话持久化

### src/context/session.ts

```typescript
import * as fs from 'fs/promises';
import * as path from 'path';
import * as os from 'os';
import { randomUUID } from 'crypto';
import type { SessionData } from './types';

/**
 * 会话管理器
 */
export class SessionManager {
  private sessionDir: string;
  private currentSession: SessionData | null = null;

  constructor() {
    // 会话存储在用户目录下
    this.sessionDir = path.join(os.homedir(), '.my-claude', 'sessions');
  }

  /**
   * 初始化会话目录
   */
  async init(): Promise<void> {
    await fs.mkdir(this.sessionDir, { recursive: true });
  }

  /**
   * 创建新会话
   */
  async create(workingDirectory: string): Promise<SessionData> {
    const session: SessionData = {
      id: randomUUID(),
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString(),
      workingDirectory,
      messages: []
    };

    this.currentSession = session;
    await this.save();

    return session;
  }

  /**
   * 加载会话
   */
  async load(sessionId: string): Promise<SessionData | null> {
    try {
      const filePath = this.getSessionPath(sessionId);
      const content = await fs.readFile(filePath, 'utf-8');
      this.currentSession = JSON.parse(content);
      return this.currentSession;
    } catch {
      return null;
    }
  }

  /**
   * 加载最近的会话（同一目录）
   */
  async loadRecent(workingDirectory: string): Promise<SessionData | null> {
    try {
      const files = await fs.readdir(this.sessionDir);
      const sessions: SessionData[] = [];

      for (const file of files) {
        if (!file.endsWith('.json')) continue;

        try {
          const content = await fs.readFile(
            path.join(this.sessionDir, file),
            'utf-8'
          );
          const session: SessionData = JSON.parse(content);

          if (session.workingDirectory === workingDirectory) {
            sessions.push(session);
          }
        } catch {
          // 跳过无效文件
        }
      }

      if (sessions.length === 0) {
        return null;
      }

      // 返回最近的会话
      sessions.sort((a, b) =>
        new Date(b.updatedAt).getTime() - new Date(a.updatedAt).getTime()
      );

      this.currentSession = sessions[0];
      return this.currentSession;
    } catch {
      return null;
    }
  }

  /**
   * 保存当前会话
   */
  async save(): Promise<void> {
    if (!this.currentSession) return;

    this.currentSession.updatedAt = new Date().toISOString();

    const filePath = this.getSessionPath(this.currentSession.id);
    await fs.writeFile(
      filePath,
      JSON.stringify(this.currentSession, null, 2),
      'utf-8'
    );
  }

  /**
   * 添加消息到当前会话
   */
  addMessage(role: 'user' | 'assistant', content: string): void {
    if (!this.currentSession) return;

    this.currentSession.messages.push({
      role,
      content,
      timestamp: new Date().toISOString()
    });
  }

  /**
   * 获取当前会话
   */
  getCurrent(): SessionData | null {
    return this.currentSession;
  }

  /**
   * 列出所有会话
   */
  async listAll(): Promise<SessionData[]> {
    try {
      const files = await fs.readdir(this.sessionDir);
      const sessions: SessionData[] = [];

      for (const file of files) {
        if (!file.endsWith('.json')) continue;

        try {
          const content = await fs.readFile(
            path.join(this.sessionDir, file),
            'utf-8'
          );
          sessions.push(JSON.parse(content));
        } catch {
          // 跳过无效文件
        }
      }

      return sessions.sort((a, b) =>
        new Date(b.updatedAt).getTime() - new Date(a.updatedAt).getTime()
      );
    } catch {
      return [];
    }
  }

  /**
   * 删除会话
   */
  async delete(sessionId: string): Promise<boolean> {
    try {
      const filePath = this.getSessionPath(sessionId);
      await fs.unlink(filePath);
      return true;
    } catch {
      return false;
    }
  }

  private getSessionPath(sessionId: string): string {
    return path.join(this.sessionDir, `${sessionId}.json`);
  }
}

// 导出单例
export const sessionManager = new SessionManager();
```

### src/context/index.ts

```typescript
export * from './types';
export * from './projectInfo';
export * from './systemPrompt';
export * from './history';
export * from './session';
```

## 🔧 API客户端更新

### src/api/claude.ts（更新片段）

```typescript
// 在ClaudeClient类中添加

import { generateSystemPrompt } from '../context/systemPrompt';
import { collectProjectInfo } from '../context/projectInfo';
import { ConversationHistory } from '../context/history';
import type { EnvironmentContext } from '../context/types';

export class ClaudeClient {
  private conversationHistory: ConversationHistory;
  private systemPrompt: string = '';

  constructor(workingDirectory: string = process.cwd()) {
    this.conversationHistory = new ConversationHistory();
    this.toolContext = { workingDirectory };
  }

  /**
   * 初始化上下文
   */
  async initContext(): Promise<void> {
    const projectInfo = await collectProjectInfo(this.toolContext.workingDirectory);

    const envContext: EnvironmentContext = {
      cwd: this.toolContext.workingDirectory,
      os: process.platform,
      timestamp: new Date().toISOString(),
      project: projectInfo
    };

    this.systemPrompt = generateSystemPrompt(envContext);
  }

  /**
   * 调用Claude API（更新版）
   */
  private async callAPI(): Promise<Anthropic.Message> {
    return await this.client.messages.create({
      model: this.MODEL,
      max_tokens: this.MAX_TOKENS,
      system: this.systemPrompt,  // 添加系统提示
      tools: toolRegistry.getDefinitions(),
      messages: this.conversationHistory.getMessagesForAPI()
    });
  }

  // ... 其他方法保持不变
}
```

## 🎯 验收标准

1. **项目信息正确采集**
   - 能检测项目类型
   - 能获取Git状态
   - 能找到主要文件

2. **系统提示正确生成**
   - 包含角色定义
   - 包含环境信息
   - 格式正确

3. **对话历史正常管理**
   - 消息被正确添加
   - 长对话被压缩
   - API调用格式正确

4. **会话能保存和恢复**
   - 会话被保存到文件
   - 能加载之前的会话
   - 消息历史被保留

## 📝 OpenClaw执行步骤

1. **创建目录**
   ```bash
   mkdir -p src/context
   ```

2. **按顺序创建文件**
   - src/context/types.ts
   - src/context/projectInfo.ts
   - src/context/systemPrompt.ts
   - src/context/history.ts
   - src/context/session.ts
   - src/context/index.ts

3. **更新API客户端**

4. **更新REPL入口**

5. **测试运行**
