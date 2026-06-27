## 2024-05-24 - Prevent internal RPC error messages from leaking to Discord users
**Vulnerability:** Internal RPC errors from coin daemons (like bitcoind-rpc) were being sent directly to Discord users via `message.reply(err.message)`.
**Learning:** Sending raw error messages from backend services to end-users can leak sensitive information about the infrastructure or internal state, which violates the principle of failing securely.
**Prevention:** Always catch errors and log them internally (e.g. `console.error(err)`) while sending a generic, safe error message to the user (e.g. 'An internal error occurred.').
