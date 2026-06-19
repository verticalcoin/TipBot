## 2024-06-19 - [Prevent Internal RPC Errors Leakage]
**Vulnerability:** Internal RPC error messages (such as `err.message` from RPC calls to coin daemons) were being sent directly to users via `message.reply()` in Discord.
**Learning:** This exposes internal server state and potentially sensitive details about the node configuration or underlying coin daemon to untrusted users in the Discord chat.
**Prevention:** Always log `err` internally via `console.error` and return a generic error message (e.g. `An error occurred.`) to the end-user.
