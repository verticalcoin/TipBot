## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-05-17 - Optimize String Tokenization in Message Parsing
**Learning:** Found string tokenization logic using chained `.trim().split(' ').filter(...)` which causes intermediate array allocations, reducing performance when parsing incoming messages frequently.
**Action:** Replaced the chain with `.match(/\S+/g) || []` to perform whitespace tokenization directly via regular expression without creating intermediate array references.
