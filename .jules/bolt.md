## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-06-19 - Efficient Token Extraction

**Learning:** Replacing `.trim().split(' ').filter(...)` with `.match(/\S+/g) || []` efficiently avoids intermediate array allocations and overhead when extracting words/tokens from a string. It reduces memory usage and speeds up parsing user commands. Wait to use regex with array destructuring or access directly on `match` result to provide a safe string fallback when chaining methods like `.substring()`.

**Action:** Whenever command words or tokens are extracted from `msg.content`, use `.match(/\S+/g) || []` instead of chaining `.trim()`, `.split()`, and `.filter()`. Ensure fallback arrays handle `undefined` indices appropriately.
