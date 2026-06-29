## 2026-06-29 - Error Stack Trace Leakage
**Vulnerability:** The discord bot logs unhandled exceptions and command failures to a dedicated Discord moderation channel. If `config.debug` is enabled, it appended the full error stack trace (`e.stack`) to the discord message.
**Learning:** Sending stack traces to public or even moderation channels can expose sensitive information about the internal architecture and server file paths, which malicious users could potentially exploit. Internal errors should only be logged internally.
**Prevention:** Avoid sending detailed error messages or stack traces externally. Use `console.error` for stack traces instead of appending them to strings sent to external platforms.
