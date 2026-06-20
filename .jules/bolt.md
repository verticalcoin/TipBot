## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2026-06-20 - Optimize Token Extraction
**Learning:** Chaining `.trim().split(' ').filter(...)` for parsing discord message commands creates unnecessary intermediate arrays and closures, which can slow down string processing.
**Action:** Use `.match(/\S+/g) || []` instead to perform equivalent token extraction efficiently.
