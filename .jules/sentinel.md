## 2024-05-18 - [Prevent Information Leakage via Error Messages]
**Vulnerability:** Internal RPC error messages were passed directly to Discord users via `message.reply(err.message)`.
**Learning:** Returning unhandled or internal error strings from backend components (like `bitcoin` RPC client) to the client can leak sensitive information about the backend system, database, or connection details.
**Prevention:** Always catch internal errors, log them securely on the server side using `console.error()`, and return a generic, user-friendly error message to the client.
