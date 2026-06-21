## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-05-18 - Optimize message token extraction
**Learning:** Chained string methods like `.trim().split(' ').filter(...)` create intermediate array allocations that can bottleneck command parsing on high-traffic bots. Additionally, `msg.content.split(' ')[0]` can error if not checked.
**Action:** Use `.match(/\S+/g) || []` for extracting non-whitespace tokens to significantly reduce array allocations and improve parsing performance across modules.
