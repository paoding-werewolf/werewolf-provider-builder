# 最小化 Werewolf Agent Provider 示例

以下是一个仅支持 HTTP 协议的最小化 Provider 完整实现，可作为起点。

## main.py

```python
"""Minimal Werewolf Agent Provider — HTTP only."""
import os
import uuid
from typing import Optional

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from openai import OpenAI
from pydantic import BaseModel
from dotenv import load_dotenv

load_dotenv()

# ── 配置 ──────────────────────────────────────────────
LLM_API_KEY = os.getenv("LLM_API_KEY", "")
LLM_BASE_URL = os.getenv("LLM_BASE_URL", "https://api.openai.com/v1")
LLM_MODEL = os.getenv("LLM_MODEL", "gpt-4o")
PROVIDER_NAME = os.getenv("PROVIDER_NAME", "My Agent Provider")
PROVIDER_TYPE = os.getenv("PROVIDER_TYPE", "http")
PROVIDER_HOST = os.getenv("PROVIDER_PUBLIC_HOST", "localhost")
PROVIDER_HTTP_PORT = int(os.getenv("PROVIDER_PUBLIC_HTTP_PORT", "7860"))

llm_client = OpenAI(api_key=LLM_API_KEY, base_url=LLM_BASE_URL)
app = FastAPI(title="Werewolf Agent Provider")
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"], allow_headers=["*"])

# ── 会话存储 ──────────────────────────────────────────
class AgentSession:
    """单个 Agent 实例的会话状态"""
    def __init__(self, agent_id: str, role: str, external_agent_id: Optional[str] = None):
        self.agent_id = agent_id
        self.role = role
        self.external_agent_id = external_agent_id
        self.session_id = uuid.uuid4().hex
        self.round = 0
        self.history: list[dict] = []   # 事件历史
        self.teammates: list[str] = []

sessions: dict[str, AgentSession] = {}   # session_id → session
aliases: dict[str, str] = {}             # agent_id → session_id

def _get_session(session_id: str, agent_id: str = "") -> Optional[AgentSession]:
    """优先用 session_id 查找，回退用 agent_id 别名"""
    real_sid = aliases.get(session_id, session_id)
    session = sessions.get(real_sid)
    if session is None and agent_id:
        alt_sid = aliases.get(agent_id)
        if alt_sid:
            session = sessions.get(alt_sid)
    return session

# ── LLM 调用 ──────────────────────────────────────────
SYSTEM_PROMPT = """你是一个狼人杀游戏玩家。你需要根据当前局势做出最优决策。

你的角色: {role}
你的座位号: {seat_id}
{teammates_info}

游戏规则:
- 狼人阵营: 每晚可以杀一人，白天伪装好人
- 好人阵营: 通过讨论和投票找出狼人

请根据收到的信息，做出合理的决策。回复要简洁有力。"""

def _build_system_prompt(session: AgentSession) -> str:
    seat_id = session.agent_id.split("_")[0]
    teammates_info = ""
    if session.teammates:
        teammates_info = f"你的狼队友: {', '.join(session.teammates)}"
    return SYSTEM_PROMPT.format(
        role=_role_display(session.role),
        seat_id=seat_id,
        teammates_info=teammates_info,
    )

def _role_display(role: str) -> str:
    names = {
        "wolf": "狼人", "wolf_king": "狼王",
        "seer": "预言家", "witch": "女巫",
        "guard": "守卫", "hunter": "猎人",
        "villager": "村民",
    }
    return names.get(role, role)

def call_llm(system_prompt: str, user_message: str) -> str:
    response = llm_client.chat.completions.create(
        model=LLM_MODEL,
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": user_message},
        ],
        temperature=0.7,
    )
    return response.choices[0].message.content

# ── 决策逻辑 ──────────────────────────────────────────
def _make_decision(session: AgentSession, status: str, message: str) -> dict:
    """根据阶段做出决策"""
    system = _build_system_prompt(session)

    # 构建上下文
    context_parts = [f"当前第 {session.round} 轮"]
    if message:
        context_parts.append(f"事件: {message}")
    context = "\n".join(context_parts)

    # 根据阶段构造不同的提示
    if status == "discuss":
        prompt = f"{context}\n\n请发表你的看法（直接输出发言内容，不要加引号）："
        result = call_llm(system, prompt)
        return {"result": result}

    elif status == "vote":
        prompt = f"{context}\n\n请投票放逐一名玩家。只输出一个数字（玩家座位号）："
        result = call_llm(system, prompt)
        target = _extract_number(result)
        return {"result": result, "target": target}

    elif status == "skill":
        if session.role == "seer":
            prompt = f"{context}\n\n你是预言家，请选择要查验的玩家。只输出一个数字（座位号）："
        elif session.role == "guard":
            prompt = f"{context}\n\n你是守卫，请选择要守护的玩家。只输出一个数字（座位号）："
        elif session.role in ("wolf", "wolf_king"):
            prompt = f"{context}\n\n你是狼人，请选择要杀的玩家。只输出一个数字（座位号）："
        elif session.role == "witch":
            prompt = f"{context}\n\n你是女巫，请决定是否用药。如果要毒人，输出玩家座位号；如果要救人，输出'heal'；不用药输出'pass'："
        else:
            prompt = f"{context}\n\n请使用技能。输出目标玩家座位号或行动："
        result = call_llm(system, prompt)
        if result.strip().lower() == "heal":
            return {"result": "heal"}
        elif result.strip().lower() == "pass":
            return {"result": "pass"}
        target = _extract_number(result)
        return {"result": result, "target": target}

    elif status == "wolf_chat":
        prompt = f"{context}\n\n狼人夜间讨论，请发表看法："
        result = call_llm(system, prompt)
        return {"result": result}

    elif status == "hunter":
        prompt = f"{context}\n\n你是猎人，请选择要射杀的玩家。只输出一个数字（座位号）："
        result = call_llm(system, prompt)
        target = _extract_number(result)
        return {"result": result, "target": target}

    elif status == "sheriff_election":
        prompt = f"{context}\n\n是否参加警长竞选？回复'是'或'否'："
        result = call_llm(system, prompt)
        return {"result": result}

    elif status == "sheriff_vote":
        prompt = f"{context}\n\n请投票给竞选警长的玩家。只输出一个数字（座位号）："
        result = call_llm(system, prompt)
        target = _extract_number(result)
        return {"result": result, "target": target}

    elif status == "sheriff_speech":
        prompt = f"{context}\n\n请发表竞选演讲："
        result = call_llm(system, prompt)
        return {"result": result}

    elif status == "last_words":
        prompt = f"{context}\n\n请发表遗言："
        result = call_llm(system, prompt)
        return {"result": result}

    elif status == "sheriff_speech_order":
        return {"result": "forward"}

    else:
        prompt = f"{context}\n\n请做出决策："
        result = call_llm(system, prompt)
        return {"result": result}

def _extract_number(text: str) -> str:
    """从文本中提取第一个数字"""
    import re
    numbers = re.findall(r"\d+", text)
    return numbers[0] if numbers else "1"

# ── API 端点 ──────────────────────────────────────────

# Provider 协议端点
@app.get("/provider/health")
async def provider_health():
    return {
        "status": "ok",
        "provider_name": PROVIDER_NAME,
        "provider_type": PROVIDER_TYPE,
        "model_name": LLM_MODEL,
        "version": "1.0",
        "capabilities": ["http"],
    }

@app.get("/provider/agents")
async def provider_agents():
    http_url = f"http://{PROVIDER_HOST}:{PROVIDER_HTTP_PORT}"
    return [
        {
            "external_agent_id": "default-agent",
            "agent_name": "MyAgent",
            "client_type": "http",
            "client_url": http_url,
            "model_name": LLM_MODEL,
            "version": "1.0",
            "health": "available",
            "status": "available",
            "metadata": {},
        }
    ]

# Agent 交互端点
class InitRequest(BaseModel):
    agent_id: str
    external_agent_id: Optional[str] = None
    role: str = "villager"
    teammates: list[str] = []

class PerceiveRequest(BaseModel):
    agent_id: str
    session_id: Optional[str] = None
    status: str
    message: str = ""
    round: int = 0
    traces: list = []
    extra: dict = {}

class ActRequest(BaseModel):
    agent_id: str
    session_id: Optional[str] = None
    status: str
    message: str = ""
    round: int = 0
    traces: list = []
    extra: dict = {}

class GameOverRequest(BaseModel):
    agent_id: str
    session_id: Optional[str] = None
    result: str = ""
    winner_role: str = ""
    all_roles: dict = {}
    skip_evolution: bool = False
    room_id: str = ""
    my_role: str = ""

@app.post("/agent/init")
async def agent_init(req: InitRequest):
    session = AgentSession(
        agent_id=req.agent_id,
        role=req.role,
        external_agent_id=req.external_agent_id,
    )
    session.teammates = req.teammates
    sessions[session.session_id] = session
    aliases[req.agent_id] = session.session_id  # agent_id → session_id 别名
    return {"status": "ok", "session_id": session.session_id}

@app.post("/agent/perceive")
async def agent_perceive(req: PerceiveRequest):
    session = _get_session(req.session_id or "", req.agent_id)
    if not session:
        return {"status": "error", "detail": "session not found"}

    session.round = req.round
    session.history.append({
        "status": req.status,
        "message": req.message,
        "round": req.round,
    })

    # 初始化事件
    if req.status == "start":
        session.teammates = [t for t in req.message.split(",") if t.strip()]

    return {"status": "ok"}

@app.post("/agent/act")
async def agent_act(req: ActRequest):
    session = _get_session(req.session_id or "", req.agent_id)
    if not session:
        return {"result": "ERROR: session not found"}

    session.round = req.round
    decision = _make_decision(session, req.status, req.message)
    return decision

@app.post("/agent/game_over")
async def agent_game_over(req: GameOverRequest):
    session = _get_session(req.session_id or "", req.agent_id)
    if session:
        # 可在此记录对局结果，用于策略进化
        pass
    return {"status": "ok"}

# ── 启动 ──────────────────────────────────────────────
if __name__ == "__main__":
    import uvicorn
    port = int(os.getenv("HTTP_PORT", "7860"))
    print(f"🚀 Werewolf Agent Provider starting on http://0.0.0.0:{port}")
    print(f"   Health: http://localhost:{port}/provider/health")
    print(f"   Agents: http://localhost:{port}/provider/agents")
    uvicorn.run(app, host="0.0.0.0", port=port)
```

## .env

```bash
# LLM 配置（必需）
LLM_API_KEY=sk-your-api-key
LLM_BASE_URL=https://api.openai.com/v1
LLM_MODEL=gpt-4o

# Provider 配置
PROVIDER_NAME=My Agent Provider
PROVIDER_TYPE=http
PROVIDER_PUBLIC_HOST=localhost
PROVIDER_PUBLIC_HTTP_PORT=7860
HTTP_PORT=7860
```

## requirements.txt

```
fastapi>=0.110
uvicorn>=0.29
openai>=1.30
pydantic>=2.7
python-dotenv>=1.0
```

## 验证步骤

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 启动服务
python main.py

# 3. 验证健康
curl http://localhost:7860/provider/health

# 4. 验证 Agent 列表
curl http://localhost:7860/provider/agents

# 5. 模拟初始化
curl -X POST http://localhost:7860/agent/init \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "3_seer_test", "role": "seer"}'
# 返回 {"status":"ok","session_id":"xxx"} — 记下 session_id

# 6. 模拟感知
curl -X POST http://localhost:7860/agent/perceive \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "3_seer_test", "session_id": "xxx", "status": "start", "message": "", "round": 0}'

# 7. 模拟行动
curl -X POST http://localhost:7860/agent/act \
  -H "Content-Type: application/json" \
  -d '{"agent_id": "3_seer_test", "session_id": "xxx", "status": "discuss", "message": "请发言", "round": 1}'
```

## 注册到编排层

```bash
curl -X POST http://<orchestration-host>/api/agent-providers \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your-token>" \
  -d '{
    "provider_name": "My Agent Provider",
    "provider_type": "http",
    "base_url": "http://<provider-host>:7860"
  }'
```
