## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-05-17 - Optimize Token Extraction in Tipper Modules
**Learning:** For extracting tokens from messages, `.trim().split(' ').filter(...)` is inefficient due to multiple intermediate array allocations.
**Action:** Replaced with `.match(/\S+/g) || []` to optimize memory and performance. Note: Always include a string fallback for specific indexes (e.g., `(match || [''])[0]`) if they are directly chained.
