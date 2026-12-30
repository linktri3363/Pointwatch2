> [!CAUTION]
> # 🛑 DO NOT CONTACT ME IN GAME ABOUT THIRD-PARTY CONTENT OR ADD-ONS 🛑
> **This means no tells, no party chat, no linkshell chat. Do not bring it up in game at all.**

# PointWatch2

A Windower 4 addon for Final Fantasy XI. Shows your XP, merits, job points / CP and Exemplar Points in one text box, with how much you're earning per hour. In Dynamis it also tracks your time limit.

**Version:** 1.1 · Based on PointWatch by Byrth. Modified by Linktri.

> The same readout is also built into [EnemyBar2](https://github.com/linktri3363/EnemyBar2) (`//eb pw`). You don't need both.

## Installation

1. Put the files in `Windower/addons/pointwatch2/`.
2. If you use the original PointWatch, unload it first: `//lua unload pointwatch`. Both use `//pw`.
3. In game: `//lua load pointwatch2`
4. To load it every time, add `lua load pointwatch2` to `Windower/scripts/init.txt`.

Your settings are saved in `data/settings.xml`, created the first time you load it.

## Commands

| Command | What it does |
|---|---|
| `//pw show` / `//pw hide` | Show or hide the text box |
| `//pw pos <x> <y>` | Move the box (`pos_x` and `pos_y` move it one way) |
| `//pw font <name>` | Font, e.g. `//pw font Courier New` |
| `//pw size <n>` | Text size |
| `//pw color <r> <g> <b>` | Text color, 0-255 each |
| `//pw alpha <n>` / `//pw transparency <0-1>` | How solid the text is |
| `//pw bg_color <r> <g> <b>` | Background color, 0-255 each |
| `//pw bg_alpha <n>` / `//pw bg_transparency <0-1>` | How solid the background is |
| `//pw pad <n>` | Space around the text |
| `//pw reset` | Start the counters and rates over |
| `//pw reload` / `//pw unload` | Reload or unload the addon |

## Changing what it shows

`data/settings.xml` has two strings, `default` and `dynamis`. Each is a line of Lua code that builds the text, so you can change the numbers, order and wording. A mistake there gives an unhelpful error, so keep a copy of the original.

You can use these values:

**Experience**

| Value | What it is |
|---|---|
| `xp.current` | Current Experience Points (number from 0 to 55,999 XP) |
| `xp.tnl` | Number of Experience Points in your current level (number from 500 to 56,000) |
| `xp.rate` | Current XP gain rate per hour. This is calculated over a 10 minute window and requires at least two gains within the window. |
| `xp.total` | Total Experience Points gained since the last time the addon was loaded (number) |
| `xp.job` | Your current main job. |
| `xp.job_abbr` | The three-letter abbreviation of your current main job. |
| `xp.job_level` | Level of your current job. |
| `xp.sub_job` | Your current subjob. |
| `xp.sub_job_abbr` | The three-letter abbreviation of your current subjob. |
| `xp.sub_job_level` | Level of your current support job. |

**Limit points and merits**

| Value | What it is |
|---|---|
| `lp.current` | Current Experience Points (number from 0 to 55,999 XP) |
| `lp.tnm` | Similar to a "To Next Level", but this value is always 10,000 because that's always the number of Limit Points per merit point. |
| `lp.number_of_merits` | Number of merit points you have. |
| `lp.maximum_merits` | Maximum number of merits you can store. |

**Capacity and job points**

| Value | What it is |
|---|---|
| `cp.current` | Current Capacity Points (number from 0 to 29,999 CP) |
| `cp.rate` | Current CP gain rate per hour. This is calculated over a 10 minute window and requires at least two gains within the window. |
| `cp.total` | Total Capacity Points gained since the last time the addon was loaded (number) |
| `cp.tnjp` | Similar to a "To Next Level", but this value is always 30,000 because that's always the number of CPs per job point. |
| `cp.number_of_job_points` | Number of job points you currently have on your current job. |

**Exemplar points**

| Value | What it is |
|---|---|
| `ep.current` | Current Exemplar Points |
| `ep.rate` | Current Exemplar Points gain rate per hour. This is calculated over a 10 minute window and requires at least two gains within the window. |
| `ep.tnml` | Required Exemplar Points for your next Master Level |
| `ep.master_level` | Master Level of your current job. Will be incorrect during Level Sync. |

**Sparks**

| Value | What it is |
|---|---|
| `sparks.current` | Current number of RoE Sparks (number between 0 and 99,999) |
| `sparks.maximum` | Maximum number of RoE Sparks (always 99,999) |

**Unity accolades**

| Value | What it is |
|---|---|
| `accolades.current` | Current number of Unity Accolades (number between 0 and 99,999) |
| `accolades.maximum` | Maximum number of Unity Accolades (always 99,999) |

**Dynamis**

| Value | What it is |
|---|---|
| `dynamis.KIs` | Series of Xs and Os indicating whether or not you have the 5 KIs. |
| `dynamis.entry_time` | Your Dynamis entry time, in seconds. If the addon is loaded in dynamis, this will be the time of addon load. |
| `dynamis.time_limit` | Your current Dynamis time limit, in seconds. If the addon is loaded in dynamis, you will need to gain a KI for this to be accurate. |
| `dynamis.time_remaining` | The current dynamis time remaining, in seconds. Will not be accurate if the addon is loaded in dynamis. |

**Abyssea**

| Value | What it is |
|---|---|
| `abyssea.amber` | Amber light estimation |
| `abyssea.azure` | Azure light estimation |
| `abyssea.ruby` | Ruby light estimation |
| `abyssea.pearlescent` | Pearlescent light estimation |
| `abyssea.golden` | Gold light estimation |
| `abyssea.silvery` | Silvery light estimation |
| `abyssea.ebon` | Ebon light estimation |
| `abyssea.last_time` | The last time you got a time message, in seconds.  Not implemented |
| `abyssea.time_limit` | The current abyssea time remaining, in seconds. Approximate to the minute, not fully implemented |
| `abyssea.time_remaining` | The current abyssea time remaining, in seconds. Approximate to the minute, not fully implemented |

## Version history

**PointWatch2**

- **1.1**: Fixed `//pw reload` and `//pw unload`, which acted on the original PointWatch. `//pw font` now takes one font name, spaces included.

**Original PointWatch**

- **0.211112**: Added ep.current, ep.rate, and ep.tnml.
- **0.150811**: Changed job_points from a char to a short.
- **0.150201**: Added Unity Accolades.
- **0.141111**: Adjusted Pointwatch to account for a recent packet change.
- **0.141101**: Reversed my versioning scheme, adjusted the limit point and experience point calculations slightly.
- **0.101214**: Made pointwatch hide itself while zoning.
- **0.062014**: Added lp.maximum_merits.
- **0.050214**: Fixed the Dynamis clock. Added Abyssea lights.
- **0.042314**: Addition of strings system
- **0.042014**: Addition of strings system
- **0.041214**: Initial commit
