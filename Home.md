## Agent Connector Platform

Welcome to the documentation for the Agent Connector Platform.

This project demonstrates an AI Agent that can call external systems through a modular Tool Service using structured JSON.

---

## 📚 Documentation Index

- 🧠 [Architecture](Architecture)
- 🔌 [Tool Service](Tool-Service)
- 🤖 [Agent Service](Agent-Service)

---

## 🚀 System Overview

```mermaid
flowchart LR
    User --> Agent
    Agent -->|JSON Tool Call| ToolService
    ToolService --> ExternalSystem
    ExternalSystem --> ToolService
    ToolService --> Agent
    Agent --> User
```