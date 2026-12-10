<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="DeadPixel" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/DeadPixel/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/DeadPixel?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2%20x%20Minecraft-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/358"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · **Español** · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Minecraft Java funciona junto a Trepang2, y sus bloques, criaturas y explosiones aparecen dentro de la imagen de
Trepang2** — a la profundidad correcta, bajo el HUD, iluminados como la escena. Construye coberturas y mira cómo las
destrozan los disparos, ralentiza el tiempo con Concentración y Minecraft se ralentiza contigo, convierte una casa de
ladrillo en un cráter, manda a un zombi al otro lado de la sala de una patada.

## Qué hace
- **Minecraft en la imagen.** La cámara de Trepang2 mueve la de Minecraft; la imagen de Minecraft se compone en la de
  Trepang2 según su búfer de profundidad (complemento de ReShade) y se ilumina con la escena.
- **Tiempo bala, tiempo bloque.** Concentración (Q) ralentiza Trepang2 — y el mundo de Minecraft con él: criaturas,
  mechas de TNT, flechas y partículas van al ritmo de Trepang2.
- **Los bloques son cobertura — y se rompen.** Cada bloque de Minecraft es sólido en Trepang2 (tú y la IA chocáis con
  él, las balas se detienen). Tus balas rompen bloques según su dureza: tierra y cristal de un disparo, tablones y piedra
  con unos pocos, el hierro pide un cargador, la obsidiana nunca se rompe. Disparar a la TNT la enciende.
- **Las granadas dejan cráteres.** Granadas, lanzagranadas, cohetes y minas explotan también en Minecraft.
- **La TNT de Minecraft destroza un poco las salas de Trepang2.** Las explosiones lanzan muebles y objetos sueltos,
  arrancan un panel fino de pared cercano (solo si hay suelo detrás) y dejan una marca de quemado. Suelos, puertas y
  piezas guionizadas se quedan. Se desactiva en SETTINGS.
- **Los dos juegos luchan.** Zombis y creepers atacan a soldados y sectarios; ellos responden con ráfagas reales. TNT,
  creepers, flechas y fuegos artificiales hieren a la gente de Trepang2. Tu patada manda volando a una criatura; tu arma las mata.
- **Camuflaje (E)** también te oculta de las criaturas de Minecraft. Una criatura justo delante se dibuja transparente.
- **Modo construcción (Num 0).** El ratón, la rueda y 1–9 van a Minecraft: coloca bloques donde miras — en suelos,
  mesas, paredes y sillas de Trepang2 — usa cualquier objeto; **E** abre el inventario creativo de Minecraft.
- **El nivel de Trepang2 en Minecraft.** Suelos, escaleras y paredes se vuelven barreras invisibles para que las
  criaturas recorran cada nivel. Cada nivel tiene su propia parte del mundo de Minecraft.

## Requisitos
- Windows 10/11 y una GPU capaz de mover ambos juegos (probado: RTX 4050 portátil, 60 fps a 1920×1200).
- **Trepang2** (Steam), probado con la build 2484 (30/07/2024). Un jugador o cooperativo con Trepang2 Co-op (ver Cooperativo).
- **Minecraft: Java Edition** con el Minecraft Launcher oficial. DeadPixel usa Minecraft 26.3 con Fabric Loader 0.19.5 en
  su propia carpeta; el launcher descarga el juego en el primer inicio.

## Instalación
1. Ejecuta **DeadPixel.exe**. Encuentra Trepang2 (a través de Steam) y el Minecraft Launcher solo.
2. **INSTALL** — instala todo (≈30 MB). Los archivos que ya estaban en la carpeta de Trepang2 se respaldan.
3. **DEPLOY** — abre el Minecraft Launcher con el perfil *DeadPixel* elegido: pulsa **JUGAR** allí. Cuando Minecraft haya
   abierto su mundo, DeadPixel inicia Trepang2 a través de Steam.
4. Juega una misión o un simulador de combate. Minecraft aparece en él.

Windows SmartScreen puede avisar de un editor desconocido (el exe no está firmado): *Más información → Ejecutar de todas
formas*. Algunos antivirus marcan `dwmapi.dll` / `dxgi.dll` (UE4SS y ReShade se cargan con ellos): así funcionan ambos.

## Controles
| Tecla | |
|---|---|
| Disparar | Las balas rompen bloques y alcanzan a las criaturas de Minecraft |
| Q (Concentración) | Minecraft se ralentiza contigo |
| E (Camuflaje) | Las criaturas de Minecraft te pierden |
| Botón derecho (Patada) | La criatura de delante sale volando |
| Num 0 | Modo construcción sí/no (ratón, rueda y 1–9 van a Minecraft) |
| Izq. / Der. | Construcción: romper, atacar, disparar el arco / colocar bloque, usar objeto |
| 1–9, rueda | Construcción: casilla de la barra |
| E | Construcción: inventario de Minecraft (E o Esc lo cierra) |
| F5 | Minecraft en la imagen sí/no |
| F8 | Renivelar el suelo + bloques de prueba delante |
| F10 | Minecraft por debajo / por encima de la interfaz del juego |

## Ajustes
DeadPixel → **SETTINGS**: resolución de render de Minecraft (75 % por defecto), si las criaturas te cazan, si los aliados
también luchan contra ellas. Se aplica en el siguiente inicio de Trepang2.

**Informes de cierres:** tras jugar, el launcher comprueba si el juego o Minecraft se cerró de golpe y envía al autor un
informe breve (texto del error y pila de llamadas, sin datos personales). SETTINGS → «Send crash reports» lo desactiva.

## Desinstalar
DeadPixel → **INSTALL → UNINSTALL** (o Windows *Aplicaciones → DeadPixel*). Se quita todo, los archivos respaldados vuelven y
se borra el perfil de Minecraft; tu mundo de Minecraft se conserva si lo pides.

## Cooperativo (con Trepang2 Co-op)
DeadPixel funciona en partidas de [Trepang2 Co-op](https://github.com/ImmortalSouull/trepang2-coop) de hasta 4 jugadores.
**Todos necesitan Trepang2 Co-op 1.0.31 o posterior y DeadPixel 1.2.0 o posterior**, ambos instalados en el mismo juego
(en cualquier orden: comparten un mismo UE4SS, y desinstalar uno no estropea el otro).

**Cómo funciona.** Cada jugador inicia DeadPixel como siempre (DEPLOY: su propio Minecraft abre su mundo y luego arranca
Trepang2) y después crea la partida o se une desde el menú F4 de Trepang2 Co-op, como de costumbre. El Minecraft del
anfitrión de Trepang2 abre su mundo a los demás, y el Minecraft de cada compañero sale de su propio mundo y entra en el
del anfitrión por sí solo, en la dirección a la que se conectó Trepang2 Co-op. Salir, cambiar de nivel y reconectar
siguen a Trepang2 Co-op de la misma forma.

**Requisitos**
- Modo IP en Trepang2 Co-op: IP directa o una VPN como Radmin VPN o ZeroTier. Las partidas en modo Steam aún no son
  compatibles (DeadPixel se queda desactivado en ellas; el modo un jugador no se ve afectado).
- El anfitrión abre el **TCP 25565** para Minecraft, además del UDP 7777 de Trepang2 Co-op. Con una VPN normalmente no
  hay que abrir nada.
- Cada jugador necesita su propia cuenta de Minecraft: Java Edition.
- Si al Minecraft del anfitrión hay que llegar por una dirección distinta de la que usó Trepang2 Co-op (otra VPN,
  redirección a otro puerto), cada compañero la escribe en DeadPixel → SETTINGS → «Co-op: host address for Minecraft» (y
  el anfitrión cambia «Co-op: Minecraft port» si el 25565 está ocupado). Vacío significa automático.

**Qué se comparte**
- Un solo mundo de Minecraft: bloques, criaturas, TNT, fuego y cráteres son los mismos para todos. Cada jugador lo ve
  con su propia cámara, compuesto en su propia imagen de Trepang2.
- Los suelos de todos coinciden: el DeadPixel del anfitrión nivela el suelo y lo envía a los compañeros (F8 en el
  anfitrión lo renivela para todos).
- Las criaturas cazan a todos los jugadores que tienen DeadPixel. Un golpe de criatura le quita a un compañero tanta vida
  como al anfitrión (se aplican las reglas de vida y derribo de Trepang2 Co-op). El Camuflaje (E) solo oculta a quien lo
  activa.
- Las balas de todos rompen bloques y alcanzan a las criaturas, la patada de cualquiera las manda volando, cada granada
  deja exactamente un cráter y todos tienen el modo construcción con su propia barra. El espadazo de un compañero también
  golpea a los enemigos de Trepang2.
- Los enemigos de Trepang2 luchan contra las criaturas cerca de cualquier jugador. La Concentración (Q) de cualquier
  jugador ralentiza Minecraft para todos (Trepang2 Co-op comparte la cámara lenta).
- Un compañero sin DeadPixel puede jugar igualmente en la partida: las criaturas de Minecraft lo dejan en paz y él no ve
  Minecraft. Si el anfitrión no tiene DeadPixel, el DeadPixel de los compañeros se queda fuera de esa partida.

**Teclas:** F8 renivela el suelo y pone bloques de prueba delante, F10 dibuja Minecraft por debajo o por encima de la
interfaz del juego, Ctrl+F10 escribe una traza de fotogramas en el registro (para informar de errores). F4, F6 y F7 son de
Trepang2 Co-op.

**Daño a los compañeros (anfitrión):** `partner_mob_damage` en `…\Win64\ue4ss\Mods\T2Passthrough\config.ini`
(porcentaje, 0–200, 100 por defecto) escala el daño de las criaturas a los compañeros. El launcher vuelve a escribir ese
archivo con SAVE y REPAIR, así que ajústalo de nuevo después (o pon `"partner_mob_damage"` en
`%LOCALAPPDATA%\DeadPixel\state.json`).

**Explosiones de Minecraft y jugadores (anfitrión o en solitario, opcional):** `tnt_hurts_players=1` en la sección
`[deadpixel]` del mismo config.ini (por defecto `0` = desactivado, como antes) hace que las explosiones de TNT y de
creepers de Minecraft te hieran a ti y a los compañeros cercanos (más o menos la mitad que a un enemigo; las paredes y
los bloques protegen). El launcher guarda el ajuste en `state.json` (`"tnt_hurts_players": true`) y lo escribe en
config.ini con SAVE y REPAIR, así que ponlo ahí para que se conserve.

**Limitaciones conocidas**
- Partidas en modo Steam: todavía no (usa el modo IP o una VPN).
- Probado con 4 jugadores en un solo PC en mapas de Horda y con 2 en un nivel de campaña (reinicio incluido). Las
  sesiones largas por internet y el resto de la campaña apenas se han probado: cuéntanos lo que encuentres.
- La armadura de un compañero no amortigua los golpes de las criaturas ni las explosiones (solo cuenta la vida, como
  con las balas enemigas en Trepang2 Co-op).
- Las flechas de Minecraft de un compañero alcanzan a los enemigos de Trepang2 (comprobado), pero la muerte se le
  atribuye al anfitrión.

## Solución de problemas
- No se ve Minecraft en Trepang2: Minecraft debe estar en su mundo antes de empezar un nivel; F5 activa la imagen.
  Trepang2 debe ir en DirectX 11 (por defecto; DEPLOY pasa `-dx11`).
- Concentración no hace nada al inicio de un simulador: su medidor empieza vacío en el propio Trepang2 (las bajas lo cargan).
- Registros: `…\Trepang2\CPPFPS\Binaries\Win64\ue4ss\UE4SS.log`, `…\ue4ss\Mods\T2Passthrough\history.log`,
  `…\Win64\ReShade.log`; Minecraft: `%LOCALAPPDATA%\DeadPixel\minecraft\logs\latest.log`.
- Tras una actualización de Trepang2: DeadPixel → INSTALL → REPAIR.

## Créditos
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (MIT), [ReShade](https://reshade.me) (BSD 3-Clause) de crosire,
  [Fabric Loader y Fabric API](https://fabricmc.net) (Apache 2.0), el ejemplo *mc-gta5-passthrough* de rehan (MIT).
- Fuentes: Chakra Petch, Share Tech Mono, Press Start 2P, Russo One, Play, PT Mono (SIL Open Font License).
- Hecho con Claude (Anthropic) en Claude Code. Proyecto de fans, sin relación con Trepang Studios, Team17, Mojang Studios
  ni Microsoft. *Trepang2* y *Minecraft* son marcas de sus dueños.

## Licencia
© 2026 ImmortalSouull. Todos los derechos reservados — este mod **no es de código abierto**. Solo se publica aquí en GitHub y en [Nexus Mods](https://www.nexusmods.com/trepang2/mods/358). Puedes jugarlo, mostrarlo en vídeos y directos (indica el mod, su autor ImmortalSouull y la página de donde lo descargaste, con enlace) y añadirlo a Nexus Collections. Volver a subirlo, versiones modificadas, traducciones y reutilizar el código requieren mi permiso — Discord: **immortal_souul**. Condiciones completas: [LICENSE](LICENSE); partes de terceros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
