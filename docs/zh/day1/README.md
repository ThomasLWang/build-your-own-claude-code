# Day 1: 最小对话框架

> 目标：创建一个能在终端里和Claude对话的程序

## 🎯 今天要做什么？

构建一个最基础的CLI程序，它能：
1. 接收你在终端输入的文字
2. 发送给Claude API
3. 把Claude的回复显示出来

就像这样：
```
$ my-claude
你: 你好！
Claude: 你好！有什么我可以帮助你的吗？
你: 1+1等于几？
Claude: 1+1等于2。
```

## 🧠 原理解释（通俗版）

### 什么是API？

想象你去餐厅吃饭：
- **你**：顾客
- **服务员**：API
- **厨房**：Claude的大脑

你不需要进厨房，只需要告诉服务员你想吃什么，服务员会把菜端给你。

API就是这个"服务员"——它接收你的请求，转给Claude处理，再把结果返回给你。

### 什么是CLI？

CLI = Command Line Interface = 命令行界面

就是那个黑黑的窗口，你可以在里面打字输入命令。

我们要做的就是一个运行在这个黑窗口里的程序。

### 对话是怎么工作的？

```
┌─────────────────────────────────────────────────────────────┐
│  你的电脑                          Anthropic的服务器        │
│                                                              │
│  ┌──────────┐                      ┌──────────────┐         │
│  │ 你的程序  │ ──── HTTP请求 ────→ │  Claude API  │         │
│  │          │                      │              │         │
│  │          │ ←─── HTTP响应 ────── │  (Claude)    │         │
│  └──────────┘                      └──────────────┘         │
│                                                              │
│  请求内容：                        响应内容：                │
│  {                                 {                         │
│    "model": "claude-xxx",            "content": [            │
│    "messages": [                       {                     │
│      {"role": "user",                    "type": "text",     │
│       "content": "你好"}                  "text": "你好！"   │
│    ]                                   }                     │
│  }                                   ]                       │
│                                    }                         │
└─────────────────────────────────────────────────────────────┘
```

### 消息的格式

Claude使用"消息"来对话，每条消息有两个关键信息：
- **role**（角色）：谁说的？是"user"（用户）还是"assistant"（Claude）
- **content**（内容）：说了什么？

对话历史就是一个消息列表：
```
[
  { role: "user", content: "你好" },
  { role: "assistant", content: "你好！有什么我可以帮你的？" },
  { role: "user", content: "今天天气怎么样？" },
  { role: "assistant", content: "抱歉，我无法获取实时天气信息..." }
]
```

## 📦 我们需要什么？

### 技术栈选择

| 组件 | 选择 | 为什么 |
|------|------|--------|
| 运行时 | Bun | 比Node.js更快，内置TypeScript支持 |
| 语言 | TypeScript | 类型安全，OpenClaw更容易理解 |
| API客户端 | @anthropic-ai/sdk | 官方SDK，最稳定 |
| 输入处理 | readline | Node.js内置，简单够用 |

### 项目结构

```
my-claude/
├── package.json          # 项目配置
├── tsconfig.json         # TypeScript配置
├── src/
│   ├── index.ts         # 入口文件
│   ├── api/
│   │   └── claude.ts    # Claude API调用
│   └── cli/
│       └── repl.ts      # 命令行交互
└── .env                  # 环境变量（API Key）
```

## 🔧 核心代码逻辑

### 主循环

```
程序启动
    ↓
┌─→ 等待用户输入
│       ↓
│   用户输入了什么？
│       ↓
│   是"exit"或"quit"？ ─── 是 ───→ 退出程序
│       ↓ 否
│   把用户输入加到对话历史
│       ↓
│   调用Claude API
│       ↓
│   把Claude的回复加到对话历史
│       ↓
│   显示Claude的回复
│       ↓
└───────┘
```

### API调用流程

```
sendMessage(userMessage)
    ↓
构建请求体 {
  model: "claude-sonnet-4-20250514",
  max_tokens: 4096,
  messages: conversationHistory
}
    ↓
发送POST请求到 https://api.anthropic.com/v1/messages
    ↓
解析响应
    ↓
返回Claude的回复文本
```

## 🏁 今天结束后

你应该有一个能运行的程序：

```bash
# 安装依赖
cd my-claude
bun install

# 设置API Key
export ANTHROPIC_API_KEY="your-key-here"

# 运行
bun run src/index.ts
```

然后就可以和Claude对话了！

## ➡️ 下一步

- 阅读 [DESIGN.md](./DESIGN.md) 了解详细的技术设计
- 阅读 [TEST.md](./TEST.md) 了解如何验证你的实现

准备好后，让OpenClaw开始编写代码吧！

---

[← 返回目录](../README.md) | [Day 2: 工具系统 →](../day2/README.md)
