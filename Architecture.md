```mermaid
flowchart LR
    User --> Agent
    Agent -->|JSON Tool Call| ToolAPI
    ToolAPI --> Connection
    Connection --> Transformer
    Transformer --> ToolAPI
    ToolAPI --> Agent
    Agent --> User
```

---

## Deployment Architecture Diagram

```mermaid
flowchart TB
    subgraph Kubernetes_Cluster
        AgentService
        ToolService
    end

    AgentService -->|HTTP JSON| ToolService
```