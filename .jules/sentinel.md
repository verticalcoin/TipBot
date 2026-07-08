## 2024-06-03 - Exposing Internal RPC Errors to Users
**Vulnerability:** Internal RPC errors were being directly sent to users in Discord via `message.reply(err.message)`, exposing system internals and sensitive backend details.
**Learning:** Direct pass-through of backend errors (like `bitcoind-rpc` connection errors) to frontend interfaces like Discord messages creates a significant information leakage risk.
**Prevention:** Always log full errors internally via `console.error(err)` and present only generic, sanitized error messages (e.g., "An error occurred") to end-users.
