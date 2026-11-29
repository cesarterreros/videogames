# Crystal Grove store listing

The text for the live experience's **Game details** page (Creator Dashboard → the game → Publish settings → Game details, or Studio's File → Publish window). Written in batch 6, task 8. Pasted in task 9 (launch step 3). No personal data, no prices, no promotional claims.

**Rules this text follows** ([Game descriptions](https://create.roblox.com/docs/production/publishing/descriptions.md), [Publish games](https://create.roblox.com/docs/production/publishing/publish-games-and-places.md), [Genres](https://create.roblox.com/docs/production/publishing/experience-genres.md), read 2026-11-29):

- The description has a **1,000-character limit**; the first ~160 characters are the "hook" shown in search results and on mobile before the description is expanded.
- The first sentence says what the game is; no repeated or irrelevant keywords (they can get the game demoted); no tags or hashtags; no list of controls; **appropriate for all ages**.
- One or two emojis in the name are fine.
- The genre can be changed only **once every three months**.
- From our own specs: every number comes from `Config` at **base odds** (the MVP amendment); no "you'll lose it" pressure and prices only as Roblox reports them (monetization guardrails). The text fits both launch audiences of plan change K (16+ first, all ages later): no wording aimed at an age group.

## Title

```text
Crystal Grove 💎
```

## Genre

**Simulation → Incremental Simulator.** Roblox defines it as "progression involves simple repetitive actions to increase a counter. As players progress, they often unlock new capabilities": plant, grow, shatter, buy better seeds. Idle was rejected because the player acts all the time.

## Description

Paste everything inside the box. The first paragraph is the hook (under 160 characters).

```text
💎 Crystal Grove is a crystal growing game: plant glowing crystals in your own cave, shatter them for coins and hunt rare Prismatic mutations!

Buy rarer seeds and more pedestals and climb from Quartz to Voidheart: 10 crystal types that take 20 seconds to 8 hours to grow.

🎲 Every crystal rolls a size and a mutation when it is planted. Base odds:
Sizes: Normal 88%, Big 10%, Huge 1.8%, Colossal 0.2% (1 in 500)
Mutations: Glowing 6%, Molten 1.2%, Prismatic 0.15% (about 1 in 667)
Mutation chances are doubled during the Crystal Surge (the first 5 minutes of every hour, UTC) or with a Luck Boost, and tripled with both. Size odds never change.

⏳ Leave a ready crystal to overgrow: +10% per hour, up to +50%.
📖 Fill the Crystal Codex, keep a daily streak and finish daily goals.
🏆 Grow the biggest crystal of the week for the hub leaderboard.
👥 Up to 6 players per server, each with a cave.

Robux can make crystals grow faster, never bigger. All odds are shown in game.
```

Length: see **Checks** below.

## What's inside (passes and products)

For reference, and for the pass and product descriptions in task 9. Not part of the 1,000 characters. Names are the in-game names (`roblox/src/shared/Strings/en.luau`); prices are left out because Roblox reports them and Managed Pricing can change them after week 1.

**Game passes (5)**

| Pass | What it does |
|---|---|
| Fast Grow | Crystals grow 2× faster (the growth phase only; overgrowth is unchanged) |
| Double Coins | 2× coins from shattering |
| Extra Pedestals | +3 pedestals (11–13) |
| Auto Shatter | Ready crystals shatter and replant while you play |
| VIP | Gold name tag, sparkle trail and a crown on the board |

**Developer products (10)**

| Product | What it gives |
|---|---|
| Instant Grow S | Finishes one crystal with up to 15 minutes left |
| Instant Grow M | Finishes one crystal with up to 2 hours left |
| Instant Grow L | Finishes one crystal, any time left |
| Grow All | Finishes every growing crystal |
| Luck Boost | Mutation chances ×2 for crystals planted in the next 15 minutes (up to 60 minutes can be banked; ×3 at most together with a Surge) |
| Small Coin Pouch | Coins equal to the base value of 5 crystals of your best unlocked seed |
| Medium Coin Pouch | The same for 30 crystals |
| Large Coin Pouch | The same for 100 crystals |
| Seed Bundle | 3 seeds of your best unlocked seed |
| Starter Pack | 1,000 coins, 3 Citrine seeds and 30 minutes of Luck Boost |

Every product has a fixed, stated content; none changes the size roll or overgrowth. Crystals finished with Instant Grow or Grow All don't count for the weekly leaderboard. Where Roblox restricts paid random items for a player, the Coin Pouches, Seed Bundle, Starter Pack and Luck Boost are hidden.

## Where every number comes from (checklist row 10d)

All at **base odds**, files under `roblox/src/shared/`. Odds come from two separate draws at planting (`Rolls.size`, then `Rolls.mutation`; `server/Services/CrystalService.luau:157-158`).

| Claim | Value | Source |
|---|---|---|
| Size odds | Normal 0.88, Big 0.10, Huge 0.018, Colossal 0.002 = 1 in 500 | `Config/Rolls.luau:33-36` |
| Mutation odds | Glowing 0.06, Molten 0.012, Prismatic 0.0015 = 1 in 666.7, shown as "about 1 in 667" | `Config/Rolls.luau:40-42` |
| Colossal **and** Prismatic (thumbnail B) | 0.002 × 0.0015 = 0.000003 = **1 in 333,333** | `Config/Rolls.luau:36,42` |
| Overgrowth | +10 % per hour, cap +50 % | `Config/Rolls.luau:44` |
| Crystal Surge | first 5 minutes of every UTC hour, mutation chances ×2 | `Config/Economy.luau:34-35`, `Logic/Surge.luau` |
| Luck Boost | ×2 for 15 min, 60 min bank, ×3 cap with the Surge; size untouched | `Config/Monetization.luau:81-84`, `Logic/LuckBoost.luau` (`chanceMult`) |
| 10 crystal types, Quartz to Voidheart, 20 s to 8 h | 10 entries; `GrowSeconds` 20 and 28800 | `Config/Seeds.luau:23,113` |
| 6 players per server | `MaxPlayers = 6`, `PlotCount = 6` | `Config/Game.luau:25-26` |
| Fast Grow, Double Coins | `GrowMult = 0.5`, `CoinMult = 2` | `Config/Monetization.luau:53-54` |
| Extra Pedestals | `PassPedestals = 3` above `MaxCoinPedestals = 10` | `Config/Economy.luau:19-20` |
| Instant Grow S / M | `MaxSeconds` 900 / 7200 | `Config/Monetization.luau:60-61` |
| Coin Pouches | `Mult` 5 / 30 / 100 × the best seed's `BaseValue` | `Config/Monetization.luau:65-67`, `Logic/Economy.luau` (`goalReward`) |
| Seed Bundle, Starter Pack | `Count = 3`; 1,000 coins, 3 Citrine, 30 min | `Config/Monetization.luau:68-69` |

If any of these config values is tuned after launch, this doc and the live description change in the same commit.

## Checks

Run 2026-11-29 (task 8) on the text inside the Description box (trailing newline removed).

- **Length:** 971 characters (Unicode code points), 976 UTF-16 units, 988 UTF-8 bytes; 990 UTF-16 units if every newline is saved as CRLF. All under 1,000, whichever way Roblox counts. The hook is 141 characters (limit ~160).
- **Numbers:** every number in the title, description and "What's inside" is in the source table above, read from the config files on 2026-11-29.
- **Personal data:** none (no name, email, account ID, username, local path or key).
- **Still to check in task 9:** that the Game details box accepts the whole text unchanged (Roblox doesn't say whether emojis and newlines count as 1 or 2).

If the description is edited, recount it with any tool that counts UTF-16 units and keep it under 1,000.
