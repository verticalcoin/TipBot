
## 2024-05-24 - Fix sensitive information leakage in RPC error messages
**Vulnerability:** Internal RPC connection error messages (which may contain internal network or configuration details) were being leaked directly to Discord users via `message.reply(err.message)`.
**Learning:** Returning unhandled or raw errors from a backend system (like bitcoind-rpc) to the frontend (Discord client) exposes internal system details to potential attackers.
**Prevention:** Catch all errors from backend system calls and respond to users with generic error messages while logging the actual `err` object internally for debugging (e.g. using `console.error`).
