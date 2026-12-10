<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="DeadPixel" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/DeadPixel/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/DeadPixel?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2%20x%20Minecraft-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/358"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · **Polski** · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Minecraft Java działa obok Trepang2, a jego bloki, moby i wybuchy pojawiają się w obrazie Trepang2** — na właściwej
głębokości, pod interfejsem, z oświetleniem dopasowanym do sceny. Buduj osłony i patrz, jak pociski je rozgryzają,
zwolnij czas Skupieniem, a Minecraft zwolni razem z Tobą, zamień ceglany dom granatem w krater, kopnij zombie przez
cały pokój.

## Co robi
- **Minecraft w obrazie.** Kamera Trepang2 steruje kamerą Minecrafta; klatka Minecrafta jest wkomponowana w obraz
  Trepang2 według bufora głębi (dodatek ReShade) i oświetlona otaczającą sceną.
- **Bullet time, block time.** Skupienie (Q) zwalnia Trepang2 — a z nim świat Minecrafta: moby, lonty TNT, strzały
  i cząsteczki działają w skali czasu Trepang2.
- **Bloki to osłona — i się psują.** Każdy blok Minecrafta jest twardy w Trepang2 (Ty i SI się o niego opieracie,
  pociski się zatrzymują). Twoje pociski kruszą i niszczą bloki według ich twardości: ziemia i szkło od jednego
  strzału, deski i kamień od kilku, żelazo od magazynka, obsydian nigdy. Strzał w TNT je podpala.
- **Granaty zostawiają kratery.** Granaty odłamkowe, pociski granatnika, rakiety i miny wybuchają też w Minecrafcie.
- **TNT z Minecrafta niszczy pokoje Trepang2 — trochę.** Wybuch rozrzuca meble i luźne przedmioty, wybija cienki panel
  ściany obok (tylko jeśli za nim jest podłoga) i zostawia ślad spalenizny. Podłogi, drzwi i obiekty fabularne
  zostają. Można to wyłączyć w SETTINGS.
- **Dwie gry walczą.** Zombie i creepery atakują żołnierzy i kultystów Trepang2; ci odpowiadają prawdziwymi seriami.
  TNT, creepery, strzały i fajerwerki ranią ludzi Trepang2. Twoje kopnięcie wysyła moba w powietrze; Twoja broń
  zabija moby.
- **Kamuflaż (E)** ukrywa Cię też przed mobami Minecrafta: przejdziesz tuż obok nich. Mob tuż przed Tobą jest rysowany
  półprzezroczyście.
- **Tryb budowania (NumPad 0).** Mysz, kółko i 1–9 trafiają do Minecrafta: stawiaj bloki tam, gdzie patrzysz — na
  podłogach, biurkach, ścianach i krzesłach Trepang2 — używaj dowolnego przedmiotu; **E** otwiera kreatywny ekwipunek
  Minecrafta.
- **Poziom Trepang2 w Minecrafcie.** Podłogi, schody i ściany stają się niewidzialnymi barierami, więc moby chodzą po
  każdym poziomie. Każdy poziom dostaje własną część świata Minecrafta.

## Wymagania
- Windows 10/11, karta graficzna, która uciągnie obie gry (sprawdzone: RTX 4050 w laptopie, 60 fps z limitem przy
  1920×1200).
- **Trepang2** (Steam), sprawdzone na buildzie 2484 (30 lipca 2024). Gra jednoosobowa lub kooperacja z Trepang2
  Co-op (zob. Kooperacja).
- **Minecraft: Java Edition** z oficjalnym Minecraft Launcherem. DeadPixel używa Minecrafta 26.3 z Fabric Loader 0.19.5
  we własnym folderze gry; launcher sam pobierze grę przy pierwszym uruchomieniu.

## Instalacja
1. Uruchom **DeadPixel.exe**. Sam znajdzie Trepang2 (przez Steam) i Minecraft Launcher.
2. **INSTALL** — instaluje wszystko (≈30 MB). Pliki, które już były w folderze Trepang2, trafiają do kopii zapasowej.
3. **DEPLOY** — otwiera Minecraft Launcher z wybranym profilem *DeadPixel*: naciśnij tam **PLAY**. Gdy Minecraft otworzy
   swój świat, DeadPixel uruchomi Trepang2 przez Steam.
4. Graj w misję lub symulację walki. Minecraft się w niej pojawi.

Windows SmartScreen może ostrzec o nieznanym wydawcy (exe nie jest podpisany): *Więcej informacji → Uruchom mimo to*.
Niektóre antywirusy oznaczają `dwmapi.dll` / `dxgi.dll` (przez nie ładują się UE4SS i ReShade): tak działają oba
narzędzia.

## Sterowanie
| Klawisz | |
|---|---|
| Strzał | Pociski niszczą bloki Minecrafta i trafiają moby Minecrafta |
| Q (Skupienie) | Minecraft zwalnia razem z Tobą |
| E (Kamuflaż) | Moby Minecrafta tracą Cię z oczu |
| PPM (Kopnięcie) | Mob przed Tobą odlatuje |
| NumPad 0 | Tryb budowania wł./wył. (mysz, kółko i 1–9 trafiają do Minecrafta) |
| LPM / PPM | Tryb budowania: niszcz, atakuj, strzelaj z łuku / postaw blok, użyj przedmiotu |
| 1–9, kółko | Tryb budowania: slot paska |
| E | Tryb budowania: ekwipunek Minecrafta (E lub Esc zamyka) |
| F5 | Minecraft w obrazie wł./wył. |
| F8 | Wyrównaj podłoże + bloki testowe przed Tobą |
| F10 | Minecraft rysowany pod interfejsem gry / nad nim |

Pasek: jajo zombie, diamentowy miecz, kusza (+ fajerwerki w drugiej ręce), łuk, TNT, krzesiwo, jajo creepera, blok
trawy, fajerwerki.

## Ustawienia
DeadPixel → **SETTINGS**: rozdzielczość renderowania Minecrafta (domyślnie 75 %), czy moby na Ciebie polują, czy
sojusznicy też walczą z mobami. Stosowane przy następnym uruchomieniu Trepang2.

**Raporty awarii:** po grze launcher sprawdza, czy gra albo Minecraft się nie wysypały, i wysyła autorowi krótki raport (treść błędu i stos wywołań, bez danych osobowych). USTAWIENIA → „Send crash reports” wyłącza.

## Odinstalowanie
DeadPixel → **INSTALL → UNINSTALL** (lub Windows *Aplikacje i funkcje → DeadPixel*). Wszystko znika, pliki z kopii
zapasowej wracają, profil Minecrafta jest usuwany; Twój świat Minecrafta zostaje, jeśli o to poprosisz.

## Kooperacja (z Trepang2 Co-op)
DeadPixel działa w sesjach [Trepang2 Co-op](https://github.com/ImmortalSouull/trepang2-coop) do 4 graczy.
**Każdy potrzebuje Trepang2 Co-op 1.0.31 lub nowszego i DeadPixel 1.2.0 lub nowszego**, obu zainstalowanych w tej
samej grze (w dowolnej kolejności: korzystają z jednego UE4SS, a odinstalowanie jednego nie psuje drugiego).

**Jak to działa.** Każdy gracz uruchamia DeadPixel jak zwykle (DEPLOY: jego Minecraft otwiera swój świat, potem
startuje Trepang2), a następnie jak zawsze hostuje albo dołącza w menu F4 Trepang2 Co-op. Minecraft hosta Trepang2
otwiera swój świat dla pozostałych, a Minecraft każdego partnera sam opuszcza własny świat i dołącza do świata hosta —
pod tym samym adresem, do którego dołączył Trepang2 Co-op. Wyjście, zmiana poziomu i ponowne połączenia też podążają
za Trepang2 Co-op.

**Wymagania**
- Tryb IP w Trepang2 Co-op: bezpośredni IP albo VPN, np. Radmin VPN lub ZeroTier. Sesje w trybie Steam nie są jeszcze
  obsługiwane (DeadPixel jest w nich wyłączony; gra jednoosobowa działa bez zmian).
- Host otwiera **TCP 25565** dla Minecrafta, obok UDP 7777 dla Trepang2 Co-op. Z VPN zwykle nie trzeba niczego
  otwierać.
- Każdy gracz potrzebuje własnego konta Minecraft: Java Edition.
- Jeśli do Minecrafta hosta trzeba się łączyć pod innym adresem niż ten, do którego dołączył Trepang2 Co-op (inny VPN,
  przekierowanie na inny port), każdy partner wpisuje go w DeadPixel → SETTINGS → „Co-op: host address for
  Minecraft” (a host zmienia „Co-op: Minecraft port”, jeśli 25565 jest zajęty). Puste pole oznacza tryb automatyczny.

**Co jest wspólne**
- Jeden świat Minecrafta: bloki, moby, TNT, ogień i kratery są takie same dla wszystkich. Każdy gracz widzi go przez
  własną kamerę, wkomponowany we własny obraz Trepang2.
- Podłogi wszystkich się pokrywają: DeadPixel hosta wyrównuje podłoże i wysyła je partnerom (F8 u hosta wyrównuje je
  od nowa dla wszystkich).
- Moby polują na każdego gracza, który ma DeadPixel. Cios moba zabiera partnerowi tyle samo zdrowia co hostowi
  (obowiązują zasady zdrowia i powalenia z Trepang2 Co-op). Kamuflaż (E) ukrywa tylko gracza, który go włączył.
- Pociski każdego niszczą bloki i trafiają moby, kopnięcie każdego odrzuca moby, każdy granat zostawia dokładnie jeden
  krater, a każdy ma tryb budowania z własnym paskiem. Cios mieczem partnera trafia też wrogów Trepang2.
- Wrogowie Trepang2 walczą z mobami w pobliżu każdego gracza. Skupienie (Q) dowolnego gracza spowalnia Minecrafta dla
  wszystkich (Trepang2 Co-op dzieli spowolnienie między graczy).
- Partner bez DeadPixel też może grać w sesji: moby Minecrafta zostawiają go w spokoju, a on sam nie widzi Minecrafta.
  Jeśli host nie ma DeadPixel, DeadPixel partnerów nie włącza się w tej sesji.

**Klawisze:** F8 wyrównuje podłoże od nowa i stawia bloki testowe przed Tobą, F10 rysuje Minecrafta pod interfejsem
gry albo nad nim, Ctrl+F10 zapisuje w logu śledzenie klatki (do zgłoszeń błędów). F4, F6 i F7 należą do Trepang2
Co-op.

**Obrażenia partnerów (host):** `partner_mob_damage` w `…\Win64\ue4ss\Mods\T2Passthrough\config.ini` (w procentach,
0–200, domyślnie 100) skaluje obrażenia, jakie moby zadają partnerom. Launcher zapisuje ten plik od nowa przy SAVE
i REPAIR, więc potem ustaw wartość ponownie (albo ustaw `"partner_mob_damage"` w
`%LOCALAPPDATA%\DeadPixel\state.json`).

**Wybuchy Minecrafta a gracze (host lub gra solo, opcjonalnie):** `tnt_hurts_players=1` w sekcji `[deadpixel]` tego
samego config.ini (domyślnie `0` = wyłączone, jak dotąd) sprawia, że wybuchy TNT i creeperów z Minecrafta ranią ciebie
i partnerów w pobliżu wybuchu (mniej więcej o połowę słabiej niż wrogów; ściany i bloki osłaniają). Launcher trzyma to
ustawienie w `state.json` (`"tnt_hurts_players": true`) i zapisuje je do config.ini przy SAVE i REPAIR, więc ustaw je
tam, żeby zostało.

**Znane ograniczenia**
- Sesje w trybie Steam: jeszcze nie (użyj trybu IP albo VPN).
- Sprawdzone z 4 graczami na jednym PC na mapach Hordy oraz w 2 graczy na poziomie kampanii (razem z restartem).
  Długie sesje przez internet i reszta kampanii są na razie słabo przetestowane: zgłaszaj, proszę, co znajdziesz.
- Pancerz partnera nie łagodzi ciosów mobów ani wybuchów (liczy się tylko zdrowie, tak jak przy pociskach wrogów w
  Trepang2 Co-op).
- Strzały partnera z Minecrafta trafiają wrogów Trepang2 (sprawdzone), ale zabójstwo zalicza się hostowi.

## Rozwiązywanie problemów
- Nie widać Minecrafta w Trepang2: Minecraft musi być w swoim świecie, zanim zaczniesz poziom; F5 przełącza obraz.
  Trepang2 musi działać w DirectX 11 (domyślnie; DEPLOY przekazuje `-dx11`).
- Skupienie nic nie robi na samym początku symulacji walki: jego pasek jest pusty w samej Trepang2 (ładują go
  zabójstwa).
- Logi: `…\Trepang2\CPPFPS\Binaries\Win64\ue4ss\UE4SS.log`, `…\ue4ss\Mods\T2Passthrough\history.log`,
  `…\Win64\ReShade.log`; Minecraft: `%LOCALAPPDATA%\DeadPixel\minecraft\logs\latest.log`.
- Po aktualizacji Trepang2: DeadPixel → INSTALL → REPAIR.

## Podziękowania
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (MIT) — system skryptów dla Unreal Engine.
- [ReShade](https://reshade.me) (BSD 3-Clause) autorstwa crosire — API dodatków, w którym działa kompozytor.
- [Fabric Loader i Fabric API](https://fabricmc.net) (Apache 2.0).
- Przykład *mc-gta5-passthrough* autorstwa rehan (MIT) — mod przekazywania Minecrafta i kompozytor, na których to
  zbudowano.
- Czcionki: Chakra Petch, Share Tech Mono, Press Start 2P, Russo One, Play, PT Mono (SIL Open Font License).
- Zrobione z Claude (Anthropic) w Claude Code: kod, instalator, grafika (proceduralna) i testy.
- Projekt fanowski. Niezwiązany z Trepang Studios, Team17, Mojang Studios ani Microsoft. *Trepang2* i *Minecraft* to
  znaki towarowe ich właścicieli.

Tłumaczenie przygotowane przy pomocy AI.

## Licencja
© 2026 ImmortalSouull. Wszelkie prawa zastrzeżone — ten mod **nie jest open source**. Publikuję go tylko tutaj, na GitHubie, i na [Nexus Mods](https://www.nexusmods.com/trepang2/mods/358). Możesz w niego grać, pokazywać go w filmach i na streamach (podając nazwę moda, autora ImmortalSouull i link do strony, z której go pobrano) oraz dodawać go do kolekcji Nexus. Ponowne wrzucanie, zmienione wersje, tłumaczenia i używanie kodu wymagają mojej zgody — Discord: **immortal_souul**. Pełne warunki: [LICENSE](LICENSE); komponenty innych autorów: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
