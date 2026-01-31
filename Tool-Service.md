# Tool Service

The Tool Service is responsible for executing external system calls based on a structured JSON request. It acts as the execution engine of the platform.

---

## Responsibilities

- Accept JSON request payload
- Connect to external systems (API, DB, storage, etc.)
- Transform raw response data
- Return structured JSON output

---

## Architecture Flow

```mermaid
flowchart LR
    RequestJSON --> Connection
    Connection --> Transformer
    Transformer --> ResponseJSON