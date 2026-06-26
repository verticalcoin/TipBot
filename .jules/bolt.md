## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-05-18 - Optimize message parsing token extraction
**Learning:** Chained operations like `.trim().split(' ').filter(...)` create unnecessary intermediate array allocations, which degrades performance for high-frequency operations like message parsing.
**Action:** Use `.match(/\S+/g) || []` for efficient token extraction without intermediate arrays. Remember to safely handle potential `undefined` indices by using fallback strings like `(match || [''])[0]` when string methods are chained.
