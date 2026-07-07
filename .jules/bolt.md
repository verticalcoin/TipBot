## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2026-07-07 - Regex Match for String Tokenization
**Learning:** Using `.match(/\S+/g) || []` to extract non-whitespace tokens from a string avoids intermediate array allocations and object creation compared to chaining `.trim().split(' ').filter(...)`.
**Action:** Replaced `.trim().split(' ').filter(...)` and `.split(' ')` with `.match(/\S+/g) || []`.
