# 🎮 Responsible Gaming API – Overview

Welcome to the documentation wiki for the **Responsible Gaming API**.  
This API is designed to help gambling platforms enforce responsible gaming measures such as self-imposed limits, time restrictions, and game category blocking.

---

## 🛠 Getting Started

To use this API:
- Import the [Swagger/OpenAPI specification](../blob/main/Responsible_Gaming_API.yaml) into [Swagger UI](https://editor.swagger.io/) or [Redoc](https://redocly.github.io/redoc/).
- Use tools like **Postman**, **curl**, or your own client to test requests.

Example `curl` request:
```bash
curl -X POST https://api.example.com/limits/amount \
  -H "Content-Type: application/json" \
  -d '{ "playerId": "12345", "maxLoss": 100 }'
