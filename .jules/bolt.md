## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-05-18 - String tokenization optimization for Discord messages
**Learning:** The codebase repeatedly used a chained pattern (`msg.content.trim().split(' ').filter(n => n !== '')`) to tokenize Discord messages. This created unnecessary intermediate array allocations and required multiple passes over the string.
**Action:** Replaced the chained pattern with native RegEx matching (`msg.content.match(/\S+/g) || []`), avoiding intermediate arrays and loops. Used `(match || [''])[0]` safely to handle potential `undefined` indices when chaining methods.
