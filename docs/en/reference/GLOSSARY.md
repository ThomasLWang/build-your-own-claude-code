# Glossary

> Technical terms used in this tutorial

## A

### API (Application Programming Interface)
A set of rules that allows different software to communicate. Like a restaurant menu - you (program) tell the waiter (API) what you want, they bring food from the kitchen (server).

### ANSI Color Codes
Special character sequences for displaying colors in terminal. Example: `\x1b[31m` = red.

### Anthropic
The company that created Claude AI.

## B

### Bash
A Unix/Linux shell (command line interpreter). Used when executing commands in terminal.

### Bun
A fast JavaScript/TypeScript runtime, similar to Node.js but faster. This tutorial uses Bun.

## C

### CLI (Command Line Interface)
Interacting with programs through text commands, rather than graphical interface.

### Claude
Anthropic's AI assistant. This tutorial teaches you to build a tool using Claude's capabilities.

### Context
Background information Claude needs to understand conversations - chat history, project info, etc.

## L

### LLM (Large Language Model)
AI models like Claude that can understand and generate human language.

## M

### MCP (Model Context Protocol)
Protocol defined by Anthropic to extend AI model capabilities with external tools and data sources.

### Message
Single piece of content in a conversation, with sender (user or AI) and content.

## P

### Permission
Mechanism controlling whether operations can be executed. Our permission system decides what Claude can do.

### Prompt
Text input sent to AI. System Prompt is foundational instructions for the AI.

## R

### REPL (Read-Eval-Print Loop)
Interactive programming environment that reads input, executes, prints result, repeats. Our CLI is a REPL.

## S

### SDK (Software Development Kit)
Code library to help developers use a service more easily. `@anthropic-ai/sdk` is Claude's official SDK.

### Session
Complete conversation interaction from start to end. We can save and restore sessions.

### Streaming
Data transmitted as it's generated, rather than waiting for completion. Makes Claude's response appear character by character.

### System Prompt
First message sent to Claude defining its role and behavior rules.

## T

### Terminal
Application that runs command line programs, like macOS Terminal or Windows PowerShell.

### Token
Basic unit AI models use to process text. Roughly 4 characters ≈ 1 token.

### Tool
Function that AI can call, like reading files or executing commands. Tools let AI perform actual operations.

### TypeScript
Superset of JavaScript with a type system. Makes code safer and more maintainable.

---

## Common Abbreviations

| Abbrev | Full Name | Description |
|--------|-----------|-------------|
| API | Application Programming Interface | Software communication interface |
| CLI | Command Line Interface | Text-based interface |
| SDK | Software Development Kit | Development helper library |
| JSON | JavaScript Object Notation | Data format |
| REPL | Read-Eval-Print Loop | Interactive loop |
| LLM | Large Language Model | AI language model |
| MCP | Model Context Protocol | Tool extension protocol |

## Code Abbreviations

| Abbrev | Meaning |
|--------|---------|
| `cwd` | Current Working Directory |
| `env` | Environment |
| `ctx` | Context |
| `msg` | Message |
| `req` | Request |
| `res` | Response |
| `err` | Error |
| `fn` | Function |
| `cb` | Callback |
| `args` | Arguments |
| `opts` | Options |
| `cfg` | Config |
