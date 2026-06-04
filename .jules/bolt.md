## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).
## 2024-05-18 - Efficient token extraction for message parsing
**Learning:** Found inefficient chained operations `msg.content.trim().split(' ').filter(function(n) { return n !== ''; })` in `bot/modules/*Tipper.js` which creates multiple intermediate array allocations.
**Action:** Replaced with `.match(/\S+/g) || []` to extract tokens more efficiently with fewer array allocations.
