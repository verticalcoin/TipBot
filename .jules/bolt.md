## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-07-03 - Optimize token extraction from string
**Learning:** Chaining `.trim().split(' ').filter(...)` on strings to extract non-whitespace tokens is inefficient as it creates intermediate arrays and involves multiple iterations. This is a common pattern for parsing commands.
**Action:** Use `.match(/\S+/g) || []` to extract non-whitespace tokens in a single pass without intermediate array allocations.
