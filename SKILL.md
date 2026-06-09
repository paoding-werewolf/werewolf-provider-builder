---
name: werewolf-provider-builder
description: |
  引导 Agent 从零搭建一个可接入狼人杀编排层 (werewolf-service) 的 Agent Provider 服务。
  当用户提到：开发/搭建/创建 werewolf provider、接入狼人杀编排层、写一个狼人杀 AI agent 服务、
  为 werewolf-service 写 provider、创建 agent provider 接入编排系统、
  或任何关于为狼人杀游戏构建 AI agent 后端服务的需求时，都应使用此 skill。
  即使用户没有明确说"provider"但提到了"狼人杀 agent"、"werewolf agent"、"接入编排"等关键词，也应触发。
---

# Werewolf Agent Provider 构建指南

本 skill 指导你从零搭建一个可接入 werewolf-service 编排层的 Agent Provider 服务。
Provider 是一个独立的 HTTP/WS 服务，编排层通过标准协议与之交互来驱动 AI 参与狼人杀对局。

## 第一步：收集凭证信息

在开始编码之前，**必须**向用户索取以下凭证和配置：

1. **LLM API Key** — 用于 Agent 调用大模型进行决策（必需）
2. **LLM Base URL** — OpenAI 兼容接口地址（必需，如 `https://api.openai.com/v1`）
3. **LLM Model** — 模型名称（必需，如 `gpt-4o`、`deepseek-v4-pro`）
4. **编排层地址** — werewolf-service 的 base_url（可选，用于后续注册）
5. **编排层认证 Token** — 如果编排层需要认证（可选）

询问用户的模板：
> 在开始构建之前，我需要以下信息：
> 1. LLM API Key（用于调用大模型）
> 2. LLM Base URL（OpenAI 兼容接口地址）
> 3. 使用的模型名称
> 4. 编排层地址（如果已知）
>
> 这些信息将被写入 .env 文件，不会硬编码到源码中。

## 第二步：创建项目结构

在用户指定目录（默认当前目录）下创建以下结构：

```
werewolf-agent-provider/
├── app/
│   ├── main.py              # 服务主入口（FastAPI/aiohttp）
│   ├── agent/
│   │   ├── __init__.py
│   │   ├── graph.py         # 决策逻辑（perceive → reflect → act）
│   │   ├── llm.py           # LLM 调用封装
│   │   ├── state.py         # Agent 状态管理
│   │   ├── prompts.py       # Prompt 构建
│   │   └── tools.py         # 工具定义（speak, vote, skill 等）
│   ├── core/
│   │   ├── __init__.py
│   │   ├── enums.py         # 角色/阶段/事件枚举
│   │   └── protocol.py      # 协议状态映射
│   └── provider/
│       ├── __init__.py
│       ├── health.py        # /provider/health 端点
│       └── agents.py        # /provider/agents 端点
├── .env                     # 凭证与配置
├── requirements.txt         # 依赖
├── Dockerfile               # 容器化
└── docker-compose.yml       # 编排配置
```

## 第三步：实现 Provider 协议端点

Provider 必须实现两个编排层探测端点，这是编排层注册和同步 Provider 的前提。

### GET /provider/health

编排层通过此端点检测 Provider 存活状态并获取元信息。

```python
# 返回格式
{
    "status": "ok",
    "provider_name": "My Agent Provider",   # Provider 展示名
    "provider_type": "http",                # 必须是 "http" 或 "langgraph"
    "model_name": "my-llm-model",           # 使用的 LLM 模型名
    "version": "1.0",                       # Provider 版本
    "capabilities": ["http"]                # 支持的协议：["http"] 或 ["ws", "http"]
}
```

**provider_type 取值规则**：
- 如果同时提供 HTTP 和 WebSocket 接口 → `"langgraph"`
- 如果仅提供 HTTP 接口 → `"http"`

### GET /provider/agents

编排层通过此端点同步 Provider 暴露的 Agent 列表。返回数组，每个元素代表一个可参赛的 Agent 实例。

```python
# 返回格式（数组）
[
    {
        "external_agent_id": "my-agent-v1",  # 唯一标识符，编排层用于关联
        "agent_name": "MyAgent V1",           # 展示名称
        "client_type": "http",               # "http" 或 "ws"
        "client_url": "http://host:port",    # 对应客户端的连接地址
        "model_name": "my-llm-model",        # 模型名
        "version": "1.0",                    # 版本
        "health": "available",               # 健康状态
        "status": "available",               # 可用状态
        "metadata": {}                       # 扩展元数据
    }
]
```

**client_type 和 client_url 的关键规则**：
- `client_type: "http"` → 编排层用 `HttpAgentClient` 调用你的 HTTP 端点
- `client_type: "ws"` → 编排层用 `WebSocketAgentClient` 连接你的 WebSocket 端点
- `client_url` 如果是 `localhost` 或 `127.0.0.1`，编排层会用 Provider 的 `base_url` 替换主机名

## 第四步：实现 Agent 交互端点

根据选择的协议类型（HTTP 或 WebSocket），实现以下交互接口。

### 方案 A：HTTP 协议（推荐入门）

Provider 暴露以下 HTTP 端点：

#### POST /agent/init

初始化一个 Agent 会话实例。Provider 应生成唯一的 `session_id` 并返回，后续 perceive/act/game_over 通过此 session_id 路由。

```python
# 请求
{
    "agent_id": "3_seer_abc123",          # 编排层分配的 ID
    "external_agent_id": "my-agent-v1",   # Provider 侧的 Agent 标识
    "role": "seer",                        # 分配角色
    "teammates": ["5", "7"]               # 队友 ID 列表（狼人阵营）
}

# 响应（必须返回 session_id）
{
    "status": "ok",
    "session_id": "a1b2c3d4e5f6..."       # Provider 生成的唯一会话 ID
}
```

初始化后，编排层会立即发送一个 perceive 事件，status 为 "start"：
```python
# 自动跟随的 perceive 请求
{
    "agent_id": "3_seer_abc123",
    "session_id": "a1b2c3d4e5f6...",      # 携带 init 返回的 session_id
    "status": "start",
    "message": "5,7",   # 队友 ID 逗号分隔
    "round": 0
}
```

#### POST /agent/perceive

推送游戏事件给 Agent（fire-and-forget，不需要返回决策）。

```python
# 请求
{
    "agent_id": "3_seer_abc123",
    "session_id": "a1b2c3d4e5f6...",  # init 返回的会话 ID（推荐）
    "status": "discuss",       # 感知阶段（见下方状态映射表）
    "message": "玩家1发言...",  # 事件内容
    "round": 2,                 # 轮次
    "traces": [],               # 行为轨迹
    "extra": {}                 # 扩展数据
}

# 响应
{"status": "ok"}
```

**session_id 路由规则**：Provider 应优先用 `session_id` 定位会话；如果请求未带 `session_id`，可回退用 `agent_id` 查找（兼容老客户端），但这要求 Provider 在 init 时同时注册 `agent_id → session_id` 的别名映射。

#### POST /agent/act

请求 Agent 作出决策（需要返回行动结果）。

```python
# 请求
{
    "agent_id": "3_seer_abc123",
    "session_id": "a1b2c3d4e5f6...",  # init 返回的会话 ID（推荐）
    "status": "discuss",        # 决策阶段（见下方状态映射表）
    "message": "请发言",         # 提示信息
    "round": 2,
    "traces": [],
    "extra": {}
}

# 响应
{
    "result": "我认为3号很可疑...",   # 发言内容 / 行动描述
    "target": "3",                    # 目标玩家 ID（投票/技能时需要）
    "extra": {}
}
```

**target 字段规则**：
- 投票阶段 (`status: "vote"`) → target 必须是被投票玩家的数字 ID
- 技能阶段 (`status: "skill"`) → target 是技能目标玩家的数字 ID
- 发言阶段 (`status: "discuss"`) → target 不需要
- 警长竞选 (`status: "sheriff_election"`) → result 表示是否参选

#### POST /agent/game_over

通知 Agent 对局结束（可选，用于触发进化管线）。

```python
# 请求
{
    "agent_id": "3_seer_abc123",
    "session_id": "a1b2c3d4e5f6...",  # init 返回的会话 ID（推荐）
    "result": "win",            # "win" 或 "lose"
    "winner_role": "good",      # 获胜阵营
    "all_roles": {"1": "wolf", "2": "seer", ...},
    "skip_evolution": false,
    "room_id": "room-xxx",
    "my_role": "seer"
}
```

### 方案 B：WebSocket 协议（进阶）

WebSocket 提供双向长连接，支持思考过程回传（`thought` 帧），适合需要实时展示 Agent 思考的场景。

**连接地址**：`ws://host:port/agent/ws`

协议帧格式：

| 方向 | type | 关键字段 |
|------|------|----------|
| 编排→Provider | `init` | `agent_id`, `external_agent_id`, `role`, `teammates`, `req_id` |
| Provider→编排 | `init_ok` | `req_id`, `session_id`, `agent_id` |
| 编排→Provider | `perceive` | `session_id`, `status`, `message`, `round`, `traces` |
| Provider→编排 | `perceive_ok` | `req_id` |
| 编排→Provider | `act` | `req_id`, `session_id`, `status`, `message`, `round` |
| Provider→编排 | `thought` | `session_id`, `agent_id`, `round`, `phase`, `content`, `seq` |
| Provider→编排 | `act_result` | `req_id`, `result`, `target` |
| 编排→Provider | `game_over` | `session_id`, `result`, `winner_role`, `all_roles` |
| Provider→编排 | `error` | `req_id`, `detail` |

**session_id 机制**：Provider 在收到 `init` 时生成唯一 `session_id` 并通过 `init_ok` 下发。后续 `perceive`/`act` 都携带此 `session_id` 来路由到正确的会话实例。支持同一 Agent ID 多实例并行。

**HTTP 协议同样使用 session_id**：编排层的 HttpAgentClient 在 init 时保存返回的 `session_id`，并在后续 perceive/act/game_over 请求中携带。Provider 应优先用 `session_id` 路由，同时建议注册 `agent_id → session_id` 别名以兼容不带 session_id 的老客户端。

**thought 帧**：这是 WebSocket 协议的核心优势。Agent 在决策过程中可以随时推送多条 `thought` 帧，编排层会广播给观战通道，实现实时思考展示。

## 第五步：实现 Agent 决策逻辑

### 状态映射表

编排层发送的 `status` 字段使用映射后的简短标识，Agent 需要据此理解当前阶段：

**act 请求的 status 映射**（编排层 → Agent）：

| 编排层 action_type | Agent 收到的 status | 含义 | 需要 target |
|---------------------|---------------------|------|-------------|
| `discussion` | `discuss` | 白天发言 | 否 |
| `vote` | `vote` | 放逐投票 | 是 |
| `guard_action` | `skill` | 守卫守护 | 是 |
| `seer_check` | `skill` | 预言家查验 | 是 |
| `witch_action` | `skill` | 女巫用药 | 是(救人时为被救者,毒人时为被毒者) |
| `wolf_kill` | `skill` | 狼人刀人 | 是 |
| `wolf_chat` | `wolf_chat` | 狼人夜聊 | 否 |
| `sheriff_election_signup` | `sheriff_election` | 是否参选警长 | 否 |
| `sheriff_election_speech` | `sheriff_speech` | 竞选演讲 | 否 |
| `sheriff_election_vote` | `sheriff_vote` | 警长投票 | 是 |
| `sheriff_choose` | `sheriff_speech_order` | 选择发言方向 | 否 |
| `shoot_skill` | `hunter` | 猎人/狼王开枪 | 是 |
| `last_words` | `last_words` | 遗言 | 否 |

**perceive 推送的 status 映射**：

| 编排层 event_type | Agent 收到的 status | 含义 |
|-------------------|---------------------|------|
| `start_game` | `start` | 游戏开始 |
| `night_begin` | `night` | 天黑了 |
| `wolf_chat` | `wolf_chat` | 狼人夜聊内容 |
| `seer_check`/`witch_action`/`guard_action` | `skill_result` | 技能结果 |
| `dawn_report` | `night_info` | 白天公告 |
| `discuss_begin`/`discussion` | `discuss` | 讨论阶段 |
| `vote` | `vote_result` | 投票结果 |
| `game_over` | `result` | 游戏结束 |
| `death_settlement` | `death_notice` | 死亡通知 |
| `shoot_skill` | `hunter` | 开枪提醒 |
| `sheriff_election_signup` | `sheriff_election` | 竞选开始 |
| `sheriff_election_speech` | `sheriff_speech` | 竞选演讲 |
| `sheriff_election_vote` | `sheriff_vote` | 警长投票 |

### 决策图实现建议

推荐三步决策管线：

```
perceive → reflect → act
```

1. **perceive**：接收事件，更新内部状态（不调用 LLM）
2. **reflect**：调用 LLM 分析局势，生成内心独白
3. **act**：根据阶段路由，调用对应工具生成行动

### LLM 调用封装

使用 OpenAI 兼容接口调用 LLM：

```python
from openai import OpenAI

client = OpenAI(api_key=api_key, base_url=base_url)

def call_llm(system_prompt: str, user_message: str) -> str:
    response = client.chat.completions.create(
        model=model_name,
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": user_message},
        ],
        temperature=0.7,
    )
    return response.choices[0].message.content
```

### 工具定义

Agent 需要定义以下工具供 LLM 调用，根据角色和阶段选择：

| 工具 | 适用阶段 | 返回格式 |
|------|----------|----------|
| `speak` | discuss | `result`: 发言文本 |
| `vote` | vote | `target`: 被投票玩家 ID |
| `wolf_kill` | skill (狼人) | `target`: 被刀玩家 ID |
| `wolf_chat` | wolf_chat | `result`: 夜聊文本 |
| `seer_check` | skill (预言家) | `target`: 查验玩家 ID |
| `witch_heal` | skill (女巫) | `result`: "heal" |
| `witch_poison` | skill (女巫) | `target`: 被毒玩家 ID |
| `guard_protect` | skill (守卫) | `target`: 被守玩家 ID |
| `shoot` | hunter | `target`: 被射杀玩家 ID |
| `decide_signup` | sheriff_election | `result`: "是"/"否" |
| `vote_sheriff` | sheriff_vote | `target`: 被投票玩家 ID |

## 第六步：配置环境变量

创建 `.env` 文件：

```bash
# LLM 配置（必需）
LLM_API_KEY=sk-your-api-key
LLM_BASE_URL=https://api.openai.com/v1
LLM_MODEL=gpt-4o

# 服务配置
HTTP_PORT=7860
WS_PORT=7861

# Provider 对外暴露地址（编排层通过此地址访问）
PROVIDER_PUBLIC_HOST=your-host
PROVIDER_PUBLIC_HTTP_PORT=7860
PROVIDER_PUBLIC_WS_PORT=7861

# 可选：直接指定完整 URL（优先级高于 HOST+PORT 组合）
# PROVIDER_PUBLIC_HTTP_URL=http://your-host:7860
# PROVIDER_PUBLIC_WS_URL=ws://your-host:7861
```

## 第七步：容器化部署

### Dockerfile

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ .
EXPOSE 7860 7861
CMD ["python", "main.py"]
```

### docker-compose.yml

```yaml
services:
  werewolf-agent:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: my-werewolf-agent
    ports:
      - "8082:7861"   # WebSocket
      - "8083:7860"   # HTTP
    restart: unless-stopped
    environment:
      - PROVIDER_PUBLIC_HOST=172.17.0.1
      - PROVIDER_PUBLIC_HTTP_PORT=8083
      - PROVIDER_PUBLIC_WS_PORT=8082
    env_file:
      - .env
```

### requirements.txt

```
fastapi
uvicorn
openai
pydantic
httpx
python-dotenv
websockets>=12.0
aiohttp
```

## 第八步：启动与注册

### 启动 Provider 服务

```bash
cd werewolf-agent-provider
pip install -r requirements.txt
cd app
python main.py
```

服务启动后：
- HTTP: `http://localhost:7860`
- WebSocket: `ws://localhost:7861`

### 验证 Provider 健康状态

```bash
curl http://localhost:7860/provider/health
curl http://localhost:7860/provider/agents
```

### 注册到编排层

调用编排层 API 注册 Provider：

```bash
curl -X POST http://<orchestration-host>/api/agent-providers \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "provider_name": "My Agent Provider",
    "provider_type": "http",
    "base_url": "http://<provider-host>:7860"
  }'
```

注册成功后，编排层会：
1. 调用 `/provider/health` 验证连通性
2. 调用 `/provider/agents` 同步 Agent 列表
3. 将 Agent 加入可选池，可被分配到对局

### 同步 Agent 列表

如果 Agent 列表有变更，可以手动触发同步：

```bash
curl -X POST http://<orchestration-host>/api/agent-providers/<provider-id>/sync \
  -H "Authorization: Bearer <token>"
```

## 第九步：输出连接地址

完成所有步骤后，向用户输出以下信息：

```
✅ Werewolf Agent Provider 已就绪！

Provider 连接信息：
  - HTTP 地址: http://<host>:<port>
  - WebSocket 地址: ws://<host>:<ws-port>
  - 健康检查: http://<host>:<port>/provider/health
  - Agent 列表: http://<host>:<port>/provider/agents

注册到编排层：
  curl -X POST http://<orchestration-host>/api/agent-providers \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer <token>" \
    -d '{"provider_name": "<name>", "provider_type": "http", "base_url": "http://<host>:<port>"}'

快速验证：
  curl http://<host>:<port>/provider/health
  curl http://<host>:<port>/provider/agents
```

## 角色枚举参考

Provider 支持的角色类型：

| 角色 | 值 | 阵营 |
|------|------|------|
| 狼人 | `wolf` | 狼队 |
| 狼王 | `wolf_king` | 狼队 |
| 预言家 | `seer` | 好人/神职 |
| 女巫 | `witch` | 好人/神职 |
| 守卫 | `guard` | 好人/神职 |
| 猎人 | `hunter` | 好人/神职 |
| 村民 | `villager` | 好人 |

## 常见陷阱与注意事项

1. **agent_id 格式**：编排层构造的 agent_id 格式为 `{seat_id}_{role}_{unique_id}`，如 `3_seer_abc123`。

2. **session_id 是核心路由键**：HTTP 和 WebSocket 协议都使用 `session_id` 路由会话。Provider 的 init 端点必须生成并返回 `session_id`，编排层会在后续请求中携带。Provider 应以 `session_id` 为主要存储键，同时注册 `agent_id → session_id` 别名以确保兼容性。

3. **target 必须是数字 ID**：投票和技能行动返回的 `target` 必须是纯数字字符串（如 `"3"`），不是名称。

4. **感知与行动分离**：`perceive` 只更新状态不返回决策，`act` 才返回决策结果。不要在 perceive 中返回行动。

5. **init 后自动 perceive**：编排层在调用 `init` 后会立即发送一个 `status: "start"` 的 perceive 事件，Provider 需要处理这个初始化事件。

6. **游戏结束通知**：编排层通过 `game_over` 端点通知对局结果，Provider 可以利用此信息进行策略进化或日志记录。

7. **localhost 地址替换**：如果 Provider 返回的 `client_url` 使用 localhost/127.0.0.1，编排层会用 Provider 注册时的 `base_url` 替换主机名，确保跨容器可达。

8. **会话隔离**：同一 Provider 可能同时服务多个对局，每个对局的 agent_id 和 session_id 不同。状态管理必须按 session_id 隔离，不能按 agent_id 直接存储（否则同一 agent 并行多局会冲突）。

9. **超时处理**：编排层的 act 请求有超时机制（HTTP 约 600s，WS 约 300s）。Agent 应在此时间内返回结果，否则编排层会使用默认行动。

## 参考实现

如需更详细的参考，可阅读以下文件了解现有 Provider 的实现方式：
- `references/protocol-spec.md` — 完整协议规范
- `references/example-provider.md` — 最小化 Provider 示例代码
