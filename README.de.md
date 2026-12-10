<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="DeadPixel" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/DeadPixel/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/DeadPixel?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2%20x%20Minecraft-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/358"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · **Deutsch** · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Minecraft Java läuft neben Trepang2, und seine Blöcke, Mobs und Explosionen erscheinen im Bild von Trepang2** — in
der richtigen Tiefe, unter dem HUD, passend zur Szene beleuchtet. Bau dir Deckung und sieh zu, wie Schüsse sie
zerfetzen, verlangsame die Zeit mit Fokus und Minecraft wird mit dir langsamer, sprenge ein Backsteinhaus zum Krater,
tritt einen Zombie quer durch den Raum.

## Was die Mod macht
- **Minecraft im Bild.** Die Kamera von Trepang2 steuert die von Minecraft; das Minecraft-Bild wird anhand des
  Tiefenpuffers in Trepang2 eingesetzt (ReShade-Add-on) und vom Licht der Szene beleuchtet.
- **Bullet Time, Block Time.** Fokus (Q) verlangsamt Trepang2 — und Minecrafts Welt mit: Mobs, TNT-Zünder, Pfeile und
  Partikel laufen im Zeittempo von Trepang2.
- **Blöcke sind Deckung — und gehen kaputt.** Jeder Minecraft-Block ist in Trepang2 fest (du und die KI stoßen dagegen,
  Kugeln bleiben stecken). Deine Kugeln brechen Blöcke nach ihrer Härte: Erde und Glas mit einem Schuss, Bretter und
  Stein mit ein paar, Eisen braucht ein Magazin, Obsidian bricht nie. Schüsse auf TNT zünden es.
- **Granaten hinterlassen Krater.** Splittergranaten, Granatwerfer, Raketen und Minen sprengen auch in Minecraft.
- **Minecrafts TNT verwüstet die Räume von Trepang2 — ein bisschen.** Explosionen schleudern Möbel und lose Teile, reißen
  eine dünne Wandplatte daneben heraus (nur wo Boden dahinter ist) und hinterlassen Brandspuren. Böden, Türen und
  geskriptete Teile bleiben. Abschaltbar in SETTINGS.
- **Die beiden Spiele kämpfen.** Zombies und Creeper greifen Soldaten und Kultisten an; die schießen mit echten Salven
  zurück. TNT, Creeper, Pfeile und Feuerwerk verletzen die Leute von Trepang2. Dein Tritt schleudert einen Mob weg, deine
  Waffe tötet Mobs.
- **Tarnung (E)** versteckt dich auch vor Minecrafts Mobs. Ein Mob direkt vor dir wird durchsichtig gezeichnet.
- **Baumodus (Num 0).** Maus, Mausrad und 1–9 gehen an Minecraft: Blöcke dorthin setzen, wo du hinschaust — auf Böden,
  Tische, Wände und Stühle von Trepang2 — jeden Gegenstand benutzen; **E** öffnet Minecrafts Kreativinventar.
- **Das Level von Trepang2 in Minecraft.** Böden, Treppen und Wände werden unsichtbare Barrieren, damit Mobs jedes Level
  durchlaufen. Jedes Level bekommt seinen eigenen Teil der Minecraft-Welt.

## Voraussetzungen
- Windows 10/11, eine Grafikkarte, die beide Spiele schafft (getestet: RTX 4050 Laptop, 60 fps bei 1920×1200).
- **Trepang2** (Steam), getestet mit Build 2484 (30.07.2024). Einzelspieler oder Koop mit Trepang2 Co-op (siehe Koop).
- **Minecraft: Java Edition** mit dem offiziellen Minecraft Launcher. DeadPixel nutzt Minecraft 26.3 mit Fabric Loader
  0.19.5 in einem eigenen Spielordner; der Launcher lädt das Spiel beim ersten Start selbst herunter.

## Installation
1. **DeadPixel.exe** starten. Es findet Trepang2 (über Steam) und den Minecraft Launcher selbst.
2. **INSTALL** — installiert alles (≈30 MB). Dateien, die schon im Trepang2-Ordner lagen, werden gesichert.
3. **DEPLOY** — öffnet den Minecraft Launcher mit gewähltem Profil *DeadPixel*: dort **SPIELEN** drücken. Sobald Minecraft
   seine Welt geöffnet hat, startet DeadPixel Trepang2 über Steam.
4. Eine Mission oder eine Kampfsimulation spielen. Minecraft erscheint darin.

Windows SmartScreen kann vor einem unbekannten Herausgeber warnen (die exe ist nicht signiert): *Weitere Informationen →
Trotzdem ausführen*. Manche Virenscanner melden `dwmapi.dll` / `dxgi.dll` (UE4SS und ReShade laden darüber): So funktionieren beide.

## Steuerung
| Taste | |
|---|---|
| Feuer | Kugeln brechen Minecraft-Blöcke und treffen Minecrafts Mobs |
| Q (Fokus) | Minecraft wird mit dir langsamer |
| E (Tarnung) | Minecrafts Mobs verlieren dich |
| RMT (Tritt) | Der Mob vor dir fliegt weg |
| Num 0 | Baumodus an/aus (Maus, Mausrad und 1–9 gehen an Minecraft) |
| LMT / RMT | Baumodus: abbauen, angreifen, Bogen schießen / Block setzen, Gegenstand benutzen |
| 1–9, Mausrad | Baumodus: Hotbar-Platz |
| E | Baumodus: Minecrafts Inventar (E oder Esc schließt es) |
| F5 | Minecraft im Bild an/aus |
| F8 | Boden neu ausrichten + Testblöcke vor dir |
| F10 | Minecraft unter / über der Spieloberfläche |

## Einstellungen
DeadPixel → **SETTINGS**: Renderauflösung von Minecraft (Standard 75 %), ob Mobs dich jagen, ob Verbündete auch gegen Mobs
kämpfen. Gilt ab dem nächsten Start von Trepang2.

**Absturzberichte:** Nach dem Spielen prüft der Launcher, ob das Spiel oder Minecraft abgestürzt ist, und sendet dem Autor
einen kurzen Bericht (Fehlertext und Aufrufstapel, keine persönlichen Daten). SETTINGS → „Send crash reports“ schaltet das ab.

## Deinstallieren
DeadPixel → **INSTALL → UNINSTALL** (oder Windows *Apps & Features → DeadPixel*). Alles wird entfernt, gesicherte Dateien
kommen zurück, das Minecraft-Profil wird gelöscht; deine Minecraft-Welt bleibt, wenn du das willst.

## Koop (mit Trepang2 Co-op)
DeadPixel funktioniert in Sitzungen von [Trepang2 Co-op](https://github.com/ImmortalSouull/trepang2-coop) mit bis zu 4 Spielern.
**Alle brauchen Trepang2 Co-op 1.0.31 oder neuer und DeadPixel 1.2.0 oder neuer**, beide im selben Spiel installiert
(in beliebiger Reihenfolge: Sie teilen sich ein UE4SS, und wenn du eine der beiden Mods deinstallierst, läuft die andere weiter).

**So funktioniert's.** Jeder startet DeadPixel wie gewohnt (DEPLOY: das eigene Minecraft öffnet seine Welt, dann startet
Trepang2) und hostet oder tritt dann wie immer über das F4-Menü von Trepang2 Co-op bei. Das Minecraft des Trepang2-Hosts
öffnet seine Welt für die anderen, und das Minecraft jedes Mitspielers verlässt von selbst die eigene Welt und verbindet
sich mit der des Hosts — unter der Adresse, mit der sich Trepang2 Co-op verbunden hat. Verlassen, Levelwechsel und
Wiederverbinden folgen Trepang2 Co-op genauso.

**Voraussetzungen**
- IP-Modus in Trepang2 Co-op: direkte IP oder ein VPN wie Radmin VPN oder ZeroTier. Sitzungen im Steam-Modus werden
  noch nicht unterstützt (DeadPixel bleibt dort aus; der Einzelspieler ist nicht betroffen).
- Der Host öffnet **TCP 25565** für Minecraft, zusätzlich zu UDP 7777 von Trepang2 Co-op. Mit einem VPN muss meist
  nichts geöffnet werden.
- Jeder Spieler braucht ein eigenes Konto für Minecraft: Java Edition.
- Ist das Minecraft des Hosts unter einer anderen Adresse zu erreichen als der, mit der sich Trepang2 Co-op verbunden hat
  (anderes VPN, Weiterleitung auf einen anderen Port), trägt jeder Mitspieler sie in DeadPixel → SETTINGS → „Co-op: host
  address for Minecraft“ ein (und der Host ändert „Co-op: Minecraft port“, falls 25565 belegt ist). Leer heißt automatisch.

**Was geteilt wird**
- Eine Minecraft-Welt: Blöcke, Mobs, TNT, Feuer und Krater sind für alle gleich. Jeder sieht sie durch seine eigene
  Kamera, eingesetzt in sein eigenes Bild von Trepang2.
- Die Böden aller passen zusammen: Das DeadPixel des Hosts richtet den Boden aus und schickt ihn an die Mitspieler (F8
  beim Host richtet ihn für alle neu aus).
- Mobs jagen jeden Spieler, der DeadPixel hat. Ein Mob-Treffer kostet einen Mitspieler genauso viel Gesundheit wie den
  Host (es gelten die Regeln von Trepang2 Co-op für Gesundheit und den Downed-Zustand). Tarnung (E) versteckt nur
  den, der sich tarnt.
- Die Kugeln aller brechen Blöcke und treffen Mobs, jeder Tritt schleudert Mobs weg, jede Granate hinterlässt genau einen
  Krater, und alle haben den Baumodus mit eigener Hotbar. Der Schwerthieb eines Mitspielers trifft auch die Gegner von
  Trepang2.
- Die Gegner von Trepang2 kämpfen in der Nähe jedes Spielers gegen Mobs. Fokus (Q) von egal welchem Spieler verlangsamt
  Minecraft für alle (Trepang2 Co-op teilt die Zeitlupe).
- Ein Mitspieler ohne DeadPixel kann trotzdem mitspielen: Minecrafts Mobs lassen ihn in Ruhe, und er sieht Minecraft
  nicht. Hat der Host kein DeadPixel, hält sich das DeadPixel der Mitspieler aus dieser Sitzung heraus.

**Tasten:** F8 richtet den Boden neu aus und setzt Testblöcke vor dich, F10 zeichnet Minecraft unter oder über der
Spieloberfläche, Ctrl+F10 schreibt einen Frame-Trace ins Log (für Fehlerberichte). F4, F6 und F7 gehören Trepang2 Co-op.

**Schaden an Mitspielern (Host):** `partner_mob_damage` in `…\Win64\ue4ss\Mods\T2Passthrough\config.ini` (Prozent,
0–200, Standard 100) skaliert den Mob-Schaden an Mitspielern. Der Launcher schreibt diese Datei bei SAVE und REPAIR neu,
also stell den Wert danach erneut ein (oder setz `"partner_mob_damage"` in `%LOCALAPPDATA%\DeadPixel\state.json`).

**Minecraft-Explosionen und Spieler (Host oder Solo, optional):** `tnt_hurts_players=1` im Abschnitt `[deadpixel]`
derselben config.ini (Standard `0` = aus, wie bisher) lässt TNT- und Creeper-Explosionen aus Minecraft dich und die
Mitspieler in der Nähe verletzen (etwa halb so stark wie bei Gegnern; Wände und Blöcke schützen). Der Launcher behält
die Einstellung in `state.json` (`"tnt_hurts_players": true`) und schreibt sie bei SAVE und REPAIR in die config.ini,
also setz sie dort, damit sie bleibt.

**Bekannte Einschränkungen**
- Sitzungen im Steam-Modus: noch nicht (nutze den IP-Modus oder ein VPN).
- Getestet mit 4 Spielern auf einem PC auf Horde-Karten und zu zweit auf einem Kampagnenlevel (samt Neustart). Lange
  Sitzungen übers Internet und der Rest der Kampagne sind bisher kaum getestet: Melde bitte, was dir auffällt.
- Die Rüstung eines Mitspielers dämpft Mob-Treffer und Explosionen nicht (nur Gesundheit, wie bei gegnerischen Kugeln
  in Trepang2 Co-op).
- Die Minecraft-Pfeile eines Mitspielers treffen die Gegner von Trepang2 (geprüft), der Kill zählt aber für den Host.

## Fehlerbehebung
- Kein Minecraft in Trepang2: Minecraft muss in seiner Welt sein, bevor du ein Level startest; F5 schaltet das Bild um.
  Trepang2 muss mit DirectX 11 laufen (Standard; DEPLOY übergibt `-dx11`).
- Fokus tut ganz am Anfang einer Kampfsimulation nichts: Die Anzeige startet in Trepang2 selbst leer (Kills laden sie).
- Logs: `…\Trepang2\CPPFPS\Binaries\Win64\ue4ss\UE4SS.log`, `…\ue4ss\Mods\T2Passthrough\history.log`,
  `…\Win64\ReShade.log`; Minecraft: `%LOCALAPPDATA%\DeadPixel\minecraft\logs\latest.log`.
- Nach einem Trepang2-Update: DeadPixel → INSTALL → REPAIR.

## Mitwirkende
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (MIT), [ReShade](https://reshade.me) (BSD 3-Clause) von crosire,
  [Fabric Loader und Fabric API](https://fabricmc.net) (Apache 2.0), das Beispiel *mc-gta5-passthrough* von rehan (MIT).
- Schriften: Chakra Petch, Share Tech Mono, Press Start 2P, Russo One, Play, PT Mono (SIL Open Font License).
- Erstellt mit Claude (Anthropic) in Claude Code. Fanprojekt, ohne Verbindung zu Trepang Studios, Team17, Mojang Studios
  oder Microsoft. *Trepang2* und *Minecraft* sind Marken ihrer Inhaber.

## Lizenz
© 2026 ImmortalSouull. Alle Rechte vorbehalten — diese Mod ist **nicht Open Source**. Sie wird nur hier auf GitHub und auf [Nexus Mods](https://www.nexusmods.com/trepang2/mods/358) veröffentlicht. Du darfst sie spielen, in Videos und Streams zeigen (nenne die Mod, ihren Autor ImmortalSouull und die Seite, von der du sie geladen hast, mit Link) und sie zu Nexus Collections hinzufügen. Neu-Uploads, veränderte Versionen, Übersetzungen und die Wiederverwendung des Codes brauchen meine Erlaubnis — Discord: **immortal_souul**. Vollständige Bedingungen: [LICENSE](LICENSE); Teile Dritter: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
