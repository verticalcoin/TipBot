## 2024-05-24 - Prevent RPC Error Leakage
**Vulnerability:** Internal RPC error messages from bitcoind-rpc connections were directly passed to Discord users via `message.reply(err.message)`, potentially exposing sensitive infrastructure details. Additionally, `.catch()` handlers were missing on the subsequent `message.delete()` calls.
**Learning:** Sending raw daemon error messages to end-users is an information disclosure vulnerability. Missing `.catch()` handlers on Discord API calls can crash the bot due to unhandled promise rejections.
**Prevention:** Always log the actual error internally (e.g., `console.error(err)`) and send a generic user-friendly message. Always append `.catch()` to discord.js API calls.
