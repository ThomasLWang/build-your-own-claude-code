# Day 5: Test Criteria

## Test Checklist

### Test 1: New Files Exist
`src/cli/ui.ts`, `src/cli/commands.ts` created

### Test 2: TypeScript Compiles
No type errors

### Test 3: Startup Banner
Program shows colored banner with project info

### Test 4: Colors Display
- User prompt: green
- Claude prefix: cyan
- Errors: red

### Test 5: Streaming Output
```
You: Tell me a joke
```
Text appears character by character, not all at once

### Test 6: /help Command
```
You: /help
```
Shows all available commands with descriptions

### Test 7: /clear Command
```
You: /clear
```
Clears conversation, screen cleared

### Test 8: /history Command
```
You: Hello
You: How are you
You: /history
```
Shows previous messages

### Test 9: /status Command
```
You: /status
```
Shows project and Git information

### Test 10: /exit Command
```
You: /exit
```
Shows goodbye message, program exits

### Test 11: Unknown Command
```
You: /unknown
```
Shows "Unknown command" message

### Test 12: Command Aliases
```
You: /h    (same as /help)
You: /q    (same as /exit)
```
Aliases work

### Test 13: Tool Execution Display
```
You: Read package.json
```
Shows `🔧 Executing: ReadFile` with color

### Test 14: Network Error
Disconnect network, send message
- Shows friendly error
- Program doesn't crash
- Can continue

### Test 15: Code Block Display
Ask Claude to write code
- Code has borders/formatting

### Test 16: Stability
10+ turns including commands and tools
- All work correctly

## Test Results Table

| Test # | Test Name | Pass/Fail | Notes |
|--------|-----------|-----------|-------|
| 1 | Files Exist | ⬜ | |
| 2 | TypeScript | ⬜ | |
| 3 | Banner | ⬜ | |
| 4 | Colors | ⬜ | |
| 5 | Streaming | ⬜ | |
| 6 | /help | ⬜ | |
| 7 | /clear | ⬜ | |
| 8 | /history | ⬜ | |
| 9 | /status | ⬜ | |
| 10 | /exit | ⬜ | |
| 11 | Unknown Cmd | ⬜ | |
| 12 | Aliases | ⬜ | |
| 13 | Tool Display | ⬜ | |
| 14 | Error Handle | ⬜ | |
| 15 | Code Block | ⬜ | |
| 16 | Stability | ⬜ | |

## Day 5 Completion

**Must Pass**: Tests 1-12

**After Passing**: Project Complete! 🎉

## Final Checklist

After all 5 days:

### Core Features
- [ ] Can chat with Claude
- [ ] Can execute tools
- [ ] Has permission control
- [ ] Has project context
- [ ] Has streaming output

### User Experience
- [ ] Beautiful UI
- [ ] Command system works
- [ ] Friendly errors
- [ ] Sessions save/restore

### Code Quality
- [ ] TypeScript compiles
- [ ] Clear structure
- [ ] Good types

**Congratulations! You've built your own Claude Code!** 🎉
