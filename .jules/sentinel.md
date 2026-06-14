
## 2024-05-18 - Information Leakage in Discord Error Replies
**Vulnerability:** The application was passing internal RPC and backend error messages directly to Discord users via `message.reply(err.message)`. This can expose sensitive information about the backend architecture, path names, database setups, and daemon connection configs to an attacker. Additionally, failing to `.catch()` rejected promises on Discord API calls (like `message.delete()`) presented stability/denial-of-service risks.
**Learning:** Returning unhandled or unformatted internal errors to a public channel leaks internal state. Any API interactions should also be defensively coded with proper promise handlers.
**Prevention:** Always log specific error details internally (`console.error(err)`) and return a generic error message (`'An error occurred.'`) to the client. Ensure all Discord API interactions that return promises implement `.catch()` handlers.
