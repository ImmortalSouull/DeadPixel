# Changelog / История изменений

**Русский** · [English](#english)

## 1.2.3 — 2026-12-21
- Лаунчер теперь на семи языках: английский, русский, немецкий, испанский, польский, бразильский португальский и упрощённый китайский. Открывается на языке Windows, переключатель — вверху.
- Если вышла новая версия, лаунчер покажет её рядом со своим номером; щелчок открывает страницу загрузки. При открытии он один раз спрашивает у GitHub номер версии и ничего о вас не отправляет. `"check_updates": false` в `state.json` выключает проверку.
- Изменился только лаунчер; внутриигровая часть та же, что в 1.2.1.

## 1.2.2 — 2026-12-21
- В отчётах об ошибках больше нет ничего личного, проверено по всему коду на выдуманных игроках: имена (Windows, ПК, Steam, ники), IP-адреса, Steam ID и другие номера, почта и пути к папкам вырезаются из каждого текста до отправки.
- Дампы памяти не отправляются, а сервер отчётов больше не определяет город по адресу отправителя.
- Раньше отчёт о вылете Minecraft мог содержать имена игроков из текста вылета самого Minecraft. Обновитесь, пожалуйста.
- Изменился только лаунчер; внутриигровая часть та же, что в 1.2.1.

## 1.2.1 — 2026-12-10
**Новое (по желанию, выключено по умолчанию):** `tnt_hurts_players=1` в разделе `[deadpixel]` файла config.ini
(`…\Win64\ue4ss\Mods\T2Passthrough\config.ini`): взрывы TNT и криперов Minecraft ранят игрока (хоста или в одиночной
игре) и напарников рядом со взрывом — примерно вдвое слабее, чем врагов, с ослаблением к краю взрыва. Напарники теряют
здоровье через Trepang2 Co-op. Лаунчер хранит настройку в `state.json` (`"tnt_hurts_players": true`) и записывает её в
config.ini при «СОХРАНИТЬ» и «ПОЧИНИТЬ». Без неё всё как в 1.2.0.
**Изменено:** блоки Minecraft (как и стены Trepang2) закрывают игроков от этих взрывов.
**Проверено в кооперативе:** стрелы Minecraft напарника попадают по врагам Trepang2 (одно попадание, без двойного
счёта; убийство засчитывается хосту); каждый напарник стреляет по мобам втроём и вчетвером; уровень кампании
KillCultists вдвоём, включая перезапуск уровня игрой.

## 1.2.0 — 2026-12-10
**Новое: кооператив с Trepang2 Co-op, до 4 игроков.** Нужны DeadPixel 1.2.0+ и Trepang2 Co-op 1.0.31+ у каждого
игрока, режим IP или VPN (Radmin VPN, ZeroTier); хост открывает TCP 25565 (вместе с UDP 7777 для Trepang2 Co-op).
- Minecraft хоста Trepang2 держит общий мир, а Minecraft напарников сам подключается к нему, когда Trepang2 Co-op
  подключается к хосту (и сам выходит, переходит на новый уровень, переподключается).
- Один мир на всех: блоки, мобы, TNT, огонь и воронки одни и те же; у каждого своя камера и своя картинка. Полы у
  всех совпадают: их выравнивает DeadPixel хоста (F8 у хоста — заново для всех).
- Мобы охотятся на всех игроков с DeadPixel, удар моба отнимает у напарника столько же здоровья, сколько у хоста
  (`partner_mob_damage` в config.ini хоста меняет это, 0–200 %). Камуфляж прячет только того, кто его включил.
- Пули, пинки, гранаты (одна воронка на гранату) и режим стройки работают у каждого игрока; удар мечом напарника
  задевает врагов Trepang2. Враги Trepang2 дерутся с мобами рядом с любым игроком. Фокус любого игрока замедляет
  Minecraft для всех.
- Напарника без DeadPixel мобы не трогают. Если у хоста нет DeadPixel, у напарников DeadPixel в этой сессии не
  включается.
- Лаунчер, НАСТРОЙКИ: «Кооп: порт Minecraft» (по умолчанию 25565) и «Кооп: адрес хоста для Minecraft» (пусто =
  адрес из Trepang2 Co-op; нужно, если до хоста достучаться можно только по другому адресу).
**Изменено:** тестовые блоки и выравнивание пола — **F8** (было F6), Minecraft под интерфейсом / поверх — **F10**
(было F7), трассировка кадра — **Ctrl+F10**: F6 и F7 теперь только у Trepang2 Co-op.
**Известные ограничения:** сессии в режиме Steam пока не поддерживаются (DeadPixel в них выключен). Проверено
вчетвером на одном ПК на картах «Орды»; долгие сессии через интернет и кампания почти не тестировались. Взрывы
Minecraft не ранят напарников, броня напарника не смягчает удары мобов. Попадания стрел напарника по врагам Trepang2
пока не проверены.

## 1.1.3 — 2026-12-09
**Новое:** DeadPixel и Trepang2 Co-op (1.0.29 или новее) ставятся в одну игру в любом порядке. Оба мода теперь
используют одну и ту же сборку UE4SS (v3.0.1-1218-g560411f1, ту же, что в Trepang2 Co-op). Установщик никогда не
заменяет более новый UE4SS более старым, добавляет только свою строку в `mods.txt` и свои ключи в
`UE4SS-settings.ini` и не трогает чужие. При удалении DeadPixel UE4SS остаётся, пока им пользуется Trepang2 Co-op.
**Исправлено:** DeadPixel 1.1.2 заменял UE4SS и `mods.txt` и тем самым выключал Trepang2 Co-op. Установка 1.1.3
поверх 1.1.x сама возвращает Trepang2 Co-op в строй. Игровая часть мода не менялась, она просто работает на новом UE4SS.
**Известные проблемы:** в кооп-сессии Trepang2 Co-op DeadPixel пока выключается сам (поддержку кооператива ещё
делаем, в одиночной игре всё работает). Клавиши F6 и F7 заняты в обоих модах, поэтому одно нажатие срабатывает
в обоих.

## 1.2.3 — 2026-12-21
- The launcher speaks seven languages now: English, Russian, German, Spanish, Polish, Brazilian Portuguese and Simplified Chinese. It starts in the language of Windows; the switch is at the top.
- When a newer version is out, the launcher shows it next to its own version number; a click opens the download page. It asks GitHub for the version number once when it opens and sends nothing about you. `"check_updates": false` in `state.json` turns it off.
- Only the launcher changed; the in-game part is the same as 1.2.1.

## 1.2.2 — 2026-12-21
- Nothing personal in error reports any more, checked in the whole code with made-up players: names (Windows, PC, Steam, nicknames), IP addresses, Steam and other ids, mail addresses and folder paths are taken out of every text before it is sent.
- No memory dumps are sent, and the report server no longer works out a city from the sender's address.
- Before this, a report on a Minecraft crash could hold player names from Minecraft's own crash text. Please update.
- Only the launcher changed; the in-game part is the same as 1.2.1.

## 1.2.1 — 2026-12-10
**New (optional, off by default):** `tnt_hurts_players=1` in the `[deadpixel]` section of config.ini
(`…\Win64\ue4ss\Mods\T2Passthrough\config.ini`): Minecraft's TNT and creeper blasts hurt the player (the host, or
you in single player) and the partners near the blast: about half of what an enemy takes, less towards the edge.
Partners lose health through Trepang2 Co-op. The launcher keeps the setting in `state.json`
(`"tnt_hurts_players": true`) and writes it into config.ini on SAVE and REPAIR. Without it everything is as in 1.2.0.
**Changed:** Minecraft's blocks (like Trepang2's walls) shield players from those blasts.
**Checked in co-op:** a partner's Minecraft arrows hit Trepang2's enemies (one hit, no double count; the kill counts
for the host); every partner shoots mobs at 3 and 4 players; the campaign level KillCultists at 2 players, including a
level restart by the game.

## 1.2.0 — 2026-12-10
**New: co-op with Trepang2 Co-op, up to 4 players.** Every player needs DeadPixel 1.2.0+ and Trepang2 Co-op 1.0.31+,
IP mode or a VPN (Radmin VPN, ZeroTier); the host opens TCP 25565 (next to Trepang2 Co-op's UDP 7777).
- The Trepang2 host's Minecraft hosts one shared world, and the partners' Minecraft joins it by itself when Trepang2
  Co-op joins the host (and leaves, follows level changes and reconnects by itself too).
- One world for everyone: the same blocks, mobs, TNT, fire and craters; each player keeps their own camera and
  picture. Everyone's floors line up: the host's DeadPixel levels them (F8 on the host re-levels for everyone).
- Mobs hunt every player with DeadPixel, and a mob's hit costs a partner as much health as it costs the host
  (`partner_mob_damage` in the host's config.ini scales it, 0–200 %). Cloak hides only the player who cloaks.
- Bullets, kicks, grenades (one crater per grenade) and build mode work for every player; a partner's sword swing
  hits Trepang2's enemies. Trepang2's enemies fight mobs near any player. Any player's Focus slows Minecraft for all.
- Minecraft's mobs leave a partner without DeadPixel alone. If the host has no DeadPixel, the partners' DeadPixel
  stays out of that session.
- Launcher, SETTINGS: "Co-op: Minecraft port" (25565 by default) and "Co-op: host address for Minecraft" (empty =
  the address Trepang2 Co-op joined; for when the host can only be reached at another address).
**Changed:** test blocks and re-levelling are on **F8** (was F6), Minecraft before / over the interface on **F10**
(was F7), frame trace on **Ctrl+F10**: F6 and F7 now belong to Trepang2 Co-op alone.
**Known limits:** Steam-mode sessions are not supported yet (DeadPixel stays off in them). Tested with 4 players on
one PC on Horde maps; long sessions over the internet and the campaign have had little testing. Minecraft blasts
don't hurt partners, and a partner's armour doesn't soften mob hits. A partner's arrows hitting Trepang2's enemies
are not checked yet.

## 1.1.3 — 2026-12-09
**New:** DeadPixel and Trepang2 Co-op (1.0.29 or newer) can be installed into the same game in either order. Both
mods now use the same UE4SS build (v3.0.1-1218-g560411f1, the one Trepang2 Co-op ships). The installer never
replaces a newer UE4SS with an older one, adds only its own line to `mods.txt` and its own keys to
`UE4SS-settings.ini`, and leaves the other mod's alone. Uninstalling DeadPixel keeps UE4SS while Trepang2 Co-op
still uses it.
**Fixed:** DeadPixel 1.1.2 replaced UE4SS and `mods.txt` and so switched Trepang2 Co-op off. Installing 1.1.3 over
1.1.x brings Trepang2 Co-op back by itself. The in-game part of the mod is unchanged; it now runs on the newer UE4SS.
**Known issues:** inside a Trepang2 Co-op session DeadPixel switches itself off for now (co-op support is being
built; single player works as before). F6 and F7 are bound by both mods, so one press triggers both.

## 1.1.2 — 2026-11-30
**Новое:** отчёты о вылетах. После игры лаунчер проверяет, не вылетали ли Trepang2 или Minecraft, и отправляет автору
короткий отчёт (текст ошибки и стек, без личных данных). Отключается в НАСТРОЙКАХ → «Отправлять отчёты о вылетах».
Новая лицензия: все права защищены, скачивать только с GitHub и Nexus Mods. Игровая часть мода не менялась (как в 1.1.1).

## 1.1.2 — 2026-11-30
**New:** crash reports. After you play, the launcher checks whether Trepang2 or Minecraft crashed and sends the author a
short report (error text and call stack, no personal data). Turn it off in SETTINGS → "Send crash reports".
New license: all rights reserved, downloads only from GitHub and Nexus Mods. The in-game part is the same as 1.1.1.

## 1.1.1 — 2026-10-08
Обновитесь с 1.1.0: там Trepang2 мог вылететь при загрузке уровня.

**Исправлено (относительно 1.1.0)**
- Вылет Trepang2 в первом кадре уровня (ошибка доступа в d3d11): мод обращался к буферу глубины прошлого уровня,
  уже уничтоженного. Проверено: 14 загрузок карт подряд и 3 холодных запуска — без вылетов.
- Пинок промахивался по зомби, стоящему вплотную: теперь моб ближе 60 см отлетает при любом угле.
- Тестовые блоки (F6) вставали на столы, полки и нижние ярусы под решётками.
- Лишние записи в журнале мода в режиме стройки.

**Известные баги**
- Охотящийся зомби подходит вплотную и стоит «в» игроке (рисуется полупрозрачным, пинок отбрасывает).
- Дым большого взрыва Minecraft закрывает обзор на 2–3 секунды.
- Запуск через официальный Minecraft Launcher (кнопка PLAY) не проверен живым нажатием.

## 1.1.0 — 2026-10-08
Новое имя DeadPixel (было Blocktime), новый лаунчер и иконка.

**Новое**
- До +40 % FPS с модом при той же картинке (105 → 148 к/с на одной сцене, RTX 4050).
- TNT из Minecraft немного крушит комнаты Trepang2: мебель разлетается, выбивается одна тонкая стеновая панель,
  остаётся гарь; колонны, двери, полы и сюжетные объекты не трогаются. Выключается в НАСТРОЙКАХ.
- Стройка по взгляду: блок встаёт на ту поверхность Trepang2, куда вы смотрите.
- Камуфляж прячет от мобов Minecraft: зомби останавливаются, как только вы исчезаете.

**Исправлено (относительно 1.0.0)**
- Граната на полу не ломала постройки; блоки при стройке вставали в воздухе; зомби у лица исчезал вместе с
  блоками за ним; тонкие предметы пропускали блоки; дыры в невидимом полу под столами; блоки утопали в полу до
  0,4 м на некоторых картах; зомби у людей Trepang2 не находили места на щебне; старые барьеры прошлых сессий;
  зависания Minecraft на 40–60 с при смене уровня; постройки без коллизии при повторном заходе; вылет от TNT над
  разорванными солдатами.

**Известные баги** (→ где исправлены)
- Вылет в первом кадре уровня → 1.1.1
- Пинок промахивался по зомби вплотную → 1.1.1
- Тестовые блоки вставали на столы и полки → 1.1.1

## 1.0.0 — 2026-10-07 (Blocktime)
Первый релиз: Minecraft внутри Trepang2 — замедление на двоих, блоки как укрытие, воронки от гранат, бой зомби с
солдатами, режим стройки, установщик.

**Известные баги** (→ где исправлены)
- Граната на полу не ломала постройки → 1.1.0
- Камуфляж не прятал от мобов → 1.1.0
- Блоки при стройке вставали в воздухе на некоторых картах → 1.1.0
- Зомби у лица исчезал вместе с блоками за ним → 1.1.0
- Тонкие предметы пропускали блоки за ними → 1.1.0
- Дыры в невидимом полу под столами → 1.1.0
- Блоки утопали в полу до 0,4 м на некоторых картах → 1.1.0
- Зависания Minecraft на 40–60 с при смене уровня; постройки без коллизии при повторном заходе → 1.1.0
- Вылет от TNT над убитыми и разорванными солдатами → 1.1.0
- FPS ниже, чем мог бы быть → 1.1.0
- Пинок промахивался по зомби вплотную → 1.1.1

---

<a name="english"></a>
## English

### 1.1.1 — 2026-10-08
A fix release: please update from 1.1.0.
- **Crash fixed**: Trepang2 could crash (an access violation in d3d11) on the first frame of a level, right after it
  loaded: the compositor asked about the previous level's depth buffer, already destroyed. It now only looks at the
  depth buffer the current frame drew into. Checked: 14 level loads in a row and 3 cold starts, no crash.
- **Kick**: a zombie pressed right against you (a hunting zombie stands in you) is now kicked whatever the angle; the
  kick used to miss it.
- Test blocks (F6) stand on the floor under them, traced from knee height: they no longer end up on shelves.
- Quieter log in build mode.

**Known bugs**
- A hunting zombie walks right up and stands "in" the player (drawn see-through; a kick throws it off).
- The smoke of a big Minecraft explosion covers the view for 2–3 seconds.
- Starting through the official Minecraft Launcher (the PLAY button) wasn't tested with a real click.

### 1.1.0 — 2026-10-08
DeadPixel (was Blocktime 1.0.0): a new name, icon and launcher of its own, a big speed-up, and a round of polish.
- **New look**: the launcher is a dark monitor seen up close — the screen's pixel structure, steel bezels, signal red for
  the one thing that matters, status LEDs, an oscilloscope trace for Focus, pixel-stepped corners everywhere, and a
  wordmark with one pixel dead and one stuck on. Its own fonts (with Cyrillic). New icon.
- **Up to 40 % more FPS in Trepang2 with the mod on** (105 → 148 fps standing in the same spot, RTX 4050 laptop):
  the mod no longer scans the whole object array every few frames for grenades and characters — it is told about
  them as they begin play. Minecraft's frame reaches Trepang2 with less copying (the hand/HUD layer only when it has
  something in it), and the compositor searches Minecraft's frame only where Minecraft drew anything. Minecraft
  renders 7 chunks (112 m) instead of 10 — everything that can matter is within 96 m anyway. The picture is the same.
- **A mob right in your face is see-through, and the blocks behind it stay** (it used to fade in the compositor, and
  everything behind it faded with it; now Minecraft itself draws a near mob translucent, blocks included).
- **Minecraft's TNT wrecks Trepang2's rooms** (a little): blasts throw furniture and loose props, knock out one thin
  wall panel next to them (only where there is floor behind it; never pillars, beams or frames), leave a scorch mark.
  Floors, doors, lights and scripted pieces are never touched. A switch in SETTINGS.
- **Grenades break builds for real**: a frag lying on the floor went off inside Minecraft's invisible floor and broke
  nothing; it now blasts from just above it, and a frag is a bit stronger than TNT.
- **Cloak**: Minecraft's mobs lose track of you the moment you go invisible — they stop where they are instead of
  walking on to where you stood — and find you again when it runs out.
- **No more 40–60 s freezes in Minecraft on every level change**; builds keep their collision on a second visit;
  blocks placed on a level's first visit appear right away.
- Zombies summoned next to Trepang2's people find their footing on rubble and steps too.
- A Minecraft block seen past a thin thing of Trepang2's (a bed rail, a chair leg) no longer shows through it: Trepang2
  renders its depth at half resolution, and the compositor now takes the nearest of the depth texels around each pixel.
- Test blocks (F6) stand on the floor under each of them, not at the player's feet height (on a sunken floor they hung
  in the air).
- **Build mode places blocks where you look.** Trepang2 traces the camera ray against its own geometry (exact, per
  triangle; props and people included) and Minecraft puts the block on that surface - on the desk, against the wall, on
  the chair. A barrier of the grid in that cell gives way to the block (the barrier was the approximation). Nothing
  within reach: nothing is placed, never on the invisible grid.
- Barriers left in the world by earlier sessions are swept when a level is (re)entered.
- Floor probes use exact collision (a wall piece's simple hull used to reach 13 m down over SafeHouse's desks).
- Floors line up better: the level's height reference is the floor under the player, not the capsule's bottom (on
  Horde_Nuke every block sat 0.4 m deep in the floor).
- A floor column whose centre sat inside a monitor stand or a chair leg got no barrier at all — a one-block hole that TNT
  and mobs fell through; the probe now tries again off-centre.
- **Crash fixed**: TNT over soldiers already killed and torn apart by an earlier blast.

**Known bugs** (→ fixed in)
- A crash on the first frame of a level → 1.1.1
- The kick missed a zombie pressed against you → 1.1.1
- Test blocks stood on desks and shelves → 1.1.1

### 1.0.0 — 2026-10-07 (as Blocktime)
First release: Trepang2 × Minecraft — bullet time for both games, blocks as cover, grenade craters, zombies vs
soldiers, build mode, an installer.

**Known bugs** (→ fixed in)
- A frag on the floor broke nothing in builds → 1.1.0
- Cloak didn't hide you from mobs → 1.1.0
- Blocks landed in the air in build mode on some maps → 1.1.0
- A zombie in your face faded out with the blocks behind it → 1.1.0
- Thin things let blocks behind them show through → 1.1.0
- Holes in the invisible floor under desks → 1.1.0
- Blocks sat up to 0.4 m deep in the floor on some maps → 1.1.0
- 40–60 s Minecraft freezes on level changes; builds without collision on a second visit → 1.1.0
- A crash from TNT over killed and torn-apart soldiers → 1.1.0
- Lower FPS than necessary → 1.1.0
- The kick missed a zombie pressed against you → 1.1.1
