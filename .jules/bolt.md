## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-06-27 - Optimize message token extraction to reduce array allocations
**Learning:** Parsing Discord messages using chained string methods like `.trim().split(' ').filter(...)` repeatedly creates and discards temporary arrays for every message, unnecessarily increasing memory pressure.
**Action:** Replaced `.trim().split(' ').filter(...)` in bot/bot.js and all `*Tipper.js` modules with regex-based token extraction `.match(/\S+/g) || []`. This natively finds non-whitespace token sequences, drastically reducing intermediate object creations per message event.
