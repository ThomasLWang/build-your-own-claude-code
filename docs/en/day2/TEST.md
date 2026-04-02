# Day 2: Test Criteria

> This document defines test cases and acceptance criteria for Day 2

## Test Checklist

### Test 1: Tool File Structure

**Purpose**: Ensure all tool files are correctly created

**Steps**:
```bash
ls -la my-claude/src/tools/
```

**Expected Result**:
```
├── index.ts         ✓
├── types.ts         ✓
├── registry.ts      ✓
├── ReadFileTool.ts  ✓
├── WriteFileTool.ts ✓
└── BashTool.ts      ✓
```

**Pass Criteria**: All files exist

---

### Test 2: TypeScript Compilation

**Purpose**: Ensure new code has no type errors

**Steps**:
```bash
cd my-claude
bunx tsc --noEmit
```

**Expected Result**: No output (no errors)

**Pass Criteria**: No type errors

---

### Test 3: ReadFile - Existing File

**Purpose**: Ensure can read files

**Steps**:
```
You: Read the content of package.json
```

**Expected Behavior**:
1. Shows `[Executing tool: ReadFile]`
2. Shows `[Tool succeeded]`
3. Claude describes package.json content

**Pass Criteria**:
- Tool is called
- File content is read
- Claude can describe the content

---

### Test 4: ReadFile - Non-existent File

**Purpose**: Ensure handles missing file

**Steps**:
```
You: Read a file called does-not-exist.txt
```

**Expected Behavior**:
1. Shows `[Executing tool: ReadFile]`
2. Shows `[Tool failed: File not found...]`
3. Claude reports file doesn't exist

**Pass Criteria**:
- No crash
- Returns friendly error message
- Claude correctly understands and conveys error

---

### Test 5: WriteFile - Create New File

**Purpose**: Ensure can create files

**Steps**:
```
You: Create a file called test-day2.txt with content "Hello from Day 2"
```

**Expected Behavior**:
1. Shows `[Executing tool: WriteFile]`
2. Shows `[Tool succeeded]`
3. Claude confirms file created

**Verify**:
```bash
cat test-day2.txt
# Should output: Hello from Day 2
```

**Pass Criteria**:
- File is created
- Content is correct

---

### Test 6: WriteFile - Nested Directory

**Purpose**: Ensure auto-creates parent directories

**Steps**:
```
You: Create file test-dir/nested/file.txt with content "nested file"
```

**Expected Behavior**:
1. Tool succeeds
2. Directories auto-created

**Verify**:
```bash
cat test-dir/nested/file.txt
# Should output: nested file
```

**Pass Criteria**:
- Directories auto-created
- File content correct

---

### Test 7: Bash - Simple Command

**Purpose**: Ensure can execute basic commands

**Steps**:
```
You: Execute the pwd command
```

**Expected Behavior**:
1. Shows `[Executing tool: Bash]`
2. Shows `[Tool succeeded]`
3. Claude reports current directory path

**Pass Criteria**:
- Command executed
- Output correct

---

### Test 8: Bash - ls Command

**Purpose**: Ensure can list directory

**Steps**:
```
You: List all files in the current directory
```

**Expected Behavior**:
1. Claude calls Bash tool to execute ls
2. Shows file list

**Pass Criteria**:
- Shows file list
- Includes our previously created test-day2.txt

---

### Test 9: Bash - Command Failure

**Purpose**: Ensure correctly handles command failure

**Steps**:
```
You: Execute command: cat nonexistent-file-12345.txt
```

**Expected Behavior**:
1. Tool execution fails
2. Claude reports file doesn't exist

**Pass Criteria**:
- No crash
- Returns error message

---

### Test 10: Multiple Tool Calls

**Purpose**: Ensure Claude can combine multiple tools

**Steps**:
```
You: Create a file called hello.js with content console.log("Hello"), then run it
```

**Expected Behavior**:
1. Claude first calls WriteFile to create file
2. Then calls Bash to run `node hello.js`
3. Shows output "Hello"

**Pass Criteria**:
- Both tools called
- Final output shows "Hello"

---

### Test 11: Read and Summarize

**Purpose**: Test tool combined with Claude's understanding

**Steps**:
```
You: Read package.json and tell me what dependencies this project uses
```

**Expected Behavior**:
1. Claude calls ReadFile
2. Claude analyzes and summarizes dependencies

**Pass Criteria**:
- Correctly lists dependencies (should include @anthropic-ai/sdk)

---

### Test 12: Tool Loop Stability

**Purpose**: Ensure multiple tool calls don't cause issues

**Steps**:
Perform 5 consecutive tool operations:
1. Read a file
2. Create a file
3. Execute ls
4. Read the created file
5. Delete file (rm command)

**Pass Criteria**:
- Each operation responds normally
- No memory leaks
- No error accumulation

---

## Test Results Table

| Test # | Test Name | Pass/Fail | Notes |
|--------|-----------|-----------|-------|
| 1 | Tool File Structure | ⬜ | |
| 2 | TypeScript Compile | ⬜ | |
| 3 | ReadFile - Existing | ⬜ | |
| 4 | ReadFile - Non-existent | ⬜ | |
| 5 | WriteFile - New File | ⬜ | |
| 6 | WriteFile - Nested Dir | ⬜ | |
| 7 | Bash - Simple Command | ⬜ | |
| 8 | Bash - ls Command | ⬜ | |
| 9 | Bash - Command Failure | ⬜ | |
| 10 | Multiple Tool Calls | ⬜ | |
| 11 | Read and Summarize | ⬜ | |
| 12 | Tool Loop Stability | ⬜ | |

## Day 2 Completion Criteria

**Must Pass**: Tests 1-10 (all)

**Should Pass**: Tests 11-12

**After Passing**: Proceed to Day 3

---

## Cleanup After Testing

Run these commands to clean up test files:

```bash
rm -f test-day2.txt hello.js
rm -rf test-dir/
```

---

## Common Issue Troubleshooting

### Issue: Tool not being called
**Possible Causes**:
- Tool definition format error
- tools parameter not passed to API

**Check**:
- Confirm `toolRegistry.getDefinitions()` returns correct format
- Confirm API call includes `tools` parameter

### Issue: Tool results not returning to Claude
**Possible Causes**:
- tool_result format error
- tool_use_id mismatch

**Check**:
- Confirm tool_use_id matches original call
- Confirm content field is a string

### Issue: Bash command timeout
**Possible Causes**:
- Command takes too long
- Command waiting for input

**Check**:
- Confirm command doesn't require interactive input
- Consider increasing timeout

### Issue: WriteFile permission error
**Possible Causes**:
- No write permission for directory
- Path points to system directory

**Check**:
- Confirm operating in user-permitted directory
