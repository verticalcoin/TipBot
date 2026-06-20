## 2024-05-18 - Information Leakage via RPC Error Messages
**Vulnerability:** Passing raw backend `err.message` from RPC daemons directly to Discord users via `message.reply()`.
**Learning:** This is a systemic pattern across all `*Tipper.js` modules in this codebase. Exposing these internal RPC errors can reveal sensitive internal system paths or network configurations.
**Prevention:** Catch RPC errors, log them internally using `console.error(err)` for debugging, and provide generic, sanitized error responses to the end-user.
