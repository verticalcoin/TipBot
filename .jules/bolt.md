## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-05-18 - Optimize intermediate array allocations in message parsing
**Learning:** Found a widespread codebase-specific pattern where message content was being parsed using chained `.trim().split(' ').filter(...)`. This creates unnecessary intermediate array allocations, adding overhead when processing high-volume messages.
**Action:** Replaced the chained methods with `.match(/\S+/g) || []` across all module files and `bot/bot.js` to efficiently extract non-whitespace tokens without intermediate allocations.
