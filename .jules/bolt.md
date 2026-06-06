## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-05-18 - String split optimization
**Learning:** Found multiple instances of chained `.trim().split(' ').filter(...)` to extract tokens from strings in module Tipper scripts. This creates intermediate array allocations.
**Action:** Replaced `.trim().split(' ').filter(...)` with `.match(/\S+/g) || []` to extract tokens efficiently and avoid intermediate array allocations.
