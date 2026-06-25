## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-05-18 - Optimized Token Extraction in Message Parsing
**Learning:** Found a performance bottleneck where msg.content.trim().split(' ').filter() is allocating multiple intermediate arrays unnecessarily for extracting tokens from incoming messages. This is especially impactful in Discord bots receiving high volumes of messages.
**Action:** Replaced chained methods with a single `.match(/\S+/g) || []` regex pattern which evaluates faster and avoids intermediate array allocations.
