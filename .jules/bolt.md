## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-06-25 - Efficient string parsing in Tiper modules
**Learning:** Chained string operations (`.trim().split(' ').filter(...)`) create multiple intermediate arrays, degrading performance on high-frequency bot commands.
**Action:** Replaced array-allocating chained string operations with a single regex `.match(/\S+/g) || []` to extract tokens without intermediate arrays.
