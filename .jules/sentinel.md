## 2024-05-24 - Do Not Leak Internal RPC Errors to Users
**Vulnerability:** Internal RPC errors from bitcoind-rpc client were being sent directly to Discord users via `message.reply(err.message)`. This could leak sensitive information about the server or its file paths.
**Learning:** Returning unhandled or verbose internal error details to an external channel violates the principle of failing securely and not exposing internals.
**Prevention:** Always log specific error details internally via `console.error(err)` and respond with generic error messages (e.g., "An internal error occurred.") to external users.
