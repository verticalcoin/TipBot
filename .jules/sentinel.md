## 2024-07-02 - Fix Stack Trace Leakage via Discord Logging
**Vulnerability:** The application was appending `e.stack` to `msgTxt` which was then sent to a Discord channel if `config.debug` was true. This could leak internal file paths and execution context to anyone with access to that channel.
**Learning:** Error logs intended for moderation channels must be sanitized. Internal stack traces should be logged locally (e.g. `console.error`) rather than broadcasted to external platforms, even within moderation channels.
**Prevention:** Avoid passing raw `e.stack` or `err.stack` to `channel.send()` or `message.reply()`. Always output errors meant for developers to `console.error()` or a secure logging service, and send generic error messages to users.
