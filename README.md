<h1 align="center">Spawn: Armageddon — port nativo para PC</h1>

<p align="center"><i>Spawn: Armageddon (PS2, PAL SLES-52326): port nativo para PC por recompilação estática (PS2Recomp). Gera a partir da sua ISO. Em desenvolvimento.</i></p>

<p align="center">
  <a href="https://github.com/otavix010/spawn-armageddon-pc/commits/main"><img alt="Última atualização" src="https://img.shields.io/github/last-commit/otavix010/spawn-armageddon-pc?label=%C3%BAltima%20atualiza%C3%A7%C3%A3o"></a>
  <a href="https://github.com/otavix010/otavix-launcher/releases/latest"><img alt="Baixar o Otavix Launcher" src="https://img.shields.io/badge/Otavix%20Launcher-baixar-b00020"></a>
  <img alt="Windows 10/11" src="https://img.shields.io/badge/Windows-10%2F11-0078d4">
  <img alt="Linux / SteamOS: beta" src="https://img.shields.io/badge/Linux%20%2F%20SteamOS-beta-e0a000">
</p>

<p align="center">
  <a href="#o-que-é">O que é</a> ·
  <a href="#estado-atual-em-desenvolvimento">Estado atual: em desenvolvimento</a> ·
  <a href="#plataformas">Plataformas</a> ·
  <a href="#requisitos">Requisitos</a> ·
  <a href="#desempenho-medido">Desempenho</a> ·
  <a href="#como-gerar">Como gerar</a> ·
  <a href="#perguntas-frequentes">Perguntas frequentes</a> ·
  <a href="#como-funciona">Como funciona</a> ·
  <a href="#licença-e-créditos">Licença e créditos</a> ·
  <a href="#english-summary">English</a>
</p>

> **Projeto de fãs, sem fins lucrativos.** *Spawn* é marca registrada da Todd McFarlane Productions; o jogo *Spawn: Armageddon* foi publicado pela Namco; este projeto não tem relação com a Todd McFarlane Productions nem a Bandai Namco. Este repositório **não contém o jogo**: você precisa da **sua própria cópia** do DVD (a versão europeia, **SLES-52326**).

> [!IMPORTANT]
> **Para jogar, baixe o [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest).** Ele baixa este port, pede a sua ISO, gera o jogo no seu PC e o mantém atualizado. Para relatar um problema ou pedir algo, use **"Reportar problema"** na página do jogo no launcher: o relatório já vai com o log e as configurações, e é por ele que as correções saem mais rápido.
>
> **To play, download the [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest).** It downloads this port, asks for your ISO, makes the game on your PC and keeps it updated. To report a problem or ask for something, use **"Report a problem"** on the game's page in the launcher: the report carries the log and the settings, and that is how fixes come out fastest.

[English summary below](#english-summary)

## O que é

Um port **nativo** do *Spawn: Armageddon* (PlayStation 2, 2003) para Windows. Não é um emulador: o código do jogo é **traduzido para C++ e compilado** para x86-64 (recompilação estática), com o motor PS2 próprio do projeto (Otavix).

Como o código do jogo não pode ser distribuído, **o seu PC gera e compila a parte do jogo a partir da sua ISO**. Um comando só faz tudo.

## Estado atual: em desenvolvimento

Já dá para ver o jogo: inicia, carrega os módulos do IOP e os sons, passa pela escolha de idioma, pela checagem do cartão de memória e pelo **menu principal** (com a arte e o logo originais) e entra na **primeira fase em 3D**, com a cidade, a catedral, o Spawn e as cenas texturizados como no PlayStation 2. **Agora roda a 60 FPS, inclusive nas cenas mais pesadas** (testado num Ryzen 7 9800X3D; usa uns 6 núcleos e mantém 60 FPS mesmo limitado a 8 threads lógicas). Os microprogramas de geometria do VU1 são traduzidos para C++ na sua máquina, a partir do executável do seu disco (a etapa "VU1" do gerador; o repositório só traz onde eles ficam: offsets e tamanhos), e a rasterização usa AVX2 em várias threads. **Agora com som** (o chip de som SPU2 é emulado: música, efeitos e ambiente) **e com os vídeos** (abertura, história e demonstração). A jogabilidade já foi testada (andar, pular, atacar, tutorial da primeira fase; 15 minutos seguidos sem travar); falta testar salvar e as fases seguintes. Por enquanto, só para testes.

## Teclado e mouse

O teclado e o mouse funcionam junto com o controle. As teclas são trocadas na página **Controles** do
[Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest), que também liga ou desliga o teclado e o mouse e ajusta a sensibilidade. Teclas padrão:

| Botão do PlayStation 2 | Tecla padrão |
|---|---|
| Analógico esquerdo | W A S D |
| Analógico direito | mouse (ou I J K L) |
| Direcional | setas |
| X | Espaço ou X |
| Bola | C ou Esc |
| Quadrado | botão esquerdo do mouse ou Z |
| Triângulo | botão direito do mouse ou V |
| L1 / R1 | Q / E |
| L2 / R2 | Shift esquerdo / Shift direito |
| L3 / R3 | F / botão do meio do mouse |
| START / SELECT | Enter / Tab |

O ponteiro do mouse só fica preso na janela depois da primeira tecla do jogo; Alt+Tab solta. F10 (medidor de desempenho), F11 e Alt+Enter (tela cheia) continuam sendo atalhos do port. Sem o launcher: `PS2X_TECLADO=0|1`, `PS2X_MOUSE=0|1`, `PS2X_MOUSE_SENS=5..200` e `PS2X_TECLAS="cross=space;square=mouse1 j;lstick_up=w"` (botão=teclas, separados por `;`).

## Salvar e carregar o estado (save state)

Além do save do próprio jogo (cartão de memória), dá para salvar o momento exato e voltar a ele, como nos emuladores, em 9 espaços:

- **Teclado:** F5 salva, F8 carrega, F6 e F7 trocam o espaço.
- **Controle:** segure **Select** e aperte **RB** para salvar, **LB** para carregar, e esquerda/direita no direcional para trocar o espaço. O Select usado nessas combinações não chega ao jogo; sozinho, ele funciona normalmente.

Um aviso curto na tela confirma ("Estado salvo no espaço 3"). Não dá para salvar durante um vídeo; o aviso diz quando. Os estados ficam em `estados\` na pasta do port e valem só para a mesma versão do port: depois de uma atualização, os estados antigos são recusados (os saves do cartão continuam valendo). Carregar um estado não volta o cartão de memória no tempo. Desligar: na página **Controles** do launcher, ou `PS2X_ESTADOS=0`.

## Plataformas

| | **Windows** | **Linux / SteamOS** |
|---|---|---|
| Situação | **em desenvolvimento** (este port) | **beta** (pelo Proton) |
| Como jogar | pelo launcher, ou `gerar.cmd` e `jogar.cmd` | pelo launcher (versão Linux), ou `scripts/linux/gerar.sh --iso <sua ISO>` e `jogar.sh` |

## Requisitos

- **Windows 10/11 64 bits**, com o **Visual Studio 2022 Build Tools** (C++ e CMake; o comando está em [Como gerar](#como-gerar)). O launcher confere isso para você.
- A **sua ISO** do *Spawn: Armageddon*, na versão europeia (PAL) (**SLES-52326**). O gerador confere o executável e, se não bater, diz se é outra edição (outra região ou versão) ou o mesmo disco com o executável modificado.
- **Memória:** o gerador usa uns 3 GB de RAM por compilação em paralelo e escolhe o paralelismo pela memória livre; com pouca RAM funciona, só demora mais.
- **Disco:** alguns GB livres para os arquivos do disco, o código traduzido e a compilação (um jogo desta família usa uns 5 GB; o seu pode variar com o tamanho do disco).
- **AVX2 não é obrigatório**: o gerador detecta a CPU e usa as bibliotecas AVX2 ou SSE4.

## Desempenho medido

FPS de jogo, no motor publicado, sem a resolução interna (1x). **Só colocamos o que foi medido**; as demais máquinas ainda não foram testadas com este jogo.

| Máquina | CPU | GPU | FPS |
|---|---|---|---|
| **PC 1** | Ryzen 7 9800X3D | RTX 5080 | ~60 (60 s seguidos, build de 09/11) |
| **PC 2** | Core i5-11400F | RX 9060 XT | não medido |
| **Notebook** | Core i5-10300H (4/8) | GTX 1650 | não medido |
| **Portátil** | Legion Go S (Linux) | Radeon 780M | roda pelo Proton (gerado do zero, jogado, save state salva e carrega): 14 a 19 na 1ª fase, com limite de 10 W |

### Por número de núcleos (motor 0.1.13)

**No 4x, 60 FPS travado com 8, 6, 4 e até 2 núcleos** (mínimo de 58 a 60).

| Núcleos / threads | 4x: FPS médio (mínimo) |
|---|---|
| 8 / 16 | 60 (58–60) |
| 6 / 12 | 60 (58–60) |
| 4 / 8 | 60 (58–60) |
| 4 / 4 | 60 (58–60) |
| 2 / 4 | 60 (58–60) |

**Como medimos:** Ryzen 7 9800X3D + RTX 5080, 1080p, com o jogo preso a menos núcleos pelo Windows (afinidade), média do começo do jogo (uma rodada). Isso dá uma boa ideia, mas um processador fraco de verdade (menos cache, clock menor) pode render menos que um 9800X3D limitado. Entre rodadas há variação de 3 a 5 FPS.

## Problemas conhecidos

- Nas versões antigas do port, o jogo podia **cair por volta dos 25 s ao pular os vídeos**. Já está corrigido no motor publicado (nos nossos testes com o motor 0.1.39, pulando os vídeos, o jogo segue normal no Windows e no Linux); se ainda acontecer com você, use "Reportar problema" no launcher.
- Esta é a **versão europeia (PAL)** apenas (SLES-52326); outras regiões e versões são recusadas pelo gerador, com o motivo.

## Como gerar

### Pelo Otavix Launcher

O [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest) lista este port como **em desenvolvimento**: ele baixa o port, pede a ISO, gera o jogo e abre.

### À mão

**1. O que você precisa ter:** a sua cópia do *Spawn: Armageddon* **europeu** (SLES-52326, "Spawn - Armageddon (Europe) (En,Fr,De,Es,It)") como imagem **.iso** do DVD. O gerador confere o executável do jogo pelo hash: outras versões não servem, porque o mapa de funções é o da europeia.

**2. Instale as ferramentas (uma vez só)**, num terminal:
```
winget install Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --add Microsoft.VisualStudio.Component.VC.CMake.Project --includeRecommended"
```
O resto o gerador baixa sozinho: o motor do port (pacote pronto, conferido pelo SHA-256) e o FFmpeg (LGPL). Não precisa de Python nem de Git.

**3. Baixe este repositório** (botão *Code > Download ZIP*, ou `git clone`) e extraia numa pasta **sem espaços no caminho**, por exemplo `C:\spawn-armageddon-pc`. Deixe uns 5 GB livres nesse disco (os arquivos do disco, o código traduzido e a compilação).

**4. Clique duas vezes em `gerar.cmd`** e escolha a ISO. Ele:
- confere a ISO e extrai os arquivos do disco para `trabalho\disc`;
- baixa o motor do port (pacote pronto, conferido pelo SHA-256);
- traduz o código do jogo para C++ (só no seu PC);
- compila o código do jogo (de 5 a 30 minutos, conforme o PC; precisa de 16 GB de RAM ou mais).

**5. Jogue com `jogar.cmd`.** O jogo lê os arquivos de `trabalho\disc` e a ISO no lugar onde ela estava na geração (se mudar a ISO de lugar, rode `gerar.cmd -RefazerDe 2`).

Depois de atualizar o port, `gerar.cmd -RefazerDe 3` baixa o motor novo, retraduz e recompila sem extrair o disco de novo. Com o componente "C++ Clang tools" do Visual Studio instalado, a geometria compila com o clang-cl e fica um pouco mais rápida (sem ele, usa o MSVC).

## Perguntas frequentes

**Este repositório tem o jogo?** Não. Você precisa da sua própria cópia do DVD; o gerador monta o port no seu PC a partir da sua ISO.

**Roda no Linux ou no SteamOS?** Sim, em beta, pelo Proton. Use o GE-Proton (testado: GE-Proton 11; outros Proton podem funcionar, mas não foram testados), instalado na Steam, e abra a Steam uma vez; depois use o launcher (versão Linux) ou gere com `scripts/linux/gerar.sh --iso <sua ISO>` e jogue com `jogar.sh`. Na primeira vez o gerador baixa as ferramentas de compilação (o LLVM e o SDK do Windows); quem já gerou um port do *God of War: Ascension* ou de PSP não baixa de novo. Testamos num portátil com Linux (Legion Go S): gera do zero, joga e o save state salva e carrega.

**O gerador disse "executável modificado" ou "edição diferente". E agora?** "Edição diferente" é outra região ou versão do disco; "executável modificado" é o mesmo disco com um executável alterado (patch, tradução, hack ou outra tiragem). Use uma cópia original sem modificações (SLES-52326).

**Saiu uma atualização do port. O que faço?** Atualize pelo launcher e gere de novo (`gerar.cmd -RefazerDe 3` à mão): ele baixa o motor novo, retraduz e recompila sem extrair o disco de novo.

**Onde relato um problema?** No launcher, em **"Reportar problema"** na página do jogo.

## Como funciona

- **O motor** (tradutor MIPS R5900 → C++ e runtime: GS, VU1, DMA, IOP, áudio SPU2, cartão de memória) é próprio do projeto e vem pronto (bibliotecas compiladas); o seu PC só traduz e compila o código do jogo.
- **O mapa de funções** (`jogo\ghidra_funcoes.csv`) veio de uma análise com o [Ghidra](https://ghidra-sre.org/) e a extensão ghidra-emotionengine-reloaded: são só endereços e nomes, nada do código do jogo. `jogo\entradas_extra.txt` lista funções chamadas só por ponteiro e alvos de tabelas de salto que a análise não marcou, e `jogo\stubs_extra.txt` as funções trocadas por respostas fixas; `jogo\stubs_tirar.txt` as que voltam a rodar o código do jogo (o som fala com o driver de som de verdade).

## Licença e créditos

- **O nosso código** (`gerar.ps1`, `gerar.cmd`, `ferramentas\`): [MIT](LICENSE); os avisos do motor e de marcas estão em [AVISOS.md](AVISOS.md).
- **O motor do port** (pacote `otx-motor-ps2`, baixado pronto pelo gerador) não é coberto pela licença MIT; os avisos de terceiros dele (raylib e glfw: zlib; FFmpeg: LGPL, DLLs à parte) estão no `TERCEIROS.txt` do pacote.
- *Spawn* é marca registrada da Todd McFarlane Productions; o jogo *Spawn: Armageddon* foi publicado pela Namco. Este é um projeto de fãs, sem fins lucrativos, sem relação com a Todd McFarlane Productions nem a Bandai Namco nem endossado por elas.

**Como é feito:** o Otavix é um projeto de fãs, sem fins lucrativos, desenvolvido com a ajuda de assistentes de IA (Claude, da Anthropic), que escrevem e testam boa parte do código sob a direção do autor. Cada versão passa por testes antes de ser publicada, e os reports dos jogadores entram no mesmo ciclo.

## English summary

A **native PC port** of *Spawn: Armageddon* (PlayStation 2, 2003) made by **static recompilation** with the project's own PS2 engine. **Work in progress.** It reaches the 3D levels at 60 FPS, **with sound** (emulated SPU2) **and the FMV videos**. **Save states** in 9 slots: F5 saves, F8 loads, F6/F7 change the slot (controller: hold Select + RB / LB / D-pad left-right); they work only with the same port version.

**Platforms:** Windows 10/11, and Linux / SteamOS in beta through Proton (tested with GE-Proton 11; other Proton versions may work but were not tested; install it in Steam, then use the Linux launcher or `scripts/linux/gerar.sh --iso <your ISO>` and `jogar.sh`). Performance is listed only where we measured it (see the table above); machines not listed are not measured yet. **Easiest: the [Otavix Launcher](https://github.com/otavix010/otavix-launcher/releases/latest).** Per CPU core count (engine 0.1.13, 9800X3D limited by affinity): 60 FPS locked at 4x with 8, 6, 4 and even 2 cores.

**Bring your own game**: no game code or data here, only the function map (addresses) and translation settings. You need the **European** release (SLES-52326, Redump "Spawn - Armageddon (Europe) (En,Fr,De,Es,It)") as an **.iso**. Install Visual Studio 2022 Build Tools with C++ and CMake (commands above), download this repository to a path without spaces, double-click **`gerar.cmd`** (it checks your ISO, extracts the disc files, downloads the prebuilt engine package (no Git needed), translates the game code on your PC and builds it, in 5 to 30 minutes), then play with **`jogar.cmd`**.

License: our scripts are MIT; the engine package is not covered by it, and its third-party notices are in its `TERCEIROS.txt`. *Spawn* is a trademark of Todd McFarlane Productions; *Spawn: Armageddon* was published by Namco; this is a non-commercial fan project, not affiliated with or endorsed by Todd McFarlane Productions or Bandai Namco.

**How it is made:** Otavix is a non-profit fan project developed with the help of AI assistants (Anthropic's Claude), which write and test much of the code under the author's direction. Every release is tested before it is published, and player reports feed the same loop.
