# Busking Pro: FiveM music script with bands and a rhythm game (Qbox, QBCore, ESX)

> **This is the documentation of Busking Pro 1.3.1, a paid script. The script itself is not in this repository.**

**[▶ Play two of the songs in your browser](https://z27mohammed.github.io/cedar-demos/busking/)**, nothing to install, no account.

[![The minigame of Busking Pro](media/demo.gif)](https://z27mohammed.github.io/cedar-demos/busking/)

*UI renders. The backdrops are drawn and are not game screenshots.*

**Get it:** [Busking Pro in our shop](https://cedarscripts.gumroad.com/l/cdr-busking-pro), €7.99, one key per server, updates included. Questions before you buy: [Discord](https://discord.gg/N7MJxzhPAS).

**[Watch the film on YouTube](https://youtu.be/WLuoBshfTTQ)**: the real interface on 3D renders.

The free base script you need: [cdr_busking](https://github.com/z27mohammed/cdr_busking) (MIT)

Pro add-on for the free **cdr_busking**. Drop it in, nothing in cdr_busking needs editing.

- **Song pack**: 6 original hand-made charts (easy / normal / hard). Harder songs pay more (x0.9 / x1.05 / x1.25). Add your own songs in `data/songs.lua` (one character per note, one chord per bar, documented at the top of the file).
- **Band mode**: pick a song, players within 6 m get an invite, everyone plays the same song together, started at one moment, and hears the others. +15% tips per extra member (max 4).
- **Busker licence** at City Hall (NPC, ox_target or [E]). Modes: `off`, `bonus` (licensed = +15%, default) or `required` (no licence, no busking, also for `/busk`). Optional expiry in days.
- **Hotspots**: Legion Square, Del Perro Pier, Vespucci Boardwalk, Vinewood Blvd with bonus tips for licensed buskers (map blips).
- **Reputation**: XP per song, 6 levels, up to +20% tips. Saved per character.
- **Weekly leaderboard**: `/buskboard` or from the menu.
- **New instruments**: bass guitar and bongos (registered into cdr_busking).
- Qbox / QBCore / ESX, ox_lib menus. Languages: English, Italiano, العربية, Deutsch, Français, Español, Português (Brasil), Türkçe, Polski, Nederlands (`setr ox:locale "en"`, `it`, `ar`, `de`, `fr`, `es`, `pt-br`, `tr`, `pl`, `nl`). German, French, Spanish, Brazilian Portuguese, Turkish, Polish and Dutch are new. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS).

## Install
1. Requires `cdr_busking` (free, 1.1.0 or newer recommended), `ox_lib`, `oxmysql`. ox_target optional.
2. `ensure cdr_busking` then `ensure cdr_busking_pro` in server.cfg. The database table is created automatically.
3. Players open **/buskpro**: choose the instrument, pick a song, play solo or as a band.

If you restart `cdr_busking` by hand, run `ensure cdr_busking_pro` afterwards (FXServer stops dependent resources).

### Optional items (bass / bongos)
Players can also pick them from /buskpro without items. To sell them in a shop, add the items.

ox_inventory `data/items.lua`:
```lua
['busking_bass'] = { label = 'Bass Guitar', weight = 3000, stack = false, close = true },
['busking_bongos'] = { label = 'Bongos', weight = 2000, stack = false, close = true },
```
qb-core `shared/items.lua`:
```lua
busking_bass = { name = 'busking_bass', label = 'Bass Guitar', weight = 3000, type = 'item', image = 'busking_bass.png', unique = true, useable = true, shouldClose = true, description = 'Play for tips' },
busking_bongos = { name = 'busking_bongos', label = 'Bongos', weight = 2000, type = 'item', image = 'busking_bongos.png', unique = true, useable = true, shouldClose = true, description = 'Play for tips' },
```

## Config
Everything is in `config.lua` (open): licence mode/price/office, hotspots, difficulty multipliers, level curve, band size/bonus, leaderboard size, instruments. `data/songs.lua`, `bridge/` and `locales/` are open too.

## Exports (server)
```lua
exports.cdr_busking_pro:GetLevel(src)    -- 1..6
exports.cdr_busking_pro:HasLicence(src)  -- boolean
```
Event `cdr_busking_pro:songScored` (src, { song, band, xp, level, tip, mult }).
Client: `exports.cdr_busking_pro:OpenMenu()`.

## FiveM for GTAV Enhanced
The server side starts and passes our self-tests on FiveM for GTAV Enhanced (server build 182) with Qbox. The part that runs on the player's PC has not been tried there yet. Qbox needs ox_inventory 2.48.3 or newer there.

## Support
Discord: https://discord.gg/N7MJxzhPAS · Made by Cedar Scripts

## Changelog
- **1.3.1**
  - The licence check finds our server also after it has moved. Please update before 13 January 2027: older versions cannot confirm a key after that. Nothing else has changed, your key and your `config.lua` stay the same.
- **1.3.0**
  - Seven new languages: Deutsch, Français, Español, Português (Brasil), Türkçe, Polski, Nederlands. Set them with `setr ox:locale`, for example `"de"` or `"pt-br"`. Better wording? Tell us on [Discord](https://discord.gg/N7MJxzhPAS).
  - Without ox_target, the [E] at the licence office stopped working when the server did not answer once. The player now gets a message and can try again.
- **1.2.1**
  - FiveM for GTAV Enhanced gives the id of a player who left to the next one who joins. If somebody left while his profile was loading, that next player could get his level and licence, pay for his licence or end up in his band. The script now checks who it is.
  - The song list did not load on FiveM for GTAV Enhanced, because one line in `data/songs.lua` was not allowed in its newer Lua version. If you keep your own `data/songs.lua` and move to Enhanced, change `bar = bar:gsub(` to `local bar = bar:gsub(` in it.
  - If the licence server never answers a request, the script now stops waiting after 15 seconds and asks again. Before, it waited without end and stayed idle.
- **1.2.0** (needs `cdr_busking` 1.1.0 for all of it; with an older one everything works as before, and the console says so)
  - The six songs have chords, an accompaniment and an ending. Your own songs get them with one line, `chords`, in `data/songs.lua`; songs without it stay as they are.
  - A band starts at one moment, and everybody nearby hears all of its instruments.
  - Bass and bongos have sounds of their own.
  - If the leader leaves while a band is forming, everybody who joined is told. Who did not join is not asked again by the same player for a minute.
- **1.1.2**: player names with special characters can no longer load pictures or turn into links in menus, dialogs and notifications. The leaderboard numbers its lines with #1, #2, #3.

## Licence key
The licence key comes with your purchase. Put `set cdr_license_key "KEY"` in your server.cfg **before** `ensure cdr_busking_pro` (use `set`, not `setr`). One key per server. If you run several of our scripts you can use one key per resource with `set cdr_license_key_<resource> "KEY"`. The script validates the key online when it starts; without a valid key it prints a message and stops. If our licence server cannot be reached, a key that was confirmed on your server in the last 14 days keeps working. The server needs outbound HTTPS. The script reads the current address of our licence server from a small file on GitHub (`raw.githubusercontent.com`, or `z27mohammed.github.io` if that fails), so GitHub sees the IP address of your game server, but never your key. Problems: https://discord.gg/N7MJxzhPAS (terms: LICENSE.txt in the download).

## Italiano
Sei brani originali, bande fino a 4 musicisti, licenze, zone con bonus e classifica settimanale. Si aggiunge allo script gratuito cdr_busking. Interfaccia in italiano. **[Provalo nel browser](https://z27mohammed.github.io/cedar-demos/busking/it/)**

## العربية
<div dir="rtl">

ست مقطوعات أصلية وفرق حتى 4 عازفين ورخص ومناطق بمكافآت ولوحة صدارة أسبوعية. إضافة لسكربت cdr_busking المجاني. الواجهة بالعربية ومن اليمين إلى اليسار. **[جرّبه في متصفحك](https://z27mohammed.github.io/cedar-demos/busking/ar/)**

</div>

## More from Cedar Scripts
All demos: https://z27mohammed.github.io/cedar-demos/ · Free scripts: [cdr_hud](https://github.com/z27mohammed/cdr_hud), [cdr_deathscreen](https://github.com/z27mohammed/cdr_deathscreen), [cdr_busking](https://github.com/z27mohammed/cdr_busking), [cdr_loading](https://github.com/z27mohammed/cdr_loading), [cdr_fireworks](https://github.com/z27mohammed/cdr_fireworks), [cdr_skyline](https://github.com/z27mohammed/cdr_skyline), [cdr_pocket](https://github.com/z27mohammed/cdr_pocket), [cdr_chat](https://github.com/z27mohammed/cdr_chat), [cdr_boombox](https://github.com/z27mohammed/cdr_boombox), [cdr_chess](https://github.com/z27mohammed/cdr_chess)

Text and pictures © Cedar Scripts. The code examples may be used freely in your own scripts.
