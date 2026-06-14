## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-05-24 - Efficient Message Parsing in Discord Bot
**Learning:** The previous message parsing relied on a less efficient chained pattern: `.trim().split(' ').filter(function(n) { return n !== ''; })`. This chained approach creates intermediate array allocations and executes a separate function per element for the filter, making it suboptimal for processing string inputs where all we need are non-whitespace tokens.
**Action:** Replaced `.trim().split(' ').filter(...)` with `.match(/\S+/g) || []`. This avoids intermediate allocations and simplifies the parsing while handling inputs cleanly. For specific extractions such as `.split(' ')[0]`, we now safely use `(match || [''])[0]`.
