# Gemini Error Log Analyzer

A small FastAPI service that uses Google's Gemini API to analyze application
errors and logs. It returns a concise JSON summary, severity level, and
recommended next steps.

## Requirements

- Python 3.14 or later
- [uv](https://docs.astral.sh/uv/)
- A Gemini API key

## Setup

Install the dependencies:

```powershell
uv sync
```

Set your Gemini API key:

```powershell
$env:GEMINI_API_KEY = "your-api-key"
```

The service also accepts `GOOGLE_API_KEY` if you already use that environment
variable.

Optionally override the default model:

```powershell
$env:GEMINI_MODEL = "gemini-2.5-flash"
```

Start the server:

```powershell
uv run uvicorn main:app --reload
```

The interactive API documentation is available at
`http://127.0.0.1:8000/docs`.

## Analyze Logs

Send a `POST` request to `/chat` with the service name, error message, and logs:

```powershell
$body = @{
  service = "payment-service"
  error = "Database connection pool exhausted"
  logs = @"
2026-06-01 10:15:21 ERROR [payment-service] HikariPool-1 - Connection is not available, request timed out after 30000ms.
2026-06-01 10:15:25 ERROR [payment-service] org.postgresql.util.PSQLException: FATAL: remaining connection slots are reserved for non-replication superuser connections
"@
} | ConvertTo-Json

Invoke-RestMethod `
  -Method Post `
  -Uri "http://127.0.0.1:8000/chat" `
  -ContentType "application/json" `
  -Body $body
```

Example JSON request:

```json
{
  "service": "payment-service",
  "error": "Database connection pool exhausted",
  "logs": "ERROR HikariPool-1 - Connection is not available"
}
```

Example response:

```json
{
  "summary": "The payment service cannot acquire a PostgreSQL connection because the available connection capacity is exhausted.",
  "severity": "HIGH",
  "recommendation": "Inspect active database sessions, identify leaked or long-running connections, and review the application pool size against the PostgreSQL connection limit."
}
```

The possible severity values are `LOW`, `MEDIUM`, `HIGH`, and `CRITICAL`.

## Troubleshooting

- HTTP `422`: confirm the request contains non-empty `service`, `error`, and
  `logs` fields.
- HTTP `500`: set `GEMINI_API_KEY` or `GOOGLE_API_KEY` before starting the
  server.
- HTTP `502`: review the returned error detail for an upstream Gemini API
  issue, such as an invalid API key or unavailable model.

## Security

Do not commit API keys. Store them in environment variables or a local `.env`
file. The `.env` file is excluded by `.gitignore`.
