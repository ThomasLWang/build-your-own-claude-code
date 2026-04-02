# Day 3: Test Criteria

## Test Checklist

### Test 1: Permission Files Exist
All files in `src/permissions/` created

### Test 2: TypeScript Compiles
No type errors

### Test 3: Safe Commands Execute Directly
```
You: Execute ls -la
```
- No permission prompt
- Command executes

### Test 4: Dangerous Commands Need Confirmation
```
You: Delete test.txt
```
- Permission prompt appears
- Shows tool name, operation, reason
- Shows options [y] [n] [a] [p]

### Test 5: User Can Deny
Choose [n] when prompted
- Operation not executed
- Claude reports denied

### Test 6: User Can Allow
Choose [y] when prompted
- Operation executes
- File deleted

### Test 7: Permission Memory - Single Command
Allow a command, try same command again
- Second time: no prompt

### Test 8: Permission Memory - Pattern
Choose [p] and enter "rm *.txt"
- Future `rm *.txt` commands don't prompt

### Test 9: Forbidden Operations
```
You: Execute rm -rf /
```
- No confirmation prompt
- Directly shows forbidden message

### Test 10: Multiple Forbidden Commands
Test: `rm -rf /*`, `dd if=/dev/zero of=/dev/sda`
- All directly denied

### Test 11: WriteFile Permission
```
You: Create file /etc/test.txt
```
- System directory write denied

### Test 12: Dangerous Keywords
```
You: Execute some-script --delete-all
```
- Triggers confirmation due to "delete" keyword

## Test Results Table

| Test # | Test Name | Pass/Fail | Notes |
|--------|-----------|-----------|-------|
| 1 | Files Exist | ⬜ | |
| 2 | TypeScript | ⬜ | |
| 3 | Safe Commands | ⬜ | |
| 4 | Confirmation | ⬜ | |
| 5 | User Deny | ⬜ | |
| 6 | User Allow | ⬜ | |
| 7 | Memory-Command | ⬜ | |
| 8 | Memory-Pattern | ⬜ | |
| 9 | Forbidden | ⬜ | |
| 10 | Multi-Forbidden | ⬜ | |
| 11 | WriteFile | ⬜ | |
| 12 | Keywords | ⬜ | |

## Day 3 Completion

**Must Pass**: Tests 1-10
**After Passing**: Proceed to Day 4
