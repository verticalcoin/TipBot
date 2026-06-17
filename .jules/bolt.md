## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-06-17 - Fast token extraction without array allocation
**Learning:** Found that message parsing using `.trim().split(' ').filter(...)` causes unnecessary intermediate array allocations, taking 10x longer.
**Action:** Replaced chained string/array methods with `.match(/\S+/g) || []` for fast token extraction. Used fallback `|| ['']` when accessing index `[0]` specifically to allow `.substring()` calls.
