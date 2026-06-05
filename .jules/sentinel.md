## 2025-06-05 - Do not leak error stack traces to Discord
**Vulnerability:** Leaking sensitive application details and paths by sending error stack traces to Discord logs when config.debug is enabled. Also, sending exact internal bitcoind-rpc error messages to Discord users directly when commands fail.
**Learning:** Error logs were being concatenated to Discord moderation channel messages and direct user replies (`err.message` from RPC). This exposes server file paths, dependency structures, and internal daemon logic which attackers could leverage.
**Prevention:** Never append `e.stack` to messages sent over external APIs (like Discord). Log `e.stack` and `err` internally via `console.error` and provide generic user-friendly responses instead.
