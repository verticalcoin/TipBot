## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-06-13 - Avoid intermediate array allocations in token extraction
**Learning:** Chaining `.trim().split(' ').filter(...)` for parsing command arguments creates unnecessary intermediate arrays, especially in high-traffic message processors. This is an anti-pattern.
**Action:** Use `.match(/\S+/g) || []` to directly extract non-whitespace tokens in a single pass without intermediate array allocations.
