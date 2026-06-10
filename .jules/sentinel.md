## 2025-02-14 - Prevent RPC Error Leakage
**Vulnerability:** Discord RPC daemon error messages (which can contain sensitive backend structure/data) were being passed directly back to Discord users via `message.reply(err.message)`.
**Learning:** `err.message` from RPC calls can expose internals and should never be sent to end-users directly.
**Prevention:** Always log `err` internally via `console.error` and return a generic error message (e.g. 'An internal error occurred. Please try again later.') to the user.
