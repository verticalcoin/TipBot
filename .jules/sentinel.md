## 2026-07-04 - Prevent stack trace exposure in Discord error logging
**Vulnerability:** The application was appending full error stack traces to Discord moderation log messages when debug mode was enabled.
**Learning:** By appending error stack traces directly to messages broadcasted through an external platform API like Discord, sensitive internal server details and file paths could be exposed to unauthorized users in the log channel.
**Prevention:** In external-facing event logging, securely log detailed stack traces internally (e.g., via `console.error(e.stack)`) while ensuring only generic or stripped down error summaries are appended to public/moderation logs.
