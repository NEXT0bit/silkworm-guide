# Silkworm Bot - Settings Guide

This explains every setting at the top of `silkworm-beta.lua`, in plain words.
Change only the value after the `=` sign. Keep the quotes around words.

**Two things to know before you start:**

- `true` means "yes, do this". `false` means "no, don't".
- Some settings count in **seconds**, others in **milliseconds (ms)**. 1000 ms = 1 second.

| You want | Write |
| --- | --- |
| 1 second | `1000` ms or `1` second |
| 1 minute | `60000` ms or `60` seconds |
| 1 hour | `3600` seconds |
| 1 day | `86400` seconds |

---

## 1. Bots

```lua
verifyBot = 1
firstBot  = 1
lastBot   = 1
```

| Setting | What it does | Example |
| --- | --- | --- |
| `verifyBot` | Which bot checks the license. This bot also farms like the others. | `1` = bot number 1 does it. You normally never change this. |
| `firstBot` | The first bot in your list that runs this script. | `1` = start from bot number 1. |
| `lastBot` | The last bot in your list that runs this script. | `3` = bots 1, 2 and 3 all work. |

The farm worlds are shared evenly between these bots. Bot 1 takes the first worlds, bot 2 the next ones, and so on.

**Example:** you have 6 farm worlds and 3 bots.
`firstBot = 1`, `lastBot = 3` -> each bot takes care of 2 worlds.

**More bots than worlds?** The extra bots have nothing to do and stop. Lower `lastBot` or add more worlds.

---

## 2. Worlds

```lua
world_items    = "MYITEMROOM"
door_items     = "store123"

world_silkworm = "C:\\Users\\Me\\Documents\\worlds\\farm.txt"
door_silkworm  = "farmdoor"

world_result   = "MYBOLTROOM"
door_result    = "boltdoor"
```

There are these kinds of worlds:

| Setting | What it is for |
| --- | --- |
| `world_items` | **Storage.** The world where food, water and medicine are lying on the ground. The bot picks them up from here. |
| `world_silkworm` | **Farm.** The world (or list of worlds) where your silkworms are. |
| `world_result` | **Result.** The world where the bot drops the silk threads and bolts it collects. |
| `world_water_seed` + `world_water_farm` | **Water farm** (only used when `water_from_harvest` is `true`). Explained in its own section below. |

The `door_...` setting next to each world is the **door ID**: the name you gave to a door you placed in that world. The bot enters through that door. Door IDs **are case-sensitive**: `FarmDoor` and `farmdoor` are two different doors, so copy the exact ID you gave the door.

**Example:** in your storage world you placed a door and set its ID to `storage1`:
```lua
world_items = "MYSILKSTORAGE"
door_items  = "storage1"
```

### Farm worlds: one name, a list, or a file

You can write the farm in three ways.

**One world:**
```lua
world_silkworm = "MYSILKFARM"
door_silkworm  = "FARMDOOR"
```

**A list of worlds** (all use the same `door_silkworm`):
```lua
world_silkworm = { "MYSILKFARM1", "MYSILKFARM2", "MYSILKFARM3" }
door_silkworm  = "FARMDOOR"
```

**A text file** (best if you have many worlds):
```lua
world_silkworm = "C:\\Users\\Me\\Desktop\\worlds\\silkworm.txt"
door_silkworm  = "FARMDOOR"  -- used for worlds that have no door in the file
```

Each line of the file is one world: `WORLD|DOOR|NUKED`

```
MYSILKFARM1|FARMDOOR|0
MYSILKFARM2|FARMDOOR|0
MYSILKFARM3|OTHERDOOR|0
```

- **WORLD** - the world name
- **DOOR** - the door ID in that world (leave empty to use `door_silkworm`)
- **NUKED** - `0` = world is fine. `1` = skip this world. The bot writes `1` here by itself when a world gets nuked, so you don't have to.

You can edit this file while the bot is running. It is re-read at the start of every round.

### Storage and result worlds: backup worlds

`world_items` and `world_result` can also be a list or a file. If the first world gets nuked, the bot switches to the next one.

```lua
world_items = { "MYSILKSTORAGE", "MYSILKSTORAGE2" }
```

A file works the same way as the farm file (`WORLD|DOOR|NUKED` per line, door and nuke columns optional):

```
MYSILKSTORAGE|storage1|
MYSILKSTORAGE2||0
```

How the bot decides what you wrote: a name with letters and numbers only (like `MYSILKSTORAGE`) is a **world name**; a path with `\` `/` `:` or `.` in it (like `C:\\...\storage.txt`) is a **file**. A list in `{ ... }` is world names. All of these work for `world_items`, `world_silkworm`, `world_result`, `world_water_seed` and `world_water_farm`.

**Folder layout:** everything the script itself creates or caches lives in one `TALOS/<SCRIPT_ID>/` folder (for this script: `TALOS/SILKWORM/`, where the license token cache is kept). It is a good home for your world list files too — for example `TALOS/SILKWORM/worlds/farms.txt`. Fleet bots share their live numbers through memory, not files, so nothing else is written to disk.

If every storage (or result) world is nuked, the bot stops and tells you on Discord.

### Water farm worlds (when `water_from_harvest` is `true`)

```lua
world_water_seed = "MYSEEDROOM"
door_water_seed  = "seeddoor"

world_water_farm = "MYWATERFARM"
door_water_farm  = "waterdoor"
```

| Setting | What it is for |
| --- | --- |
| `world_water_seed` | Where the **Water Bucket Seeds** lie on the ground. The bot collects them here. |
| `world_water_farm` | Where the seeds are **planted**. The trees that grow drop water buckets. |

Both support one name, a list `{ "W1", "W2" }` or a file (`WORLD|DOOR|NUKED` per line), same as the other worlds.

- **Seed worlds are tried in order**: no seeds in the first world? The bot checks the next one. Every world empty? It goes back to the **first** one, alerts you on Discord and waits (up to `wait_items_minutes`) — the moment you drop seeds it continues by itself. The alert only fires when the farm really needs seeds (see `water_min_trees` below).
- **Farm worlds are split across the fleet** like the silkworm worlds: each bot plants and harvests in its own farm first. If its own farm has nothing ready, the bot also checks the other bots' farm worlds.
- The bot plants a seed on every **empty tile that sits on a fully solid block** (the bot must be able to stand on top of the block). Make sure your farm is built that way.
- **Enough trees = no seed alert.** The bot asks for seeds only while the farm it is planting holds fewer than `water_min_trees` trees. Once a farm has that many trees standing (growing or ready), the bot stops fetching seeds and waits for them to grow — even if a few free tiles are left.
- The bot punches every ready tree (`tile:canHarvest()`) with auto-pickup turned on (collect range 4), until it holds `water_target` water buckets. A punched tree sometimes **drops its seed back** — the bot picks it up with the water and **plants it straight into the freed tile**, then keeps harvesting; any seeds still left in the backpack are planted into that world's free tiles before the bot moves on (it never asks for extra seeds for this).
- Every time the bot checks a farm world, it also **picks up water buckets lying on the ground** (leftover drops from earlier harvests or other bots) — they count toward `water_target` too.
- **Batch harvesting.** The bot does not run back to the farm for a single ready tree: it waits until at least `water_min_ready` trees are ready (or all of them, when the farm holds fewer than that). It reads the game's growth data (`getExtra().growth` vs `getInfo().growth`), so it knows exactly when the batch is done.
- If nothing is ready and everything is planted, the bot **waits for the batch to grow**: when the trees are more than `water_wait_online_minutes` away it **disconnects and comes back a few seconds before they are ready** (same as the silkworm waits); when they are close it stays online in the lobby and re-checks the farms every `water_check_minutes`. The bot status and the Discord board show when it comes back.
- A nuked farm world is skipped and told on Discord (and marked in the file when the list comes from one). If **every** farm world is nuked, the bot stops. A nuked seed world works like the storage worlds: the bot switches to the next seed world.
- **Turn `water_from_harvest` on only when both world settings are filled in.** If either is empty, the bot stops right away with a clear message in the log.

**First run tip:** the first time you turn this on, the farm needs time to grow. The bot plants everything, then disconnects until the batch is close to ready (`water_min_ready` trees) — that wait can be long on a fresh farm. Planting the farm up in advance (or harvesting a few trees once by hand) avoids it.

---

## 3. Item IDs

```lua
food_id       = 4410
water_id      = 822
water_seed_id = 823
antidote_id   = 782
silkworm_id   = 3316
```

These are the game's item numbers for food, water, water bucket seeds, medicine and the silkworm. **Do not change these** (except `water_seed_id` if the game itself changes its items).

---

## 4. Discord webhooks

```lua
webhook_url    = "https://discord.com/api/webhooks/..."
webhook_notify = "https://discord.com/api/webhooks/..."
webhook_world  = "" -- optional: world reports go here, empty = they go to webhook_notify
```

| Setting | What it does |
| --- | --- |
| `webhook_url` | **The status board.** One message that keeps updating itself: what is in storage, what is in the result world, the water farm state, and one line per fleet bot (worms handled this cycle, worlds done, water in the backpack, last update). In a fleet **only the verify bot posts this board** — the other bots share their numbers through memory (their auto-spam message slots), so the board bot reads them with zero disk reads. Each bot also shares what it last saw in the storage/result worlds, and the board always shows whoever scanned a world last. |
| `webhook_notify` | **The alerts.** A new message every time something happens: a world got nuked, a silkworm died, storage is empty, water seeds are needed, the bot stopped. |
| `webhook_world` | **The world reports** (optional). A new message after the bot finishes checking one silkworm world: every worm in it with its state (ready, growing countdown, sick) and how much food/water it has left. Leave empty = these reports go to `webhook_notify` like before. |

**How to get a webhook URL:** in Discord, open your server -> Server Settings -> Integrations -> Webhooks -> New Webhook -> Copy URL. You can use the same channel for both, or two different channels.

---

## 5. General settings

```lua
delay_place       = 300
delay_plant       = 180
delay_hit         = 160
delay_findPath    = 10
delay_warp        = 3000
delay_drop        = 2000
delay_execute     = 1000
auto_reconnect    = true
give_time         = 250000
water_from_harvest = false
saveThreads       = true
```

All `delay_...` settings are in **milliseconds**.

| Setting | What it does | Example |
| --- | --- | --- |
| `delay_place` | How long the bot waits after giving food, water or medicine to a silkworm, so the game has time to accept it. | `300` = 0.3 seconds. Raise it if items sometimes are not given. |
| `delay_plant` | How long the bot waits after planting a water bucket seed, so the game has time to accept it. | `180` = 0.18 seconds. Raise it if seeds sometimes do not take. |
| `delay_hit` | How long the bot waits after each punch on a silkworm. | `160` = 0.16 seconds. |
| `delay_findPath` | A tiny pause before giving an item after the bot stops walking. | Keep small. |
| `delay_warp` | How long the bot waits after entering a world before it starts working. | `3000` = 3 seconds. Raise it on a slow internet connection. |
| `delay_drop` | How long the bot waits after dropping items on the ground. | `2000` = 2 seconds. |
| `delay_execute` | The pause between bots when they start, so they don't all connect at once. Bot 2 waits this long, bot 3 waits twice as long, and so on. | `1000` = bot 2 starts 1 second after bot 1. |
| `auto_reconnect` | Connect again by itself after a disconnect. | Keep `true`. |
| `give_time` | **When is a silkworm hungry?** The bot gives food or water when the worm has this many **seconds** of food or water left. | `250000` = about 2.9 days left. Lower it = feed later. Higher it = feed earlier. |
| `water_from_harvest` | **Where the water comes from.** `false` = the bot picks up finished water buckets from `world_items` (the old way). `true` = the bot grows its own water: takes Water Bucket Seeds from `world_water_seed`, plants them in `world_water_farm` and harvests the trees. Food and medicine still come from `world_items` either way. | Keep `false` until your water farm is built and stocked with seeds. |
| `saveThreads` | `true` = before the bot goes offline, it drops all threads and bolts in the result world, and picks threads back up when there are 100 of one kind to make a bolt. `false` = everything stays in the backpack. | Keep `true` unless you want threads to stay in the backpack. |

---

## 6. Tweaks

Everything below is inside `tweak = { ... }`.

### Emoji

```lua
emoji = {
    silkworm = "<:worm:111122223333444455>",
    ...
}
```

The small pictures used in the Discord messages. Each one is `<:name:number>`.

**To use your own server emoji:** in Discord, type `\:youremoji:` in chat (with the backslash) and press Enter. Discord shows the code, for example `<:myfood:111122223333444455>`. Copy it here.

### Custom status text

```lua
customStatus = {
    takingCare = "Taking care of silkworms",
    waitingHarvest = "Waiting to harvest at $",
    ...
}
```

The text shown next to the bot in the bot list. Write anything you like.

**`$` is replaced by a time.** So `"Waiting to harvest at $"` shows as `Waiting to harvest at 01 Dec 14:30`.

| Status | When it shows |
| --- | --- |
| `takingCare` | The bot is busy feeding or harvesting. |
| `takingItems` | The bot is picking up items from storage. |
| `waitingHarvest` | Waiting for a silkworm to be ready. `$` = the time. |
| `waitingFood` | Waiting to give food. `$` = the time. |
| `waitingWater` | Waiting to give water. `$` = the time. |
| `banned` | The account got banned. |
| `waitingItems` | Storage is empty, waiting for a restock. `$` = the item name. |
| `farmingWater` | The bot is growing water: harvesting trees or planting seeds. |
| `waitingTrees` | The water trees are still growing and the batch is close, the bot waits online in the lobby. `$` = when the trees are ready. |
| `waitingTreesOffline` | The next water tree batch is far away, the bot is disconnected until shortly before the trees are ready. `$` = the time it comes back online. |

### Silkworm settings

All of these are inside `silkworm = { ... }`.

| Setting | Unit | What it does | Example |
| --- | --- | --- | --- |
| `wait_online_minutes` | minutes | If the next harvest or feeding is sooner than this, the bot stays online instead of logging off. | `10` = less than 10 minutes away, stay online. |
| `harvest_reconnect_lead` | seconds | The bot comes back online this long **before** a silkworm is ready — and before a water tree batch is ready (see `water_wait_online_minutes`). | `10` = 10 seconds early. |
| `silkworm_ready_time` | seconds | How long a silkworm needs before it can be harvested. | `86400` = 24 hours. **Do not change** unless the game changes it. |
| `feed_online_time` | seconds | Wake the bot up to feed when a worm has this much food or water left. | `172800` = 48 hours left. Keep this **lower** than `give_time`, or the bot wakes up and has nothing to do. |
| `harvest_walk_poll` | ms | How often the bot checks "did I finish walking?". | Keep at `50`. |
| `harvest_walk_timeout` | ms | Give up waiting to reach a silkworm after this long. | `5000` = 5 seconds. Raise it on big or laggy worlds. |
| `harvest_hit_settle` | ms | After a punch, wait up to this long to see if it worked before punching again. | `1000` = 1 second. |
| `harvest_max_tries` | punches | Max punches per silkworm per visit. Too many punches can break the worm. | `3` |
| `harvest_retry_delay` | ms | If the worm still did not harvest, rest this long before moving on. | `10000` = 10 seconds. |
| `care_max_tries` | tries | Max tries to give medicine, water or food to one silkworm before giving up for now. | `10` |
| `harvest_requeue_delay` | seconds | If a silkworm could not be harvested or fed, come back and check again after this long. | `1800` = 30 minutes. |
| `harvest_requeue_max` | tries | How many times one silkworm is retried before the bot stops trying this round. | `12` |
| `status_utc_offset` | hours | Your timezone, used for the clock times in the bot status and Discord messages. | `7` = WIB (Indonesia). `0` = UK time. `-5` = New York. `8` = Singapore/China. |
| `reconnect_warp_max` | tries | How many times the bot tries to enter a world after reconnecting before giving up. | `10` |
| `webhook_update_delay` | ms | How often the status board refreshes while the bot is waiting. | `60000` = every minute. |
| `wait_items_minutes` | minutes | Storage or water seeds are empty: how long the bot waits for a restock before it stops. | `30` = 30 minutes. |
| `items_check_delay` | ms | While waiting for a restock, how often the bot looks at the ground for new items. | `10000` = every 10 seconds. |
| `auto_restart` | true/false | When every world is done, start the whole round again from the beginning. | `true` = runs forever. `false` = stops after one round. |
| `cycle_rest_minutes` | minutes | After one round is done, rest this long before starting the next. | `5` |
| `silkworm_max_age` | seconds | A silkworm dies by itself when it gets this old. | `1728000` = 20 days. **Do not change** unless the game changes it. |
| `feed_stop_before_death` | seconds | Don't feed a silkworm that has less than this long left to live (it would die before eating it). | `86400` = 1 day. |
| `verify_wait_minutes` | minutes | How long the other bots wait for the license check before stopping. | `5` |
| `token_refresh_seconds` | seconds | The license bot only asks for a new license when the current one is about to run out. | `600` = 10 minutes before it runs out. |
| `backpack_alert_minutes` | minutes | How far apart the "backpack full" alerts are while the problem lasts. | `30` = one alert every half hour. |
| `water_target` | buckets | Stop harvesting water trees once the bot holds this many water buckets. | `200` |
| `water_min_trees` | trees | When a farm already has this many water trees standing (growing or ready), the bot stops fetching seeds for it and waits for them to grow instead of asking you for a restock. `0` = always fetch seeds (old behavior). Set it near the number of trees your farm usually ends up with after one planting run — if the bot still asks too early, raise it; if it waits on too few trees, lower it. | `50` |
| `water_min_ready` | trees | The bot only goes back to harvest when at least this many water trees are ready, so one ready tree does not send it to the farm alone. A farm with fewer trees than this is harvested once all of its trees are ready. `0` = go back for the first ready tree (old behavior). | `60` |
| `water_wait_online_minutes` | minutes | When the next tree batch is ready later than this many minutes from now, the bot disconnects and comes back `harvest_reconnect_lead` seconds before they are ready (the Discord board shows the return time). While closer than that, it stays online in the lobby. | `10` |
| `water_check_minutes` | minutes | While every water tree is still growing, the bot waits in the lobby and re-checks the farms this often. | `5` |

---

## Common changes

**I want to use more bots**
Change `lastBot` to the last bot number running the script. Add more farm worlds so every bot has one.

**I want to add more farm worlds**
Add a line to your farm file, or add the world name to the list. The bot re-reads it at the start of every round.

**The bot feeds too early / too late**
Change `give_time`. Higher = feeds earlier. Lower = feeds later.

**I want the Discord times to match my clock**
Change `status_utc_offset` to your timezone in hours.

**My internet is slow, the bot misses things**
Raise `delay_warp` (try `5000`) and `delay_place` (try `500`).

**A world got nuked**
Nothing to do. The bot skips it and writes `1` in the farm file. Replace the world name in the file with your new one. Storage, result and seed worlds switch to their next backup by themselves — **but only if you listed more than one**. A single storage/result/seed world is fully supported and works the same day to day; if that one world gets nuked there is no backup to switch to, so the bot tells you on Discord and stops. Add a second world (list or file) whenever you want automatic failover.

**I want to switch to growing my own water**
1. Build the farm world: rows of **fully solid blocks** with room to walk on top of them (the seed goes on the empty tile above each block).
2. Put Water Bucket Seeds on the ground of the seed world.
3. Fill in `world_water_seed` / `door_water_seed` and `world_water_farm` / `door_water_farm`.
4. Set `water_from_harvest = true` and restart the script. The bot plants everything, harvests ready trees up to `water_target`, and keeps the cycle going. Food and medicine still come from `world_items`.

**The script stopped and the log says "SCRIPT ERROR! Code: ERR-XXXXXX"**
An unexpected internal error happened. Send the **error code** (also shown in the bot status and in the alert webhook) to support — that code is all that is needed to find the problem. Restarting the script after the same crash always produces the same code.

**I don't want alerts, only the status board**
Leave `webhook_notify = ""` empty (and `webhook_world` too — otherwise world reports still arrive).

**The bots keep running out of water**
Turn `water_from_harvest` on (build the water farm first — see the water farm section above), or keep more water stocked in `world_items`.

**The water farm has nothing ready and the bot just waits**
That is normal: the bot plants every free tile, then waits in the lobby (`water_check_minutes` between checks) until the trees are ready. It resumes harvesting by itself.
