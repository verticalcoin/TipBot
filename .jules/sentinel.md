
## 2024-05-18 - Prevent RPC Internal Error Leakage to Users
**Vulnerability:** The internal daemon/RPC errors from `.sendFrom` were being passed directly to discord via `message.reply(err.message)`.
**Learning:** This could expose infrastructure details, node info, or other unexpected sensitive information when an internal command fails.
**Prevention:** Instead of exposing `err.message` directly in the reply, catch it, log it internally for administrators with `console.error(err);`, and return a generic user-facing message like `'An internal error occurred.'`. Make sure to chain `.catch(() => {})` on `message.delete(10000)` to prevent uncaught exceptions if the message is deleted before 10s.
