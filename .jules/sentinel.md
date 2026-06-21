## 2024-05-30 - Prevent Error Stack Trace Exposure in Discord Logs
**Vulnerability:** Error stack traces were appended to error messages sent to Discord log channels when `config.debug` was enabled.
**Learning:** Exposing stack traces to external services like Discord can leak sensitive internal server details such as file paths and module structure.
**Prevention:** Ensure errors are logged internally (e.g. via `console.error()`) and not concatenated into user-facing or external platform messages.
