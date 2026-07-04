## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-07-04 - [Optimized token extraction]
**Learning:** Codebase-specific performance pattern: Avoid using `.trim().split(' ').filter(...)` for token extraction in message parsing, as it allocates intermediate arrays.
**Action:** Use `.match(/\S+/g) || []` instead to extract words efficiently. Use `(match || [''])[0]` as a safe string fallback when chaining methods if necessary.
