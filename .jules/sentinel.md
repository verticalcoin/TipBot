## 2024-07-01 - Prevent Exposing Server Paths in Discord Logs
**Vulnerability:** Error stack traces were being appended to Discord moderation channel messages when `config.debug` is enabled, exposing server file paths.
**Learning:** Even internal moderation channels shouldn't receive raw stack traces, as they leak server structure.
**Prevention:** Always log stack traces internally via `console.error()` and send only generic error messages to Discord APIs.
