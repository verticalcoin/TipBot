## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-05-18 - String token extraction optimization
**Learning:** The codebase-specific performance pattern of parsing string messages to extract words used chained `.trim().split(' ').filter(...)`. This creates multiple intermediate arrays, causing unnecessary heap allocations.
**Action:** Replaced `.trim().split(' ').filter(...)` with `.match(/\S+/g) || []` to extract tokens more efficiently without creating intermediate arrays.
