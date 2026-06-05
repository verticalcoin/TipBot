## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-06-05 - Avoid intermediate array allocations in string parsing
**Learning:** Extracting tokens using chained `.trim().split(' ').filter(...)` incurs unnecessary array allocations and performance overhead.
**Action:** Use `.match(/\S+/g) || []` for extracting non-whitespace tokens to avoid intermediate array allocations and improve performance.
