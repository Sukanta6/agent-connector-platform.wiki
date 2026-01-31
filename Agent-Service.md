# Agent Service

The Agent Service is the decision-making brain of the platform. It interprets user requests, determines when external data is needed, and calls the Tool Service using a structured JSON payload.

---

## Responsibilities

- Understand user intent
- Decide when a tool is required
- Construct JSON request for tool execution
- Send request to Tool Service API
- Use tool response to generate final answer

---

## Agent Workflow

```mermaid
flowchart LR
    UserRequest --> AgentReasoning
    AgentReasoning -->|Needs External Data?| Decision
    Decision -->|Yes| ToolCall
    Decision -->|No| DirectResponse
    ToolCall --> ToolService
    ToolService --> ToolResponse
    ToolResponse --> AgentReasoning
    AgentReasoning --> FinalAnswer
```

---

## Agent ↔ Tool Interaction

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant ToolService

    User->>Agent: Ask question
    Agent->>ToolService: POST JSON payload
    ToolService-->>Agent: JSON result
    Agent-->>User: Final answer
```

---

## Core Components

| Component | Purpose |
|----------|---------|
| agent_loop.py | Main reasoning loop |
| tools.py | Tool definitions & schemas |
| app.py | API or interface layer |

---

## Tool Call Format (Sent by Agent)

```json
{
  "connection_name": "weather_api",
  "url": "https://api.weather.com/data",
  "auth": {
    "key": "api_key",
    "value": "ABC123"
  },
  "params": {
    "city": "Kolkata"
  }
}
```

---

## Tool Response Handling

The agent receives structured JSON and uses it to enrich its response:

```json
{
  "status": "success",
  "source": "weather_api",
  "result": {
    "city": "Kolkata",
    "temp_celsius": 30
  }
}
```

---

## Future Enhancements

- Multi-tool selection logic
- Memory for conversation context
- Autonomous planning steps
- Retry and failure handling