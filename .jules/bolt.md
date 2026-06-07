## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-05-18 - String tokenization optimization
**Learning:** Found an inefficient string parsing pattern chaining `.trim().split(' ').filter(...)` in all Discord bot command message handlers, causing multiple intermediate array allocations per command.
**Action:** Replaced the pattern with `msg.content.match(/\S+/g) || []` to extract tokens cleanly without creating intermediate filtered arrays. This improves command parsing performance in high-traffic scenarios.
