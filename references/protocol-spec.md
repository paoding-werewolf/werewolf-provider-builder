# Werewolf Agent Provider 完整协议规范

## 概述

本规范定义了 Agent Provider 与 werewolf-service 编排层之间的通信协议。
Provider 作为独立服务运行，通过 HTTP 和/或 WebSocket 暴露接口，编排层作为客户端调用。

## 架构关系

```
┌─────────────────────┐         ┌──────────────────────┐
│   werewolf-service   │         │   Agent Provider     │
│   (编排层)           │────────▶│   (你构建的服务)      │
│                      │         │                      │
│  - 游戏引擎          │  HTTP   │  /provider/health    │
│  - 状态机            │────────▶│  /provider/agents    │
│  - 房间管理          │         │  /agent/init         │
│  - Agent 调度        │         │  /agent/perceive     │
│                      │         │  /agent/act          │
│                      │   WS    │  /agent/game_over    │
│                      │◀───────▶│  /agent/ws           │
└─────────────────────┘         └──────────────────────┘
```

## 一、Provider 注册协议

### 1.1 注册流程

1. 用户在编排层创建 Provider 记录：`POST /api/agent-providers`
2. 编排层调用 `GET {base_url}/provider/health` 验证连通性
3. 编排层调用 `GET {base_url}/provider/agents` 同步 Agent 列表
4. Provider 中的 Agent 即可被分配到对局

### 1.2 GET /provider/health

编排层在注册、手动检查时调用。

**请求**：无参数

**响应**：

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| status | string | 是 | 固定 "ok" |
| provider_name | string | 是 | Provider 展示名称 |
| provider_type | string | 是 | "http" 或 "langgraph" |
| model_name | string | 否 | 使用的模型名称 |
| version | string | 否 | Provider 版本号 |
| capabilities | string[] | 否 | 支持的协议列表 |

**编排侧处理**：
- 请求成功 → `provider.health = "available"`，记录 `model_name` 和 `version`
- 请求失败 → `provider.health = "unavailable"`

### 1.3 GET /provider/agents

编排层在同步时调用，获取可参赛的 Agent 列表。

**请求**：无参数

**响应**：数组，每个元素包含：

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| external_agent_id | string | 是 | 唯一标识符（Provider 内唯一） |
| agent_name | string | 是 | 展示名称 |
| client_type | string | 是 | "http" 或 "ws" |
| client_url | string | 是 | 客户端连接地址 |
| model_name | string | 否 | 模型名称 |
| version | string | 否 | Agent 版本 |
| health | string | 否 | 健康状态，默认 "available" |
| status | string | 否 | 可用状态，默认 "available" |
| metadata | object | 否 | 扩展元数据 |

**编排侧处理**：
- 按 `external_agent_id` 匹配：已存在则更新，不存在则新建
- 响应中未出现的已注册 agent → 标记为 "archived"
- `client_url` 如果是 localhost，自动替换为 Provider 的 base_url 主机名

### 1.4 client_url 地址替换规则

编排层会自动处理 localhost 地址替换，确保跨容器可达：

```
# 如果 Provider base_url = http://192.168.1.100:7860
# 且 agent.client_url = ws://localhost:7861
# 则编排层实际使用: ws://192.168.1.100:7861
```

替换逻辑：
- 仅替换 hostname 为 localhost 或 127.0.0.1 的 URL
- 保留原始端口号
- ws 类型根据 Provider scheme 决定 ws/wss

## 二、HTTP 协议

### 2.1 POST /agent/init

**请求体**：

```json
{
    "agent_id": "3_seer_abc123",
    "external_agent_id": "my-agent-v1",
    "role": "seer",
    "teammates": ["5", "7"]
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| agent_id | string | 编排层分配的实例 ID，格式 `{seat}_{role}_{uid}` |
| external_agent_id | string | Provider 侧的 Agent 标识 |
| role | string | 角色名 |
| teammates | string[] | 队友座位 ID（仅狼队有值） |

**响应体**：

```json
{
    "status": "ok",
    "session_id": "a1b2c3d4e5f6..."
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| status | string | 固定 "ok" |
| session_id | string | Provider 生成的唯一会话 ID，编排层后续请求必须携带 |

**注意**：init 之后编排层会立即调用 perceive，status="start"，并携带 init 返回的 session_id。

### 2.2 POST /agent/perceive

**请求体**：

```json
{
    "agent_id": "3_seer_abc123",
    "session_id": "a1b2c3d4e5f6...",
    "status": "discuss",
    "message": "玩家1: 我觉得3号很可疑...",
    "round": 2,
    "traces": [{"from": "1", "to": "", "action": "speak"}],
    "extra": {}
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| agent_id | string | Agent 实例 ID |
| session_id | string | init 返回的会话 ID（推荐，Provider 优先用此路由） |
| status | string | 感知阶段标识 |
| message | string | 事件内容文本 |
| round | int | 当前轮次 |
| traces | array | 行为轨迹 |
| extra | object | 扩展数据 |

### 2.3 POST /agent/act

**请求体**：

```json
{
    "agent_id": "3_seer_abc123",
    "session_id": "a1b2c3d4e5f6...",
    "status": "vote",
    "message": "请投票放逐一名玩家",
    "round": 2,
    "traces": [],
    "extra": {}
}
```

**响应体**：

```json
{
    "result": "我投3号",
    "target": "3"
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| result | string | 行动内容（发言文本/决策描述） |
| target | string | 目标玩家数字 ID（需要时） |
| extra | object | 扩展数据 |

**编排侧 target 提取逻辑**：
1. 优先取 `target` 字段
2. 其次取 `skillTargetPlayer` 字段
3. 最后取 `result` 字段中的数字

仅以下 status 需要提取 target：`vote`, `sheriff_vote`, `skill`, `hunter`, `sheriff`

### 2.4 POST /agent/game_over

**请求体**：

```json
{
    "agent_id": "3_seer_abc123",
    "session_id": "a1b2c3d4e5f6...",
    "result": "win",
    "winner_role": "good",
    "all_roles": {"1": "wolf", "2": "seer", "3": "villager"},
    "skip_evolution": false,
    "room_id": "room-abc",
    "my_role": "seer"
}
```

## 三、WebSocket 协议

### 3.1 连接

编排层连接 `ws://{host}:{port}/agent/ws`，建立持久长连接。

### 3.2 帧格式

所有帧为 JSON 文本，必须包含 `type` 字段。

### 3.3 初始化流程

```
编排层                          Provider
  │                               │
  │──── init ────────────────────▶│
  │  {type:"init", agent_id:...,  │
  │   role:"seer", teammates:[]}  │
  │                               │
  │◀─── init_ok ─────────────────│
  │  {type:"init_ok",             │
  │   session_id:"uuid-xxx"}      │
```

### 3.4 感知流程

```
编排层                          Provider
  │                               │
  │──── perceive ────────────────▶│
  │  {type:"perceive",            │
  │   session_id:"uuid-xxx",      │
  │   status:"discuss",           │
  │   message:"...", round:2}     │
  │                               │
  │◀─── perceive_ok ─────────────│
  │  {type:"perceive_ok"}         │
```

### 3.5 行动流程（含思考过程）

```
编排层                          Provider
  │                               │
  │──── act ─────────────────────▶│
  │  {type:"act", req_id:"1",     │
  │   session_id:"uuid-xxx",      │
  │   status:"vote",              │
  │   message:"请投票", round:2}  │
  │                               │
  │◀─── thought ─────────────────│  (可选，可多条)
  │  {type:"thought",             │
  │   session_id:"uuid-xxx",      │
  │   round:2, phase:"vote",      │
  │   content:"3号发言矛盾...",   │
  │   seq:1}                      │
  │                               │
  │◀─── thought ─────────────────│  (可选)
  │  {type:"thought",             │
  │   content:"5号也可能...",     │
  │   seq:2}                      │
  │                               │
  │◀─── act_result ──────────────│
  │  {type:"act_result",          │
  │   req_id:"1",                 │
  │   result:"投3号",             │
  │   target:"3"}                 │
```

### 3.6 game_over 流程

```
编排层                          Provider
  │                               │
  │──── game_over ───────────────▶│
  │  {type:"game_over",           │
  │   session_id:"uuid-xxx",      │
  │   result:"win",               │
  │   winner_role:"good",         │
  │   all_roles:{...}}            │
```

### 3.7 错误帧

```
Provider                         编排层
  │                               │
  │──── error ──────────────────▶│
  │  {type:"error",               │
  │   req_id:"1",                 │
  │   detail:"Internal error"}    │
```

## 四、status 映射完整参考

### 4.1 act 请求映射（编排层 → Provider）

| 编排层 action_type | Provider status | 说明 |
|---------------------|-----------------|------|
| discussion | discuss | 白天讨论发言 |
| vote | vote | 放逐投票 |
| guard_action | skill | 守卫守护 |
| seer_check | skill | 预言家查验 |
| witch_action | skill | 女巫用药 |
| wolf_kill | skill | 狼人杀人 |
| wolf_chat | wolf_chat | 狼人夜聊 |
| sheriff_election_signup | sheriff_election | 警长竞选报名 |
| sheriff_election_speech | sheriff_speech | 竞选演讲 |
| sheriff_election_vote | sheriff_vote | 警长投票 |
| sheriff_pk_speech | sheriff_pk | PK演讲 |
| sheriff_pk_vote | sheriff_vote | PK投票 |
| sheriff_choose | sheriff_speech_order | 选择发言顺序 |
| sheriff_transfer | sheriff | 警长转让 |
| shoot_skill | hunter | 猎人/狼王开枪 |
| last_words | last_words | 遗言 |

### 4.2 perceive 推送映射

| 编排层 event_type | Provider status | 说明 |
|-------------------|-----------------|------|
| start_game | start | 游戏开始 |
| night_begin | night | 天黑 |
| guard_action_begin | night | 守卫睁眼 |
| wolf_chat_begin | night | 狼人睁眼 |
| wolf_kill_begin | night | 狼人杀人 |
| seer_check_begin | night | 预言家睁眼 |
| witch_action_begin | night | 女巫睁眼 |
| wolf_chat | wolf_chat | 狼人夜聊内容 |
| guard_action/wolf_kill/seer_check/witch_action | skill_result | 技能结果 |
| shoot_reminder | shoot_reminder | 开枪提醒 |
| shoot_begin | hunter | 开枪 |
| dawn_report | night_info | 天亮了 |
| election_begin | sheriff_election | 竞选开始 |
| sheriff_election_signup | sheriff_election | 竞选报名 |
| sheriff_election_speech | sheriff_speech | 竞选演讲 |
| sheriff_election_vote | sheriff_vote | 警长投票 |
| sheriff_election_result | sheriff | 竞选结果 |
| sheriff_pk_speech | sheriff_pk | PK演讲 |
| sheriff_pk_vote | sheriff_vote | PK投票 |
| sheriff_pk_vote_result | sheriff_pk_vote_result | PK结果 |
| sheriff_choose | sheriff_speech_order | 发言顺序 |
| sheriff_transfer | sheriff_transfer | 警长转让 |
| discuss_begin | discuss | 讨论开始 |
| discussion | discuss | 讨论内容 |
| vote | vote_result | 投票结果 |
| death_settlement | death_notice | 死亡通知 |
| last_words | last_words | 遗言 |
| game_over | result | 游戏结束 |

## 五、角色枚举

| 值 | 中文 | 阵营 | is_wolf_team | is_god |
|------|------|------|-------------|--------|
| wolf | 狼人 | 狼队 | true | false |
| wolf_king | 狼王 | 狼队 | true | false |
| seer | 预言家 | 好人 | false | true |
| witch | 女巫 | 好人 | false | true |
| guard | 守卫 | 好人 | false | true |
| hunter | 猎人 | 好人 | false | true |
| villager | 村民 | 好人 | false | false |

## 六、游戏流程概览

```
开始游戏 → 夜晚阶段 → 白天阶段 → 循环/结束

夜晚阶段顺序:
  天黑 → 守卫守护 → 狼人夜聊 → 狼人杀人 → 预言家查验 → 女巫用药 → 死亡结算 → 天亮

白天阶段顺序:
  竞选警长(仅Day1) → 讨论发言 → 放逐投票 → 出局处理(遗言/开枪/警长转让)

结束条件:
  狼人全灭 → 好人胜
  好人全灭(村民死光 或 神职死光) → 狼人胜
```
