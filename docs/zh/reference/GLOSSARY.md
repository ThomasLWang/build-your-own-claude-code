# 术语表

> 本文档解释教程中使用的技术术语

## A

### API (Application Programming Interface)
**应用程序接口**。一组定义好的规则，让不同的软件能够互相通信。就像餐厅的菜单——你（程序）通过菜单（API）告诉厨房（服务器）你想要什么。

### ANSI颜色代码
终端中用于显示颜色的特殊字符序列。例如`\x1b[31m`表示红色。

### Anthropic
创建Claude AI的公司。

## B

### Bash
一种Unix/Linux shell（命令行解释器）。在终端中执行命令时通常使用Bash。

### Bun
一个快速的JavaScript/TypeScript运行时，类似于Node.js但更快。本教程使用Bun作为运行环境。

## C

### CLI (Command Line Interface)
**命令行界面**。通过文字命令与程序交互的方式，而不是图形界面。

### Claude
Anthropic开发的AI助手。本教程教你构建一个使用Claude能力的命令行工具。

### Context (上下文)
Claude理解对话所需的背景信息，包括之前的对话历史、当前项目信息等。

## D

### Dependency (依赖)
项目运行所需的外部代码库。例如`@anthropic-ai/sdk`是我们项目的一个依赖。

## E

### Environment Variable (环境变量)
操作系统级别的配置值。例如`ANTHROPIC_API_KEY`用于存储API密钥。

## G

### Git
版本控制系统，用于追踪代码的改动历史。

### Glob
文件匹配模式，使用`*`匹配任意字符。例如`*.txt`匹配所有txt文件。

## H

### Hook
在特定事件发生时自动执行的代码。

## I

### Input Schema
定义工具需要什么参数的结构化描述，使用JSON Schema格式。

## J

### JSON (JavaScript Object Notation)
一种轻量级的数据交换格式，易于人阅读和机器解析。

### JSON Schema
描述JSON数据结构的规范，用于定义工具的参数格式。

## L

### LLM (Large Language Model)
**大语言模型**。像Claude这样的AI模型，能够理解和生成人类语言。

## M

### MCP (Model Context Protocol)
Anthropic定义的协议，用于扩展AI模型的能力。让AI能够连接外部工具和数据源。

### Message (消息)
对话中的单条内容，包含发送者（用户或AI）和内容。

## N

### Node.js
JavaScript运行环境，让JavaScript能在服务器端运行。

### npm
Node.js的包管理器，用于安装和管理依赖。

## P

### Permission (权限)
控制操作是否可以执行的机制。我们的权限系统决定Claude能执行什么操作。

### Prompt (提示)
发送给AI的输入文字。系统提示(System Prompt)是给AI的基础指令。

## R

### REPL (Read-Eval-Print Loop)
**读取-求值-打印循环**。一种交互式编程环境，读取用户输入，执行，显示结果，然后重复。我们的CLI就是一个REPL。

### REST API
一种常见的Web API设计风格，使用HTTP方法（GET, POST等）进行通信。

## S

### SDK (Software Development Kit)
**软件开发工具包**。帮助开发者更容易使用某个服务的代码库。`@anthropic-ai/sdk`是Claude的官方SDK。

### Session (会话)
一次完整的对话交互，从开始到结束。我们可以保存和恢复会话。

### Streaming (流式传输)
数据边生成边传输，而不是等待全部完成。让Claude的回复一个字一个字出现。

### System Prompt (系统提示)
发送给Claude的第一条消息，定义它的角色和行为规则。

## T

### Terminal (终端)
运行命令行程序的应用，如macOS的Terminal、Windows的PowerShell。

### Token
AI模型处理文本的基本单位。大约4个字符等于1个token。

### Tool (工具)
AI可以调用的功能，如读取文件、执行命令。工具让AI能够执行实际操作。

### TypeScript
JavaScript的超集，添加了类型系统。让代码更安全、更易维护。

## U

### UUID (Universally Unique Identifier)
**通用唯一标识符**。用于唯一标识会话等对象的随机字符串。

## W

### Webhook
当特定事件发生时自动发送HTTP请求到指定URL。

### Working Directory
**工作目录**。程序当前操作的文件夹路径。

---

## 常用缩写

| 缩写 | 全称 | 中文 |
|------|------|------|
| API | Application Programming Interface | 应用程序接口 |
| CLI | Command Line Interface | 命令行界面 |
| SDK | Software Development Kit | 软件开发工具包 |
| JSON | JavaScript Object Notation | JavaScript对象表示法 |
| REPL | Read-Eval-Print Loop | 读取-求值-打印循环 |
| LLM | Large Language Model | 大语言模型 |
| MCP | Model Context Protocol | 模型上下文协议 |
| UUID | Universally Unique Identifier | 通用唯一标识符 |
| HTTP | HyperText Transfer Protocol | 超文本传输协议 |
| ANSI | American National Standards Institute | 美国国家标准学会 |

---

## 代码中常见的缩写

| 缩写 | 含义 |
|------|------|
| `cwd` | Current Working Directory (当前工作目录) |
| `env` | Environment (环境) |
| `ctx` | Context (上下文) |
| `msg` | Message (消息) |
| `req` | Request (请求) |
| `res` | Response (响应) |
| `err` | Error (错误) |
| `fn` | Function (函数) |
| `cb` | Callback (回调) |
| `args` | Arguments (参数) |
| `opts` | Options (选项) |
| `cfg` | Config/Configuration (配置) |
