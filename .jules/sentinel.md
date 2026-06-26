
## 2024-06-26 - [MEDIUM] Fix Information Exposure via RPC Errors
**Vulnerability:** The application was passing unhandled RPC connection errors directly to users via Discord messages (`message.reply(err.message)`).
**Learning:** This could leak internal daemon/network information or server configurations if an attacker forced an error state or an unexpected network exception occurred. Discord message limitations must also be considered; raw stack traces can lead to unintended command failures.
**Prevention:** Avoid passing raw `err.message` objects from backend/RPC providers to untrusted clients. Catch and log the detailed errors internally (`console.error(err)`), and provide a safe, generic fallback message to the user (`"An error occurred..."`).
