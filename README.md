# 🖥️ Batocera Desktop JC

**Modo desktop completo para o Batocera (tecla F1)** — área de trabalho escura, barra com menu, Brave + Tor, PeaZip, qBittorrent, terminal, editor, print e gravação de tela. Tudo em **português** e instalado com **um único comando**.

Por **JC GAMES** — @JCGAMESCLASSICOS

---

## 🚀 Instalação

No Batocera, com o **F1 fechado**, abra um terminal (SSH ou F4) e rode:

```bash
curl -sL https://github.com/JeversonDiasSilva/batocera-desktop-jc/releases/download/v1.0/install-desktop.sh | bash
```

Depois, no EmulationStation, aperte **F1**.

### Desinstalar

```bash
curl -sL https://github.com/JeversonDiasSilva/batocera-desktop-jc/releases/download/v1.0/install-desktop.sh | bash -s -- desinstalar
```

> Os perfis do Brave e do qBittorrent (favoritos, senhas, torrents) são mantidos.

---

## ✨ O que vem no pacote

### Área de trabalho (F1)
- Papel de parede **JC GAMES**
- **Barra escura com ocultar automático** (encoste o mouse na borda de baixo)
  - Botão **BATOCERA.LINUX** com menu de aplicativos
  - Atalhos: **Brave**, **Brave Tor**, **PeaZip**, **qBittorrent**, **Terminal**, **Print**, **Rec**
  - Lista de janelas abertas, indicador **● REC** e relógio
- **Tema escuro** (Adwaita Dark) nas janelas e barras de título
- **Ícones Papirus-Dark**
- Gerenciador de arquivos com as partições **BATOCERA** e **SHARE** (e pendrives/HDs) à esquerda, com ícone de disco
- Pendrives e HDs **montam na hora** ao plugar — inclusive a **SHARE de outro pendrive/HD com Batocera**, que a v44 ignorava
- **Som ao conectar e desconectar** pendrive, HD, controle ou teclado USB (sons do Linux Mint, CC-BY-4.0) — mudo só nos primeiros segundos do boot
- Janelas com borda, minimizar/maximizar/fechar e **Alt+Tab**

### Programas
| Programa | Descrição |
|---|---|
| **Brave** / **Brave Tor** | Navegador nativo (versão oficial mais recente) + janela privada pela rede Tor |
| **PeaZip** | Compactador (zip, 7z, rar, tar…) — pt-BR, tema escuro |
| **qBittorrent** | Cliente torrent — pt-BR, tema escuro, downloads em `/userdata/system/Downloads` |
| **xfce4-terminal** | Terminal padrão |
| **Mousepad** | Editor de texto padrão |
| **mpv** | Abre imagens, vídeos e músicas em **tela cheia** |
| **fastfetch** | Informações do sistema com o mascote JC |

> Brave, PeaZip e qBittorrent são baixados **direto do GitHub oficial** de cada projeto, sempre na versão mais recente.
> A `libcups.so.2` que o Brave precisa (não vem na v44) vai junto, do Debian 13, em `brave/lib`.

### Sistema
- Sistema e EmulationStation em **Português (Brasil) — pt_BR** (só troca se estiver em outro idioma; vale depois de reiniciar)
- Teclado **Português (Brasil) — ABNT2**, que continua em pt-BR mesmo ao tirar e recolocar o teclado
- **Teclado numérico (Num Lock) sempre ligado** — no boot e ao conectar um teclado depois (serviço `jcgames_numlock`; para desligar: `batocera-services disable jcgames_numlock`)
- Menu **LAYOUT DO TECLADO** do EmulationStation com os nomes em português ("Português (Brasil)" em vez de "Portuguese (Brazil)")
- Fuso horário **America/Sao_Paulo** (horário de Brasília)

---

## ⌨️ Atalhos

| Tecla / ação | O que faz |
|---|---|
| **F1** (no EmulationStation) | Abre o modo desktop |
| **F4** (no gerenciador de arquivos) | Terminal na pasta atual |
| **Terminal pela barra** | Terminal com o fastfetch |
| **Print Screen** | Print da tela (PNG) → `/userdata/screenshots` — funciona em qualquer lugar: EmulationStation, jogos e desktop |
| **Shift + Print Screen** | Grava / para a gravação → `/userdata/recordings` — em qualquer lugar |
| **Clique no ● REC** | Para a gravação |
| **Alt + Tab** | Alterna entre janelas |
| **Alt + F4** | Fecha a janela |

Para sair do modo desktop, feche a janela do gerenciador de arquivos — o EmulationStation volta.

### 🎥 Gravação de tela
- **1080p a 60 fps**, H.264 4:4:4 (qualidade visualmente sem perda)
- **Som do sistema** em FLAC (sem perda)
- Arquivo `.mkv` — abre no mpv, VLC, editores de vídeo e sobe no YouTube
- Ocupa cerca de 100–300 MB por minuto (qualidade máxima)

> Alguns celulares e navegadores não reproduzem vídeo 4:4:4. Para editar ou publicar, use VLC, um editor de vídeo ou suba direto no YouTube.

---

## 📋 Requisitos

- **Batocera v44** (x86_64) — versão testada
- Cerca de **1,1 GB** livres em `/userdata`
- Internet durante a instalação (≈ 390 MB de download)

> Em versões anteriores do Batocera o instalador avisa que a barra e o menu podem não funcionar.

---

## 📁 Onde fica cada coisa

Tudo fica em `/userdata/system/.dev/apps/`:

```
desktop/      modo desktop, barra, menu, temas, ícones, print/rec
brave/        Brave (browser/, lib/ com a libcups e profile/)
peazip/       PeaZip
qbittorrent/  qBittorrent (app/, profile/, tema/)
xfce/         xfce4-terminal e Mousepad
fastfetch/    fastfetch e o logo do mascote
```

Fora de `/userdata`, só são alterados (e salvos no overlay): `/usr/bin/filemanagerlauncher` (F1), `/etc/openbox/rc.xml`, as traduções pt-BR do terminal/editor, as teclas Print Screen no `triggerhappy` (`/etc/triggerhappy/triggers.d/multimedia_keys.conf`), a regra do som USB (`/etc/udev/rules.d/99-jcgames-sons-usb.rules`), o teclado pt-BR do X (`/etc/X11/xorg.conf.d/00-jcgames-teclado-br.conf`) e os nomes do menu de teclado (`/usr/bin/batocera-keyboard`). Os originais ficam em `/userdata/system/.dev/apps/desktop/backup/` e voltam ao desinstalar; os arquivos novos são apagados.

**Não mexe** em jogos, ROMs, saves, configurações do EmulationStation nem em dados pessoais.

---

## 🙏 Créditos

- Visual inspirado no **[Batocera.PLUS](https://github.com/AlexxandreFS/Batocera.PLUS)** (Alexandre Freire dos Santos)
- [Batocera.linux](https://batocera.org) · [Brave](https://brave.com) · [PeaZip](https://peazip.github.io) · [qBittorrent](https://www.qbittorrent.org) · [fastfetch](https://github.com/fastfetch-cli/fastfetch) · [mpv](https://mpv.io)
- Ícones [Papirus](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme) · tema [Catppuccin para qBittorrent](https://github.com/catppuccin/qbittorrent)
- tint2, jgmenu, xfce4-terminal e Mousepad dos pacotes do [Debian](https://www.debian.org)

Cada programa mantém a sua própria licença.

---

**JC GAMES** — jogos clássicos, Fightcade e Batocera 🎮
