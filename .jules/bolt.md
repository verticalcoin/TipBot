## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-05-17 - Optimize string tokenization in message parsing
**Learning:** Found instances where token extraction in `bot.js` and module scripts chained `.trim().split(' ').filter(...)`, which results in intermediate array allocations and inefficient empty-string filtering for each incoming message.
**Action:** Replaced these chained array allocations with a more efficient regex-based token extraction (`.match(/\S+/g) || []`), avoiding intermediate arrays and performing much faster while natively omitting empty spaces. Included safe default fallbacks for index access.
