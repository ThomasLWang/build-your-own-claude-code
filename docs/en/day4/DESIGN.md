# Day 4: Design Document - Context System

> Technical specifications for OpenClaw

## Task Overview

Implement context system for better project understanding.

### Goals
- System prompt generator
- Project info collector
- Conversation history management
- Session persistence

## Project Structure

```
my-claude/
├── src/
│   ├── context/              # New: context system
│   │   ├── index.ts
│   │   ├── types.ts          # Type definitions
│   │   ├── projectInfo.ts    # Project info collector
│   │   ├── systemPrompt.ts   # System prompt generator
│   │   ├── history.ts        # Conversation history
│   │   └── session.ts        # Session persistence
```

## Key Types

### src/context/types.ts

```typescript
export type ProjectType = 'nodejs' | 'python' | 'rust' | 'go' | 'java' | 'unknown';

export interface GitStatus {
  isRepo: boolean;
  branch?: string;
  unstaged?: number;
  staged?: number;
  untracked?: number;
}

export interface ProjectInfo {
  name?: string;
  type: ProjectType;
  rootDir: string;
  mainFiles: string[];
  git: GitStatus;
}

export interface SessionData {
  id: string;
  createdAt: string;
  updatedAt: string;
  workingDirectory: string;
  messages: Array<{ role: string; content: string; timestamp: string }>;
}
```

## Key Modules

### Project Info (projectInfo.ts)

```typescript
export async function collectProjectInfo(rootDir: string): Promise<ProjectInfo> {
  const type = await detectProjectType(rootDir);   // Check package.json, etc.
  const mainFiles = await findMainFiles(rootDir);  // README, src/, etc.
  const git = await getGitStatus(rootDir);         // Branch, changes
  return { type, rootDir, mainFiles, git };
}

async function detectProjectType(rootDir: string): Promise<ProjectType> {
  // Check for package.json → nodejs
  // Check for pyproject.toml → python
  // Check for Cargo.toml → rust
  // etc.
}

async function getGitStatus(rootDir: string): Promise<GitStatus> {
  // Run: git rev-parse --git-dir
  // Run: git branch --show-current
  // Run: git status --porcelain
}
```

### System Prompt (systemPrompt.ts)

```typescript
export function generateSystemPrompt(context: EnvironmentContext): string {
  return `${ROLE_DEFINITION}

${SAFETY_RULES}

${TOOL_GUIDELINES}

# Current Environment
Working directory: ${context.cwd}
Project: ${context.project.name} (${context.project.type})
Git branch: ${context.project.git.branch}

${BEHAVIOR_GUIDELINES}`;
}
```

### Conversation History (history.ts)

```typescript
export class ConversationHistory {
  private messages: HistoryMessage[] = [];
  private summary: string = '';

  add(role: 'user' | 'assistant', content: string): void {
    this.messages.push({ role, content, timestamp: new Date() });
    if (this.messages.length > 30) this.compress();
  }

  getMessagesForAPI(): Anthropic.MessageParam[] {
    // Include summary if exists, then recent messages
  }

  private compress(): void {
    // Keep recent 15 messages
    // Summarize older ones
  }
}
```

### Session Manager (session.ts)

```typescript
export class SessionManager {
  private sessionDir = '~/.my-claude/sessions';

  async create(workingDirectory: string): Promise<SessionData> { ... }
  async load(sessionId: string): Promise<SessionData | null> { ... }
  async loadRecent(workingDirectory: string): Promise<SessionData | null> { ... }
  async save(): Promise<void> { ... }
}
```

## API Client Updates

```typescript
export class ClaudeClient {
  private conversationHistory: ConversationHistory;
  private systemPrompt: string = '';

  async initContext(): Promise<void> {
    const projectInfo = await collectProjectInfo(process.cwd());
    this.systemPrompt = generateSystemPrompt({
      cwd: process.cwd(),
      os: process.platform,
      timestamp: new Date().toISOString(),
      project: projectInfo
    });
  }

  private async callAPI(): Promise<Anthropic.Message> {
    return await this.client.messages.create({
      model: this.MODEL,
      max_tokens: this.MAX_TOKENS,
      system: this.systemPrompt,  // Add system prompt
      tools: toolRegistry.getDefinitions(),
      messages: this.conversationHistory.getMessagesForAPI()
    });
  }
}
```

## Acceptance Criteria

1. Project info correctly collected
2. System prompt correctly generated
3. Conversation history properly managed
4. Sessions can save and restore

## OpenClaw Execution Steps

1. Create `src/context/` directory
2. Create all context files
3. Update API client
4. Update REPL entry
5. Test with [TEST.md](./TEST.md)
