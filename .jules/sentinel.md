## 2024-05-19 - Prevent Sensitive Information Leakage in Error Messages
**Vulnerability:** Discord bot commands exposed internal RPC error message strings directly to Discord users via `message.reply(err.message)`.
**Learning:** Returning unhandled RPC daemon errors directly exposes node path info, JSON-RPC parsing internals, and daemon specific error contexts which an attacker can utilize to learn internal infrastructure structure.
**Prevention:** Always `console.error` the raw error for developer observability, but return a generic, static user-friendly string to the end user.
