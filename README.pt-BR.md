<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="DeadPixel" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/DeadPixel/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/DeadPixel?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Trepang2%20x%20Minecraft-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/trepang2/mods/358"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Português (BR)** · [简体中文](README.zh-CN.md)

**O Minecraft Java roda ao lado do Trepang2, e seus blocos, mobs e explosões aparecem dentro da imagem do Trepang2** —
na profundidade certa, sob o HUD, iluminados como a cena. Construa coberturas e veja os tiros destruírem tudo, desacelere
o tempo com o Foco e o Minecraft desacelera junto, transforme uma casa de tijolos em cratera, chute um zumbi para o outro
lado da sala.

## O que faz
- **Minecraft na imagem.** A câmera do Trepang2 move a do Minecraft; a imagem do Minecraft é composta na do Trepang2
  usando o buffer de profundidade (complemento do ReShade) e iluminada pela cena.
- **Bullet time, block time.** O Foco (Q) desacelera o Trepang2 — e o mundo do Minecraft junto: mobs, pavios de TNT,
  flechas e partículas seguem o tempo do Trepang2.
- **Blocos são cobertura — e quebram.** Todo bloco do Minecraft é sólido no Trepang2 (você e a IA batem nele, as balas
  param). Seus tiros quebram blocos conforme a dureza: terra e vidro com um tiro, tábuas e pedra com alguns, ferro pede
  um pente, obsidiana nunca quebra. Atirar na TNT a acende.
- **Granadas deixam crateras.** Granadas, lança-granadas, foguetes e minas explodem também no Minecraft.
- **A TNT do Minecraft destrói um pouco as salas do Trepang2.** As explosões arremessam móveis e objetos soltos, arrancam
  um painel fino de parede ao lado (só onde há chão atrás) e deixam marca de queimado. Pisos, portas e peças roteirizadas
  ficam. Dá para desligar em SETTINGS.
- **Os dois jogos lutam.** Zumbis e creepers atacam soldados e cultistas; eles revidam com rajadas de verdade. TNT,
  creepers, flechas e fogos de artifício ferem o pessoal do Trepang2. Seu chute arremessa um mob; sua arma mata mobs.
- **Camuflagem (E)** também esconde você dos mobs do Minecraft. Um mob bem na sua cara fica transparente.
- **Modo construção (Num 0).** Mouse, roda e 1–9 vão para o Minecraft: coloque blocos onde olha — em pisos, mesas,
  paredes e cadeiras do Trepang2 — use qualquer item; **E** abre o inventário criativo do Minecraft.
- **A fase do Trepang2 no Minecraft.** Pisos, escadas e paredes viram barreiras invisíveis, então os mobs andam por toda
  fase. Cada fase ganha sua própria parte do mundo do Minecraft.

## Requisitos
- Windows 10/11 e uma GPU que rode os dois jogos (testado: RTX 4050 notebook, 60 fps em 1920×1200).
- **Trepang2** (Steam), testado na build 2484 (30/07/2024). Um jogador, ou co-op com o Trepang2 Co-op (veja Co-op).
- **Minecraft: Java Edition** com o Minecraft Launcher oficial. O DeadPixel usa Minecraft 26.3 com Fabric Loader 0.19.5 numa
  pasta própria; o launcher baixa o jogo no primeiro início.

## Instalação
1. Execute o **DeadPixel.exe**. Ele encontra o Trepang2 (pela Steam) e o Minecraft Launcher sozinho.
2. **INSTALL** — instala tudo (≈30 MB). Arquivos que já estavam na pasta do Trepang2 ganham backup.
3. **DEPLOY** — abre o Minecraft Launcher com o perfil *DeadPixel* escolhido: aperte **JOGAR** ali. Quando o Minecraft abrir
   o mundo, o DeadPixel inicia o Trepang2 pela Steam.
4. Jogue uma missão ou um simulador de combate. O Minecraft aparece nele.

O Windows SmartScreen pode avisar sobre editor desconhecido (o exe não é assinado): *Mais informações → Executar assim
mesmo*. Alguns antivírus marcam `dwmapi.dll` / `dxgi.dll` (o UE4SS e o ReShade carregam por eles): é assim que funcionam.

## Controles
| Tecla | |
|---|---|
| Atirar | Balas quebram blocos e acertam os mobs do Minecraft |
| Q (Foco) | O Minecraft desacelera junto |
| E (Camuflagem) | Os mobs do Minecraft perdem você |
| Botão direito (Chute) | O mob à sua frente sai voando |
| Num 0 | Modo construção liga/desliga (mouse, roda e 1–9 vão para o Minecraft) |
| Esq. / Dir. | Construção: quebrar, atacar, atirar com o arco / colocar bloco, usar item |
| 1–9, roda | Construção: espaço da barra |
| E | Construção: inventário do Minecraft (E ou Esc fecha) |
| F5 | Minecraft na imagem liga/desliga |
| F8 | Renivelar o chão + blocos de teste à frente |
| F10 | Minecraft por baixo / por cima da interface do jogo |

## Configurações
DeadPixel → **SETTINGS**: resolução de renderização do Minecraft (75% por padrão), se os mobs caçam você, se os aliados
também lutam contra mobs. Vale no próximo início do Trepang2.

**Relatórios de travamentos:** depois de jogar, o launcher verifica se o jogo ou o Minecraft travou e envia ao autor um
relatório curto (texto do erro e pilha de chamadas, sem dados pessoais). SETTINGS → "Send crash reports" desliga.

## Desinstalar
DeadPixel → **INSTALL → UNINSTALL** (ou Windows *Aplicativos → DeadPixel*). Tudo sai, os arquivos com backup voltam e o perfil
do Minecraft é removido; seu mundo do Minecraft fica, se você pedir.

## Co-op (com o Trepang2 Co-op)
O DeadPixel funciona em sessões do [Trepang2 Co-op](https://github.com/ImmortalSouull/trepang2-coop) de até 4 jogadores.
**Todos precisam do Trepang2 Co-op 1.0.31 ou mais novo e do DeadPixel 1.2.0 ou mais novo**, os dois instalados no mesmo
jogo (em qualquer ordem: eles compartilham um único UE4SS, e desinstalar um não quebra o outro).

**Como funciona.** Cada jogador inicia o DeadPixel como sempre (DEPLOY: o próprio Minecraft abre o mundo e depois o
Trepang2 inicia) e então hospeda ou entra pelo menu F4 do Trepang2 Co-op, como de costume. O Minecraft do host do
Trepang2 abre o mundo para os outros, e o Minecraft de cada parceiro sai do próprio mundo e entra no do host sozinho, no
mesmo endereço em que o Trepang2 Co-op se conectou. Sair, trocar de fase e reconectar acompanham o Trepang2 Co-op do
mesmo jeito.

**Requisitos**
- Modo IP no Trepang2 Co-op: IP direto ou uma VPN como Radmin VPN ou ZeroTier. Sessões no modo Steam ainda não são
  suportadas (o DeadPixel fica desligado nelas; o modo um jogador não é afetado).
- O host abre a **TCP 25565** para o Minecraft, além da UDP 7777 do Trepang2 Co-op. Com VPN normalmente não é preciso
  abrir nada.
- Cada jogador precisa da própria conta do Minecraft: Java Edition.
- Se o Minecraft do host tiver que ser acessado por um endereço diferente do usado pelo Trepang2 Co-op (outra VPN,
  redirecionamento para outra porta), cada parceiro o informa em DeadPixel → SETTINGS → "Co-op: host address for
  Minecraft" (e o host muda "Co-op: Minecraft port" se a 25565 estiver ocupada). Vazio significa automático.

**O que é compartilhado**
- Um único mundo do Minecraft: blocos, mobs, TNT, fogo e crateras são os mesmos para todos. Cada jogador o vê pela
  própria câmera, composto na própria imagem do Trepang2.
- O chão de todos se alinha: o DeadPixel do host nivela o chão e o envia aos parceiros (F8 no host renivela para
  todos).
- Os mobs caçam todo jogador que tem o DeadPixel. Um golpe de mob tira de um parceiro tanta vida quanto do host (valem
  as regras de vida e de jogador derrubado do Trepang2 Co-op). A Camuflagem (E) esconde só quem a ativa.
- As balas de todos quebram blocos e acertam mobs, o chute de qualquer um arremessa mobs, cada granada deixa exatamente
  uma cratera e todos têm o modo construção com a própria barra. O golpe de espada de um parceiro também acerta os
  inimigos do Trepang2.
- Os inimigos do Trepang2 lutam contra mobs perto de qualquer jogador. O Foco (Q) de qualquer jogador desacelera o
  Minecraft para todos (o Trepang2 Co-op compartilha a câmera lenta).
- Um parceiro sem o DeadPixel ainda pode jogar na sessão: os mobs do Minecraft o deixam em paz, e ele não vê o
  Minecraft. Se o host não tiver o DeadPixel, o DeadPixel dos parceiros fica de fora dessa sessão.

**Teclas:** F8 renivela o chão e coloca blocos de teste à sua frente, F10 desenha o Minecraft por baixo ou por cima da
interface do jogo, Ctrl+F10 grava um trace de quadros no log (para relatar bugs). F4, F6 e F7 são do Trepang2 Co-op.

**Dano aos parceiros (host):** `partner_mob_damage` em `…\Win64\ue4ss\Mods\T2Passthrough\config.ini` (porcentagem,
0–200, padrão 100) ajusta o dano dos mobs aos parceiros. O launcher reescreve esse arquivo no SAVE e no REPAIR, então
ajuste de novo depois deles (ou defina `"partner_mob_damage"` em `%LOCALAPPDATA%\DeadPixel\state.json`).

**Explosões do Minecraft e jogadores (host ou solo, opcional):** `tnt_hurts_players=1` na seção `[deadpixel]` do mesmo
config.ini (padrão `0` = desligado, como antes) faz as explosões de TNT e de creepers do Minecraft ferirem você e os
parceiros por perto (cerca de metade do que um inimigo leva; paredes e blocos protegem). O launcher guarda o ajuste no
`state.json` (`"tnt_hurts_players": true`) e o grava no config.ini no SAVE e no REPAIR, então defina lá para ele
ficar.

**Limitações conhecidas**
- Sessões no modo Steam: ainda não (use o modo IP ou uma VPN).
- Testado com 4 jogadores num só PC em mapas de Horda e com 2 numa fase da campanha (incluindo um reinício). Sessões
  longas pela internet e o resto da campanha ainda foram pouco testados: conte para a gente o que encontrar.
- A armadura de um parceiro não reduz os golpes dos mobs nem as explosões (só a vida conta, como com as balas inimigas
  no Trepang2 Co-op).
- As flechas do Minecraft de um parceiro acertam os inimigos do Trepang2 (verificado), mas a morte conta para o host.

## Solução de problemas
- Nada do Minecraft no Trepang2: o Minecraft precisa estar no mundo antes de você iniciar uma fase; F5 liga a imagem.
  O Trepang2 precisa rodar em DirectX 11 (o padrão; o DEPLOY passa `-dx11`).
- O Foco não faz nada no começo de um simulador: o medidor começa vazio no próprio Trepang2 (abates o carregam).
- Logs: `…\Trepang2\CPPFPS\Binaries\Win64\ue4ss\UE4SS.log`, `…\ue4ss\Mods\T2Passthrough\history.log`,
  `…\Win64\ReShade.log`; Minecraft: `%LOCALAPPDATA%\DeadPixel\minecraft\logs\latest.log`.
- Depois de uma atualização do Trepang2: DeadPixel → INSTALL → REPAIR.

## Créditos
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (MIT), [ReShade](https://reshade.me) (BSD 3-Clause) de crosire,
  [Fabric Loader e Fabric API](https://fabricmc.net) (Apache 2.0), o exemplo *mc-gta5-passthrough* de rehan (MIT).
- Fontes: Chakra Petch, Share Tech Mono, Press Start 2P, Russo One, Play, PT Mono (SIL Open Font License).
- Feito com o Claude (Anthropic) no Claude Code. Projeto de fã, sem ligação com Trepang Studios, Team17, Mojang Studios ou
  Microsoft. *Trepang2* e *Minecraft* são marcas de seus donos.

## Licença
© 2026 ImmortalSouull. Todos os direitos reservados — este mod **não é de código aberto**. Ele só é publicado aqui no GitHub e no [Nexus Mods](https://www.nexusmods.com/trepang2/mods/358). Você pode jogá-lo, mostrá-lo em vídeos e lives (cite o mod, o autor ImmortalSouull e a página de onde baixou, com link) e adicioná-lo a Nexus Collections. Reenvios, versões modificadas, traduções e reaproveitamento do código precisam da minha permissão — Discord: **immortal_souul**. Termos completos: [LICENSE](LICENSE); partes de terceiros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
