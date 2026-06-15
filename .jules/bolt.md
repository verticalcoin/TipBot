## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-05-17 - Efficient Token Extraction Pattern
**Learning:** In string parsing, `msg.content.trim().split(' ').filter(...)` allocates intermediate arrays and requires O(N) operations, which is slower than using regex matching for non-whitespace characters.
**Action:** Use `.match(/\S+/g) || []` for token extraction to avoid intermediate array allocations and improve parsing performance. Note: Use `(match || [''])[0]` to safely provide an empty string fallback when chaining methods like `.substring()`.
