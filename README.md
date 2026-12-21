# Clipboard Playlist

Monta uma fila de vídeos a partir do **histórico da área de transferência** e toca tudo no
**[mpv](https://mpv.io)**. Funciona com YouTube e qualquer outro site suportado pelo
**[yt-dlp](https://github.com/yt-dlp/yt-dlp)**.

Copie links de vídeos no navegador: eles entram na fila do app sozinhos, com thumbnail,
título e duração. Escolha um vídeo e aperte **Enter**.

## Funcionalidades

- Fila montada a partir do histórico do clipboard (hoje via `cliphist`), só com links http/https,
  sem repetições e na ordem em que foram copiados. A fila acompanha o histórico: o que é
  copiado entra sozinho, e o que sai da fila sai também do histórico.
- Itens numerados pela posição na fila, com thumbnail, título e duração (obtidos com o
  yt-dlp), guardados em cache no disco para abrir o app sem consultar tudo de novo.
- Filtro por título ou site, com navegação completa pelo teclado.
- O mpv toca numa janela própria e **continua tocando ao fechar o app**. Ao reabrir, o app
  se reconecta a ele.
- Uma única instância: abrir o app de novo traz a janela existente para frente.
- Cookies do navegador (brave, brave-origin, chromium ou firefox) para os vídeos que o
  YouTube só libera com login, escolhidos no seletor **Cookies** do cabeçalho.
- Interface em GTK4/libadwaita, com as cores do tema GTK do sistema: segue o
  `~/.config/gtk-4.0/gtk.css` (por exemplo, as cores geradas pelo DankMaterialShell a
  partir do papel de parede).

## Requisitos

| Requisito | Para quê | Como verificar |
|---|---|---|
| Linux | Sockets Unix e `XDG_RUNTIME_DIR` | — |
| [Rust](https://rustup.rs) **1.92 ou mais novo** | Compilar (exigido pelo `gtk4` 0.11) | `rustc --version` |
| GTK **4.18+** e libadwaita **1.7+**, com os arquivos de desenvolvimento | Interface | `pkg-config --modversion gtk4 libadwaita-1` |
| [mpv](https://mpv.io) | Reproduzir os vídeos | `mpv --version` |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Usado pelo mpv para abrir os links e pelo app para buscar título, duração e thumbnail | `yt-dlp --version` |
| [cliphist](https://github.com/sentriz/cliphist) gravando o histórico (`wl-paste --watch cliphist store`) e [wl-clipboard](https://github.com/bugaevc/wl-clipboard) | Ler, acompanhar e editar o histórico da área de transferência | `cliphist list` |
| Sessão gráfica Wayland | Janela do app e clipboard (`wl-paste`) | — |

Não é preciso instalar OpenSSL: o download das thumbnails usa `rustls`.

### Instalando as dependências

Arch Linux:

```sh
sudo pacman -S rustup gtk4 libadwaita pkgconf mpv yt-dlp cliphist wl-clipboard
rustup default stable
```

Debian/Ubuntu (o `yt-dlp` dos repositórios costuma estar desatualizado; prefira a versão
oficial do projeto):

```sh
sudo apt install libgtk-4-dev libadwaita-1-dev pkg-config mpv curl cliphist wl-clipboard
curl https://sh.rustup.rs -sSf | sh
# yt-dlp: veja https://github.com/yt-dlp/yt-dlp#installation
```

O cliphist só grava o histórico se `wl-paste --watch cliphist store` estiver rodando na
sessão (por exemplo, no `spawn-at-startup` do niri ou no `exec-once` do Hyprland). O comando
`cliphist list` precisa listar o seu histórico.

> **Mantenha o yt-dlp atualizado.** Os sites mudam com frequência; quando vídeos param de
> tocar ou de mostrar título e thumbnail, quase sempre a solução é atualizar o yt-dlp.

## Compilando e executando

```sh
git clone https://github.com/gaugusto/myClipboardPlaylist.git myClipboardPlayList
cd myClipboardPlayList
cargo build --release
./target/release/my_clipboard_playlist
```

Ou, durante o desenvolvimento:

```sh
cargo run --release
```

### Instalando

```sh
cargo install --path .
```

O binário `my_clipboard_playlist` vai para `~/.cargo/bin` (que precisa estar no `PATH`).

Para o app aparecer no menu/lançador, crie `~/.local/share/applications/myclipboardplaylist.desktop`:

```ini
[Desktop Entry]
Type=Application
Name=Clipboard Playlist
Comment=Fila de vídeos a partir da área de transferência
Exec=my_clipboard_playlist
Icon=multimedia-video-player
Terminal=false
Categories=AudioVideo;Video;Player;
StartupWMClass=myclipboardplaylist
```

O `app_id` da janela (Wayland) é `myclipboardplaylist`. Use esse nome em regras de janela do
compositor, como o `window-rule` do niri ou o `windowrule` do Hyprland.

## Como usar

1. Copie links de vídeos (YouTube, Vimeo, SoundCloud, …).
2. A fila acompanha o histórico do clipboard: o app o lê ao abrir, a cada cópia (via
   `wl-paste --watch`) e quando a janela volta ao foco. A fila passa a ter os links
   válidos do histórico: os novos entram no fim e os que saíram do histórico saem da fila.
   Se o histórico não tiver nenhum link válido, a fila fica como está.

   Links que não são vídeo ficam de fora. Arquivos de imagem ou documento (`.jpg`, `.pdf`,
   …) e fotos de posts do X (`/photo/…`) nem entram na fila. Os demais entram e, se o
   yt-dlp disser que não há vídeo ali ("Unsupported URL", "No video", "… is unavailable"),
   saem sozinhos (exceto o que estiver tocando). Esses links ficam anotados no cache e não
   voltam ao reabrir o app; o **Limpar** apaga essa lista. Falhas passageiras (sem
   rede, por exemplo) não removem nada.
3. Escolha um vídeo e aperte **Enter**, dê um clique duplo ou use o botão **▶**. Os
   próximos tocam em sequência. No vídeo que está tocando, o botão vira **⏸** e pausa;
   pausado, ele continua de onde parou (Enter e clique duplo fazem o mesmo). Tudo acontece
   no mesmo mpv: nenhum player novo é aberto. Enquanto um vídeo abre, o botão dele gira e
   os outros ficam apagados: nenhum outro vídeo pode ser aberto até ele começar a tocar.
4. Use o mpv normalmente para pausar (espaço), avançar ou voltar na fila (`>` / `<`) e
   fechar (`q`). Pausar pelo mpv também atualiza o botão no app. Fechar o mpv não esvazia
   a fila: ela continua no app, na mesma ordem, pronta para tocar de novo.
5. Para mudar a ordem, **arraste o item** com o mouse: uma linha mostra onde ele vai
   cair, e a lista rola sozinha perto das bordas. Pelo teclado, **Alt+↑ / Alt+↓** move o
   item selecionado uma posição. A ordem é mantida quando o histórico muda e lembrada ao
   reabrir o app, mesmo que o mpv tenha fechado. Com o filtro ativo, o item cai logo antes
   do item visível que fica abaixo da linha (no Alt+↑/↓, troca de lugar com o visível
   vizinho). O vídeo que está tocando pode ser movido sem parar.
6. O **✕** de um item o tira da fila e também **exclui o link do histórico do clipboard**
   (`cliphist delete`, todas as cópias dele) e do cache, para que ele não volte.
7. O botão **Limpar** (ou **Ctrl+L**) pede confirmação: clique de novo (ou aperte Ctrl+L de
   novo) em até 4 segundos; Esc cancela. Ele para o mpv e esvazia a fila, **apaga todo o
   histórico do clipboard** (`cliphist wipe`, não só os links) e limpa o cache de
   thumbnails, títulos e durações.

### Cookies do navegador

Alguns vídeos do YouTube só abrem com login ("Sign in to confirm you're not a bot"): ficam
"sem informações" e não tocam. No seletor **Cookies** do cabeçalho, escolha o navegador
em que você está logado no YouTube (brave, brave-origin, chromium ou firefox). O app passa
`--cookies-from-browser` ao yt-dlp, tanto nas consultas de título/thumbnail quanto no mpv
(via `ytdl-raw-options`, sem mexer nas outras opções do seu `mpv.conf`), e refaz as
consultas que tinham falhado. A escolha é lembrada; o padrão é **nenhum**.

- **Perfil**: se o navegador tem vários perfis, o app usa o que tem login no YouTube (se
  mais de um tiver, o usado por último). Sem isso, o yt-dlp lê o perfil gravado por
  último, que pode não ter login, e os vídeos falham com "o site pediu login". A escolha
  é refeita ao abrir o app, quando a janela ganha foco e quando o clipboard muda: um
  login novo vale sem reiniciar. Se nenhum perfil tem login, fica a escolha do yt-dlp.
- **brave-origin**: o yt-dlp não o conhece pelo nome; o app usa os perfis do Brave em
  `~/.config/BraveSoftware/Brave-Origin`.
- Nos navegadores baseados no Chromium, fora do KDE, o app força o chaveiro
  `gnomekeyring`: a detecção automática do yt-dlp falha em ambientes como niri e Hyprland
  e os cookies não são decifrados.

Itens novos entram na fila **sem tocar**: nada começa a tocar sozinho. Se o vídeo que está
tocando continuar no histórico, as mudanças na fila não o interrompem.

### Atalhos

É só digitar para filtrar: o texto vai para o campo de filtro mesmo com o foco na lista.
As setas (também com Alt), o Enter e o Esc valem com o foco no filtro ou na lista.

| Tecla | Ação |
|---|---|
| ↑ / ↓ ou Ctrl+K / Ctrl+J | Percorrer a lista |
| Enter | Tocar o vídeo selecionado; no que está tocando, pausar/continuar |
| Alt+↑ / Alt+↓ | Mover o vídeo selecionado uma posição na fila |
| Ctrl+L | Limpar a fila, o histórico do clipboard e o cache (repita para confirmar) |
| Esc | Cancelar o Limpar; limpar o filtro; com o filtro vazio, fechar a janela |
| Ctrl+H | Mostrar/ocultar a ajuda de atalhos no rodapé |

## Como o app e o mpv convivem

- O app inicia **um único mpv** (`--idle`) e o controla pelo
  [JSON IPC](https://mpv.io/manual/master/#json-ipc). A janela do mpv só aparece quando um
  vídeo começa a tocar.
- **Ao fechar o app com algo tocando**, o mpv continua e fecha sozinho quando a fila
  terminar. **Com o mpv parado**, ele é encerrado junto com o app.
- **Ao reabrir o app**, ele se reconecta ao mpv que ficou tocando e mostra a fila dele.
- O mpv roda num grupo de processos próprio: um Ctrl+C no terminal que abriu o app não
  o derruba.
- O app define o `ytdl-format` do mpv para preferir os formatos **HLS** (m3u8), o que
  substitui o `ytdl-format` do seu `mpv.conf`. Nos formatos DASH do YouTube (o padrão do
  mpv), o servidor de vídeo responde **403** ao mpv. Se um vídeo não tiver HLS, o mpv usa
  o DASH mesmo assim.

## Arquivos usados

| Caminho | Conteúdo |
|---|---|
| `$XDG_RUNTIME_DIR/myclipboardplaylist.sock` | Trava de instância única (removido ao fechar) |
| `$XDG_RUNTIME_DIR/myclipboardplaylist-mpv.sock` | Socket IPC do mpv |
| `~/.config/myclipboardplaylist/settings.json` (ou `$XDG_CONFIG_HOME/…`) | Navegador dos cookies, ordem da fila, visibilidade da ajuda e tamanho da janela |
| `~/.local/share/myclipboardplaylist/app.ron` | Configurações da versão antiga (egui), lidas uma vez se o `settings.json` não existir |
| `~/.cache/myclipboardplaylist/` (ou `$XDG_CACHE_HOME/myclipboardplaylist/`) | Cache de títulos, durações (`metadata.json`), thumbnails (`thumbs/`) e links sem vídeo (`nao_videos.json`); limpo pelo Limpar |

Se o app for encerrado à força, os sockets que ficarem para trás são detectados e
reaproveitados na próxima execução.

## Testes

```sh
cargo test                 # testes rápidos, sem rede
cargo test -- --ignored    # consulta real ao yt-dlp (precisa de internet)
cargo clippy --all-targets
```

## Solução de problemas

| Sintoma | Causa provável / solução |
|---|---|
| Status "não foi possível executar `cliphist`" ou "`cliphist … ` falhou" | `cliphist` não instalado. Teste `cliphist list`. |
| A fila fica vazia, mesmo copiando links | O `wl-paste --watch cliphist store` não está rodando, então nada é gravado no histórico. Inicie-o com a sessão. |
| Um link copiado não entra na fila | Só entram entradas que sejam **apenas** um link http/https; textos com um link no meio são ignorados. Se o `wl-paste --watch` não estiver funcionando, troque de janela e volte: o app relê o histórico ao ganhar foco. |
| "sem informações" e, no erro do yt-dlp (passe o mouse sobre o item), "Sign in to confirm you're not a bot" | O YouTube pede login para esse vídeo. Escolha no seletor **Cookies** o navegador em que você está logado no YouTube. Se aparecer "could not find … cookies database" ou "cannot decrypt", o navegador escolhido não é o que você usa (ou o chaveiro não está desbloqueado). |
| Itens com "sem informações" | Atualize o yt-dlp. Passe o mouse sobre o item para ver a mensagem de erro do yt-dlp. |
| Vídeo marcado com **FALHOU** | O aviso diz qual vídeo não tocou e por quê, e o mpv segue para o próximo da fila. Passe o mouse sobre o item para ver a mensagem original e use o botão ↻ para tentar de novo. Em geral, atualizar o yt-dlp resolve; se o motivo for login, escolha o navegador em **Cookies**. |
| Todos os vídeos do YouTube falham, e o log do mpv mostra `HTTP error 403 Forbidden` | O YouTube recusa o download dos formatos DASH pelo mpv; o app já pede os formatos HLS. Se continuar, atualize o yt-dlp e confira com `mpv --ytdl-format='bv*[protocol^=m3u8]+ba/b' <link>`. |
| Um link de vídeo some da fila logo depois de entrar | O yt-dlp disse que não há vídeo nele (site sem suporte ou vídeo indisponível). Atualize o yt-dlp e use **Limpar** (Ctrl+L), que esquece os links rejeitados (e apaga o histórico). |
| Título ou thumbnail desatualizados | Vêm do cache. Remova o item (✕) e copie o link de novo para consultá-lo outra vez. |
| "não foi possível iniciar o mpv" | Instale o mpv e verifique se ele está no `PATH`. |
| Abrir o app não abre outra janela | É esperado (instância única). A janela existente é trazida para frente; alguns compositores Wayland apenas a marcam como pedindo atenção. |
| Erro de compilação citando `rust-version` | Atualize o Rust: `rustup update` (mínimo 1.92). |
| Erro de compilação "`gtk4.pc`" ou "`libadwaita-1.pc`" não encontrado | Faltam o GTK4/libadwaita de desenvolvimento ou o `pkg-config`. Veja [Instalando as dependências](#instalando-as-dependências). |
| As cores não mudaram depois de trocar o papel de parede | O GTK lê o `~/.config/gtk-4.0/gtk.css` ao abrir: feche e abra o app. |

## Estrutura do código

```
src/
  main.rs             inicialização, mensagens das threads (AppMsg, Notifier)
  app.rs              estado e regras da fila, sem widgets
  ui.rs               interface (GTK4/libadwaita): cabeçalho, filtro, lista, rodapé e atalhos
  settings.rs         configurações salvas (e migração das da versão em egui)
  mpv.rs              inicia, reconecta e controla o mpv via JSON IPC
  history.rs          fontes de histórico do clipboard (trait HistorySource + cliphist)
  metadata.rs         título, duração e thumbnail via yt-dlp (4 consultas em paralelo)
  cache.rs            cache em disco dos metadados e das thumbnails
  cookies.rs          navegadores de onde o yt-dlp lê os cookies e escolha do perfil com login
  single_instance.rs  trava de instância única
  url.rs              validação de links
```

### Estendendo

- **Outro gerenciador de clipboard** (ex.: cliphist): implemente `HistorySource` em
  `src/history.rs`: devolver os itens de texto do histórico (id e texto), do mais antigo
  para o mais recente, excluir um item, apagar tudo e abrir um processo que escreva uma
  linha a cada mudança no clipboard. O filtro de links e a remoção de repetidos já são
  feitos por `fetch_links`, e a exclusão de todas as cópias de um link, por `delete_link`.
- **Cores**: o CSS em `src/ui.rs` usa só as cores nomeadas da libadwaita
  (`@accent_bg_color`, `@card_bg_color`, …); o tema vem do GTK do sistema.
