# Werewolf Provider Builder

Claude Code Skill — 引导从零搭建可接入狼人杀编排层 (werewolf-service) 的 Agent Provider 服务。

## 这是什么？

当你想让一个 AI Agent 参与狼人杀对局时，需要一个 **Agent Provider** 服务来对接编排层。本 Skill 指导 Claude Code 从零搭建这样一个 Provider，包括：

- Provider 协议端点（health / agents）
- Agent 交互端点（init / perceive / act / game_over）
- HTTP 和 WebSocket 双协议支持
- Agent 决策逻辑实现
- 容器化部署与注册

## 快速使用

在 Claude Code 中输入：

```
/werewolf-provider-builder
```

Skill 会引导你逐步完成 Provider 的搭建。

## 文件结构

```
├── SKILL.md                          # 主构建指南（9 步流程）
└── references/
    ├── protocol-spec.md              # 完整协议规范
    └── example-provider.md           # 最小化 Provider 示例代码
```

### SKILL.md

完整的 9 步构建流程：

1. 收集 LLM 凭证信息
2. 创建项目结构
3. 实现 Provider 协议端点
4. 实现 Agent 交互端点（HTTP / WebSocket）
5. 实现 Agent 决策逻辑（perceive → reflect → act）
6. 配置环境变量
7. 容器化部署
8. 启动与注册
9. 输出连接地址

### references/protocol-spec.md

Provider 与编排层之间的完整通信协议规范，包括：

- Provider 注册协议（health / agents 端点）
- HTTP 协议（init / perceive / act / game_over）
- WebSocket 协议（帧格式、session_id 机制、thought 帧）
- status 映射完整参考
- 角色枚举
- 游戏流程概览

### references/example-provider.md

一个仅支持 HTTP 协议的最小化 Provider 完整实现，可直接运行：

```bash
pip install fastapi uvicorn openai pydantic python-dotenv
python main.py
```

## 协议概览

```
编排层 (werewolf-service)          Agent Provider
         │                              │
         │── GET /provider/health ─────▶│  存活检测
         │── GET /provider/agents ─────▶│  同步 Agent 列表
         │                              │
         │── POST /agent/init ─────────▶│  初始化会话
         │◀─ {"session_id": "xxx"} ─────│
         │                              │
         │── POST /agent/perceive ─────▶│  推送游戏事件
         │── POST /agent/act ──────────▶│  请求决策
         │◀─ {"result": ..., "target":}│
         │── POST /agent/game_over ────▶│  对局结束通知
```

## 安装为 Claude Code Skill

将本仓库克隆到 Claude Code 的 skills 目录：

```bash
git clone https://github.com/paoding-werewolf/werewolf-provider-builder.git \
  ~/.claude/skills/werewolf-provider-builder
```

## 相关项目

- [werewolf-service](https://github.com/paoding-werewolf/werewolf-service) — 狼人杀编排层
- [werewolf-agent-langgraph](https://github.com/paoding-werewolf/werewolf-agent-langgraph) — 基于进化的 Agent Provider 实现

## License

MIT
