## 2025-02-21 - Stop Leaking Internal Errors to Discord Users
**Vulnerability:** Internal errors from the RPC connection/daemon were being leaked directly to Discord users via `message.reply(err.message)`. This exposes internal server state and potential paths.
**Learning:** Never pass internal error structures directly to users in error messages, especially over public channels. It is a security risk.
**Prevention:** Catch errors, log them internally using `console.error(err)`, and return a generic error message to the user like "An internal error occurred. Please try again later."
