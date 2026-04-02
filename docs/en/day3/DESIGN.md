# Day 3: Design Document - Permission System

> Technical specifications for OpenClaw

## Task Overview

Implement permission system to ensure safety checks before tool execution.

### Goals
- Implement permission rules engine
- Implement user confirmation interaction
- Implement permission memory (allow list)
- Integrate into tool execution flow

### Non-Goals
- AI classifier
- Filesystem permission checks
- Sandbox execution
- Audit logging

## Project Structure

```
my-claude/
├── src/
│   ├── permissions/           # New: permission system
│   │   ├── index.ts          # Exports
│   │   ├── types.ts          # Type definitions
│   │   ├── rules.ts          # Permission rules
│   │   ├── checker.ts        # Permission checker
│   │   ├── prompt.ts         # User confirmation prompt
│   │   └── memory.ts         # Permission memory
│   ├── tools/
│   │   ├── BashTool.ts       # Modified: add permission check
│   │   └── WriteFileTool.ts  # Modified: add permission check
```

## Key Type Definitions

### src/permissions/types.ts

```typescript
export type PermissionAction = 'allow' | 'ask' | 'deny';

export interface PermissionRule {
  pattern: string;
  action: PermissionAction;
  reason: string;
  priority?: number;
}

export interface PermissionCheckResult {
  allowed: boolean;
  needsConfirmation: boolean;
  reason: string;
  matchedRule?: PermissionRule;
}

export type UserConfirmation =
  | { type: 'allow' }
  | { type: 'deny' }
  | { type: 'allowPattern'; pattern: string }
  | { type: 'allowAll' };
```

## Key Modules

### Permission Rules (rules.ts)

Define rules for different commands:

```typescript
export const bashRules: PermissionRule[] = [
  // Forbidden (highest priority)
  { pattern: 'rm -rf /', action: 'deny', reason: 'Deletes entire filesystem', priority: 1000 },

  // Need confirmation
  { pattern: 'rm *', action: 'ask', reason: 'Delete operation', priority: 100 },
  { pattern: 'npm install *', action: 'ask', reason: 'Installs packages', priority: 100 },

  // Safe (allow)
  { pattern: 'ls *', action: 'allow', reason: 'List files', priority: 50 },
  { pattern: 'cat *', action: 'allow', reason: 'Read file', priority: 50 },
];
```

### Permission Checker (checker.ts)

```typescript
export class PermissionChecker {
  checkBashCommand(command: string): PermissionCheckResult {
    // 1. Try to match rules (sorted by priority)
    // 2. Check dangerous keywords if no match
    // 3. Default: needs confirmation
  }
}
```

### Permission Memory (memory.ts)

```typescript
export class PermissionMemory {
  private allowedPatterns: Set<string> = new Set();
  private allowedCommands: Set<string> = new Set();
  private allowAll = false;

  isAllowed(command: string): boolean { ... }
  allowCommand(command: string): void { ... }
  allowPattern(pattern: string): void { ... }
}
```

### User Prompt (prompt.ts)

```typescript
export async function promptForPermission(
  context: PermissionContext,
  reason: string
): Promise<UserConfirmation> {
  // Show permission dialog
  // [y] Allow once
  // [n] Deny
  // [a] Allow all
  // [p] Allow pattern
}
```

## Tool Integration

Update BashTool.ts to check permissions before execution:

```typescript
async execute(input, context): Promise<ToolResult> {
  const command = input.command as string;

  // 1. Check permission memory
  if (!permissionMemory.isAllowed(command)) {
    // 2. Check permission rules
    const check = permissionChecker.checkBashCommand(command);

    if (!check.allowed && !check.needsConfirmation) {
      return { success: false, error: `Forbidden: ${check.reason}` };
    }

    if (check.needsConfirmation) {
      // 3. Ask user
      const confirmation = await promptForPermission(...);
      // 4. Handle user choice
      if (confirmation.type === 'deny') {
        return { success: false, error: 'User denied operation' };
      }
      // Remember permission based on choice
    }
  }

  // 5. Execute command
  ...
}
```

## Acceptance Criteria

1. Safe commands execute without confirmation
2. Dangerous commands show confirmation prompt
3. Forbidden commands are directly denied
4. Permission memory works correctly

## OpenClaw Execution Steps

1. Create `src/permissions/` directory
2. Create all permission files
3. Update BashTool.ts and WriteFileTool.ts
4. Test with [TEST.md](./TEST.md)
