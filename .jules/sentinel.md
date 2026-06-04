## 2024-05-18 - Internal Error Message Leakage
**Vulnerability:** The tipbot modules catch exceptions directly from the backend bitcoin RPC client and pass the raw `err.message` string via `message.reply()` to Discord users.
**Learning:** Sending raw internal exception messages to untrusted users via Discord APIs could expose internal backend logic, connection details, wallet issues or paths which poses a security risk.
**Prevention:** Catch the exceptions, log them to the console (for administrators to trace and resolve the error), and reply to Discord users with a generalized error message like "An internal error occurred."
