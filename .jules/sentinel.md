
## 2026-06-11 - Fix Internal Error Details Leak
**Vulnerability:** The tipbot modules were leaking internal RPC errors (like internal daemons network issues, insufficient funds error details, daemon failures) directly to Discord users via `message.reply(err.message)`. This poses a security risk as it exposes the bot's internal architecture, connection states, and node infrastructure details to untrusted public channels.
**Learning:** Returning `err.message` directly from infrastructure connections (like `bitcoind-rpc`) to external users is risky. Always decouple internal error contexts from user-facing error messages.
**Prevention:** Instead of directly replying with `err.message`, internal errors should be logged using `console.error(err)` for debugging, and a generic, sanitized message like "An error occurred while processing your request." should be sent to the user.
