## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-06-18 - Optimize Message Parsing Array Allocations
**Learning:** Found O(N) array operations chaining in token extraction: `.trim().split(' ').filter(n => n !== '')`. This pattern was repeated across `bot.js` and all Tipper modules, resulting in unnecessary intermediate arrays being allocated and garbage collected for every incoming Discord message.
**Action:** Replaced the chained methods with a single `.match(/\S+/g) || []` which is significantly more memory and CPU efficient, directly returning the required token array without intermediate allocations.
