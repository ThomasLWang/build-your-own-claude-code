# Day 1: Test Criteria

> This document defines test cases and acceptance criteria for Day 1

## Test Checklist

### Test 1: Project Structure Verification

**Purpose**: Ensure project files are correctly created

**Steps**:
```bash
ls -la my-claude/
ls -la my-claude/src/
ls -la my-claude/src/api/
ls -la my-claude/src/cli/
ls -la my-claude/src/types/
```

**Expected Result**:
```
my-claude/
├── package.json         ✓ exists
├── tsconfig.json        ✓ exists
├── src/
│   ├── index.ts        ✓ exists
│   ├── api/
│   │   └── claude.ts   ✓ exists
│   ├── cli/
│   │   └── repl.ts     ✓ exists
│   └── types/
│       └── message.ts  ✓ exists
```

**Pass Criteria**: All files exist

---

### Test 2: Dependencies Installed

**Purpose**: Ensure dependencies are correctly installed

**Steps**:
```bash
cd my-claude
bun install
```

**Expected Result**:
- No errors
- `node_modules` directory created
- `bun.lockb` file created

**Verify**:
```bash
bun pm ls | grep anthropic
```

**Pass Criteria**: Shows @anthropic-ai/sdk version

---

### Test 3: TypeScript Compilation

**Purpose**: Ensure code has no type errors

**Steps**:
```bash
cd my-claude
bunx tsc --noEmit
```

**Expected Result**:
- No output (no errors)
- Exit code 0

**Pass Criteria**: No type errors

---

### Test 4: Startup Without API Key

**Purpose**: Ensure friendly prompt when API Key is missing

**Steps**:
```bash
cd my-claude
unset ANTHROPIC_API_KEY
bun run src/index.ts
```

**Expected Result**:
```
❌ Error: Please set ANTHROPIC_API_KEY environment variable
Example: export ANTHROPIC_API_KEY="sk-ant-..."
```

**Pass Criteria**:
- Clear error message shown
- No stack trace
- Exit code 1

---

### Test 5: Normal Startup

**Purpose**: Ensure program starts and shows welcome message

**Steps**:
```bash
cd my-claude
export ANTHROPIC_API_KEY="your-real-key"
bun run src/index.ts
```

**Expected Result**:
```
══════════════════════════════════════════════════
  My Claude - Your AI Assistant
  Type exit or quit to leave
══════════════════════════════════════════════════

You:
```

**Pass Criteria**:
- Welcome message shown
- Input prompt `You: ` displayed
- Cursor waiting for input

---

### Test 6: Basic Conversation

**Purpose**: Ensure can send message and receive response

**Steps**:
```
You: Hello
```

**Expected Result**:
```
Claude: Hello! How can I help you?
```
(Exact response may vary)

**Pass Criteria**:
- Claude's response is displayed
- Response is meaningful text
- No errors

---

### Test 7: Conversation Context Maintained

**Purpose**: Ensure Claude remembers previous conversation

**Steps**:
```
You: My name is John
Claude: Nice to meet you, John...

You: What's my name?
Claude: Your name is John.
```

**Expected Result**:
- Claude correctly says "John" in second response

**Pass Criteria**:
- Conversation history correctly passed
- Claude can reference earlier information

---

### Test 8: Exit Command Works

**Purpose**: Ensure exit command terminates properly

**Steps**:
```
You: exit
```

**Expected Result**:
```
Goodbye! 👋
```
Program exits

**Pass Criteria**:
- Exit message shown
- Program terminates normally (exit code 0)

---

### Test 9: Quit Command Works

**Purpose**: Ensure quit command also exits

**Steps**:
```
You: quit
```

**Expected Result**:
```
Goodbye! 👋
```
Program exits

**Pass Criteria**: Same as Test 8

---

### Test 10: Ctrl+C Exits

**Purpose**: Ensure Ctrl+C exits gracefully

**Steps**:
1. Program is running
2. Press Ctrl+C

**Expected Result**:
- Exit message shown
- Program terminates normally

**Pass Criteria**:
- No stack trace
- Clean exit

---

### Test 11: Empty Input Handling

**Purpose**: Ensure empty input doesn't cause errors

**Steps**:
```
You:
You:
You: Hello
```

**Expected Result**:
- Empty inputs ignored
- Continue showing input prompt
- Valid input processed normally

**Pass Criteria**:
- Don't send empty messages to API
- Program doesn't crash

---

### Test 12: Long Conversation

**Purpose**: Ensure multiple turns are stable

**Steps**:
Have at least 5 turns of conversation

**Expected Result**:
- Each turn responds normally
- Conversation history accumulates

**Pass Criteria**:
- No memory errors
- No API errors

---

## Test Results Table

| Test # | Test Name | Pass/Fail | Notes |
|--------|-----------|-----------|-------|
| 1 | Project Structure | ⬜ | |
| 2 | Dependencies | ⬜ | |
| 3 | TypeScript Compile | ⬜ | |
| 4 | No API Key | ⬜ | |
| 5 | Normal Startup | ⬜ | |
| 6 | Basic Conversation | ⬜ | |
| 7 | Context Maintained | ⬜ | |
| 8 | Exit Command | ⬜ | |
| 9 | Quit Command | ⬜ | |
| 10 | Ctrl+C Exit | ⬜ | |
| 11 | Empty Input | ⬜ | |
| 12 | Long Conversation | ⬜ | |

## Day 1 Completion Criteria

**Must Pass**: Tests 1-10 (all)

**Should Pass**: Tests 11-12

**After Passing**: Proceed to Day 2

---

## Common Issue Troubleshooting

### Issue: API Key Error
```
Error: 401 Unauthorized
```
**Solution**: Confirm API Key is correct and not expired

### Issue: Network Connection Failed
```
Error: fetch failed
```
**Solution**: Check network connection, may need proxy

### Issue: Type Errors
```
error: Type 'xxx' is not assignable to type 'yyy'
```
**Solution**: Check type definitions match Anthropic SDK version

### Issue: Module Not Found
```
Cannot find module './api/claude'
```
**Solution**: Check file paths and import statements
