# Telegram Username Checker API — official examples | CheckNumber

CheckNumber Telegram Username Checker API documentation and asynchronous file-based examples for authorized username checks.

- API documentation: https://docs.checknumber.ai/telegram-username-checker
- API base URL: `https://api.checknumber.ai`
- Authentication: `X-API-Key`
- API key environment variable: `CHECKNUMBER_API_KEY`
- License: MIT

## Processing model

This is a file-based asynchronous API. Submit an authorized text file, poll the task until `exported`, then download the result URL. It is not a realtime single-identifier endpoint.

```bash
curl -X POST "https://api.checknumber.ai/v1/tasks" -H "X-API-Key: ${CHECKNUMBER_API_KEY}" -F "file=@examples/usernames.txt" -F "task_type=tg_username"
curl -X POST "https://api.checknumber.ai/v1/gettasks" -H "X-API-Key: ${CHECKNUMBER_API_KEY}" -F "task_id=YOUR_TASK_ID"
```

## Products and limits

| Code | Name | Input | Limits | Result fields | Documentation |
| --- | --- | --- | --- | --- | --- |
| `tg_username` | Registration Checker | username | 1–10,000,000 rows | `username, activated, avatar_url` | [docs](https://docs.checknumber.ai/telegram-username-checker) |

## Response and boundaries

- Treat only an explicit determined result as a positive or negative classification; `undetermined`/`exists=false` is not a negative.
- Authentication keys must come from environment variables or a secret manager; never commit keys or call private/internal endpoints.
- Product prices can change. Check the official pricing page at runtime; this repository intentionally does not hard-code a price.
- Use only identifiers you are authorized to process and follow applicable privacy, platform, and data-protection requirements.

## Runnable examples

Seven self-contained examples are provided under `examples/`: Python, Node.js, Go, Java, C#, PHP, and Shell each implement the full submit → poll → download workflow with HTTP error handling. Set the server-side API-key environment variable before running them.

## Official resources

- `tg_username`: https://docs.checknumber.ai/telegram-username-checker
- Pricing: https://checknumber.ai/pricing
- OpenAPI contract: [openapi.yaml](openapi.yaml)

Documentation updated: 2026-12-14.


## Upload and billing limits verified 2026-10-30

| Task type | Minimum upload | Maximum upload | Minimum billable quantity |
| --- | ---: | ---: | ---: |
| `tg_username` | 1 | 10,000,000 | 500 |

Upload minimum and minimum billable quantity are different. A smaller accepted upload can still be billed at the stated minimum. Zero means no billing floor. A wholly failed/unprocessed task is not charged a fabricated minimum. Check current account pricing before submitting.
