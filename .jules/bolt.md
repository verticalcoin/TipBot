## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-05-23 - Optimize string token extraction for message parsing
**Learning:** Parsing strings via chained methods `.trim().split(' ').filter(...)` constructs multiple intermediate arrays, causing unnecessary memory allocation and performance overhead when extracting tokens.
**Action:** Replaced `.trim().split(' ').filter(...)` and similar chained `.split` extractions with `.match(/\S+/g) || []` to efficiently extract tokens in a single operation.
