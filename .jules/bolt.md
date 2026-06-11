## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-05-24 - Token Extraction Optimization
**Learning:** For extracting words from a string, using `.match(/\S+/g) || []` is significantly more memory-efficient than chaining `.trim().split(' ').filter(...)`, as it avoids creating multiple intermediate arrays.
**Action:** Replace `split.filter` chains with regex matching for simple word splitting in message processing.
