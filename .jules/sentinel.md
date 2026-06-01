## 2024-06-01 - Prevent RPC Error Information Leakage
**Vulnerability:** The TipBot directly passed internal RPC error messages (`err.message`) to Discord users via `message.reply()`. This could leak sensitive internal details regarding the coin daemons, local network configurations, or internal application states to potentially malicious actors.
**Learning:** Returning unfiltered error messages from backend services (like `bitcoind-rpc`) directly to the user exposes the application's internal workings.
**Prevention:** Always log the full error stack internally (e.g., using `console.error(err)`) for debugging purposes, but return a generic, sanitized error message to the end-user (e.g., 'An error occurred with the transaction.').
