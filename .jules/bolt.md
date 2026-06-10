## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-05-18 - Optimize message parsing token extraction
**Learning:** Extracting words using chained `.trim().split(' ').filter(...)` on every received message creates unnecessary intermediate arrays and closures, which adds overhead for a high-traffic discord bot parsing messages continuously.
**Action:** Replaced chained array functions with `.match(/\S+/g) || []` to extract non-whitespace tokens in a single fast regex pass without intermediate allocations.
