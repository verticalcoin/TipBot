## 2024-05-17 - O(N) lookup optimizations for Discord.js
**Learning:** Found two O(N) operations in bot.js and module Tipper scripts when looking up members or guild count.
**Action:** Replaced `bot.guilds.array().length` with `bot.guilds.size` (O(1)) and `message.guild.members.find('id', recipient)` with `message.guild.members.get(recipient)` (O(1)).

## 2024-05-18 - Optimize token extraction with Regex
**Learning:** Codebase-specific performance pattern: `String.prototype.trim().split(' ').filter(...)` is an anti-pattern for token extraction because it allocates intermediate arrays.
**Action:** Prefer using `.match(/\S+/g) || []` for message parsing to efficiently extract tokens and avoid unnecessary array allocations.
