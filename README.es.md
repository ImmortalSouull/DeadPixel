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
- **Trepang2** (Steam), probado con la build 2484 (30/07/2024). Un jugador.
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
| F6 | Renivelar el suelo + bloques de prueba delante |

## Ajustes
DeadPixel → **SETTINGS**: resolución de render de Minecraft (75 % por defecto), si las criaturas te cazan, si los aliados
también luchan contra ellas. Se aplica en el siguiente inicio de Trepang2.

**Informes de cierres:** tras jugar, el launcher comprueba si el juego o Minecraft se cerró de golpe y envía al autor un
informe breve (texto del error y pila de llamadas, sin datos personales). SETTINGS → «Send crash reports» lo desactiva.

## Desinstalar
DeadPixel → **INSTALL → UNINSTALL** (o Windows *Aplicaciones → DeadPixel*). Se quita todo, los archivos respaldados vuelven y
se borra el perfil de Minecraft; tu mundo de Minecraft se conserva si lo pides.

## Con Trepang2 Co-op
DeadPixel y [Trepang2 Co-op](https://github.com/ImmortalSouull/trepang2-coop) (1.0.29 o posterior) se pueden instalar en el mismo juego en cualquier orden.
Comparten un mismo UE4SS, cada instalador solo añade sus propios ajustes y desinstalar uno no estropea el otro.
Instalar DeadPixel 1.1.3 sobre la 1.1.x también repara una instalación de Trepang2 Co-op que la 1.1.2 había desactivado.
- En una partida cooperativa, DeadPixel por ahora se desactiva solo (el soporte cooperativo está en desarrollo; en solitario todo funciona como siempre).
- F6 y F7 están asignadas en los dos mods, así que una pulsación activa ambos.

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
