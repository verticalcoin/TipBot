
## 2024-05-27 - Fix Information Leakage via RPC Errors
**Vulnerability:** The application was directly returning `err.message` from internal RPC calls to Discord users via `message.reply()`. This can leak sensitive internal details, API structures, or configuration state (Information Leakage).
**Learning:** The tipper modules (`dogeTipper.js`, `ufoTipper.js`, etc.) uniformly used a pattern of `message.reply(err.message)` when catching errors from the `bitcoind-rpc` daemon interactions.
**Prevention:** Always sanitize error messages shown to external users. Log the full error internally (e.g., using `console.error(err)`) and return a generic, friendly error message to the user (`message.reply('An error occurred while processing your request.')`).
