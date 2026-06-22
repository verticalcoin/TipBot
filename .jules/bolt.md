## 2024-06-22 - Optimize String Token Extraction
**Learning:** Using chained `.trim().split(' ').filter(...)` methods for simple token extraction from whitespace-separated strings (like chat commands) is an anti-pattern that creates multiple intermediate array and string allocations. This is especially expensive in hot code paths like message event handlers.
**Action:** Prefer `string.match(/\S+/g) || []` for extracting tokens. For safe individual token access, use `(string.match(/\S+/g) || [''])[index]` to provide a string fallback when chaining further string methods.
