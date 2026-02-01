## Project Structure

```
AGENT-CONNECTOR-PLATFORM
├── README.md
├── requirements.txt
├── runner.py
├── agent_service
│   ├── __init__.py
│   ├── agent_loop.py
│   ├── app.py
│   └── tools.py
├── docker
│   ├── agent.Dockerfile
│   └── tool.Dockerfile
├── k8s
│   ├── agent-deployment.yaml
│   ├── configmap.yaml
│   └── tool-deployment.yaml
├── logs
├── mocks
│   ├── orders.csv
│   ├── products.csv
│   ├── request.json
│   └── sales.csv
├── tests
│   ├── test_connection.py
│   └── test_transformer.py
├── tool_service
│   ├── __init__.py
│   ├── api.py
│   ├── connection.py
│   ├── transformer.py
│   ├── __pycache__
│   └── src
│       ├── __init__.py
│       ├── load_sql.py
│       ├── read_csv.py
│       └── __pycache__
└── util
    ├── __init__.py
    ├── logger.py
    └── __pycache__
```