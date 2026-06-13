## 2024-06-13 - [CRITICAL] Fix Information Leakage via RPC Error Messages
**Vulnerability:** The application was passing internal unhandled RPC error messages directly to Discord users via `message.reply(err.message)`. This exposes internal paths, system configurations, or potential backend failure modes to public users.
**Learning:** Returning `err.message` from RPC requests in Discord bots is a critical information leakage risk. All user-facing error messages must be generic (e.g., "An error occurred."), and the full error stack should only be logged internally.
**Prevention:** Never pass raw error messages to user responses. Catch exceptions, print them securely to the internal logs with `console.error()`, and output a safe, generic message to the user facing channels.
