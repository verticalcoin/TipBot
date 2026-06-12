## 2024-06-12 - [Prevent Information Leakage via Error Messages]
**Vulnerability:** Internal RPC error messages were directly passed to Discord users via `message.reply(err.message)`.
**Learning:** Sending raw error messages from internal modules (like bitcoind-rpc) to users can expose sensitive information about the server or infrastructure.
**Prevention:** Catch internal errors, log them using `console.error` for internal debugging, and provide a generic, safe error message to the user.
