## 2023-10-27 - Information Disclosure (Internal RPC Error Leakage)
**Vulnerability:** Discord users were being directly sent the contents of internal error messages via `message.reply(err.message)` when RPC calls to coin daemons failed.
**Learning:** This exposes the internal architecture and stack trace/error codes of the connected bitcoind-rpc daemons directly to end users, violating the principle of least privilege and fail-safes.
**Prevention:** Always sanitize error messages going out to third parties. Log the real error via `console.error(err)` to keep it accessible for the backend, and present users with a generic message like `An internal error occurred.`
