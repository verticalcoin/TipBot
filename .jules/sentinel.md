## 2025-02-19 - Prevent Information Leakage in Debug Errors
**Vulnerability:** When an exception occurred during command execution and `config.debug` was true, the entire stack trace was appended to the message sent to the Discord logging channel.
**Learning:** External or semi-external platforms (like Discord moderation channels) should not receive full stack traces or server file paths, even in debug modes, as it leaks sensitive server infrastructure and codebase structure.
**Prevention:** Always log full stack traces and sensitive error details internally (e.g., using `console.error()`) rather than sending them to third-party services or users, providing only generic failure messages externally.
