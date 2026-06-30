## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-05-18 - Avoid chained string allocations for token extraction
**Learning:** The token extraction code `.trim().split(' ').filter(function (n) { return n !== ''; })` used throughout the tip modules allocates intermediate arrays and strings when separating message tokens.
**Action:** Replaced chained methods with `msg.content.match(/\S+/g) || []` to directly extract non-whitespace tokens, avoiding intermediate object allocations. Safely handled empty string edge case by using `(match || [''])[0]` where necessary.
