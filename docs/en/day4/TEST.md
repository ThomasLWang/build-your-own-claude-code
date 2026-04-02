# Day 4: Test Criteria

## Test Checklist

### Test 1: Context Files Exist
All files in `src/context/` created

### Test 2: TypeScript Compiles
No type errors

### Test 3: Project Type Detection
Run in a directory with package.json
```
You: What type of project is this?
```
Claude mentions "Node.js project"

### Test 4: Git Status Collection
Run in a Git repository
```
You: What's the current Git status?
```
Claude mentions branch, changes

### Test 5: Non-Git Directory
```bash
mkdir /tmp/test-no-git && cd /tmp/test-no-git
my-claude
```
Program works, doesn't crash

### Test 6: Environment Info in System Prompt
```
You: What directory am I in?
You: What tools can you use?
```
Claude answers correctly

### Test 7: Conversation History
```
You: Remember this number: 42
Claude: OK

You: What number did I ask you to remember?
Claude: 42
```

### Test 8: Multi-turn Context
```
You: I'm building a login feature
You: Using JWT
You: Need refresh tokens
You: Summarize my requirements
```
Claude summarizes all requirements

### Test 9: Session Saved
After conversation, exit and check:
```bash
ls ~/.my-claude/sessions/
cat ~/.my-claude/sessions/*.json
```
Session file exists with messages

### Test 10: Session Restored
Start again in same directory:
```
You: What did we discuss before?
```
Claude recalls previous conversation

### Test 11: Long Conversation
Have 30+ turns, program stays stable

### Test 12: Project Overview
```
You: Give me a complete overview of this project
```
Claude summarizes project comprehensively

## Test Results Table

| Test # | Test Name | Pass/Fail | Notes |
|--------|-----------|-----------|-------|
| 1 | Files Exist | ⬜ | |
| 2 | TypeScript | ⬜ | |
| 3 | Project Type | ⬜ | |
| 4 | Git Status | ⬜ | |
| 5 | Non-Git Dir | ⬜ | |
| 6 | Environment | ⬜ | |
| 7 | History | ⬜ | |
| 8 | Multi-turn | ⬜ | |
| 9 | Session Save | ⬜ | |
| 10 | Session Restore | ⬜ | |
| 11 | Long Chat | ⬜ | |
| 12 | Overview | ⬜ | |

## Day 4 Completion

**Must Pass**: Tests 1-9
**After Passing**: Proceed to Day 5
