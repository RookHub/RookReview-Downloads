# O que vem junto e as licenças

Os textos completos estão na pasta `licencas`, ao lado deste arquivo.

| O quê | Licença |
|---|---|
| Python | PSF (`licencas/Python.txt`) |
| Qt 6 e PySide6 | LGPL 3 (`licencas/LGPL-3.0.txt` e `licencas/GPL-3.0.txt`, que ela cita) |
| FFmpeg, usado pelo Qt para os sons | LGPL 2.1 (`licencas/LGPL-2.1.txt`) |
| OpenSSL | Apache 2.0 (`licencas/Apache-2.0.txt`) |
| Arasan 26.1, com o acesso às tabelas Syzygy | MIT (`motor/LICENSE-arasan`, `motor/LICENSE-syzygy`) |
| RookRules | MIT (`rookrules/LICENSE`) |
| Fontes Inter e Space Grotesk | OFL 1.1 (`rookreview/dados/fontes`) |
| Nomes das aberturas, do Lichess | CC0 |
| certifi (certificados da Mozilla) | MPL 2.0 (`licencas/MPL-2.0.txt`) |
| Inicializador do PyInstaller | GPL 2, com exceção que permite programas com qualquer licença |
| Só no Linux: bibliotecas do Ubuntu 22.04, como GTK e GLib | As de cada uma, em `licencas/sistema` |

## Bibliotecas LGPL

O programa usa o Qt, o PySide6, o FFmpeg e as bibliotecas LGPL do sistema sem modificações e em arquivos separados. Você pode trocar cada uma por outra versão compatível:

- **Windows:** troque o arquivo na pasta `_internal`, dentro da pasta do programa.
- **Linux:** extraia com `./RookReview-*.AppImage --appimage-extract`, troque o arquivo em `squashfs-root/usr/rookreview/_internal` e abra pelo `squashfs-root/AppRun`.

Código-fonte:

- **Qt, PySide6 e FFmpeg do Qt:** <https://download.qt.io/official_releases/> e <https://code.qt.io>
- **Bibliotecas do Ubuntu:** <https://packages.ubuntu.com/source/jammy/>

## O que não vem junto

O Stockfish, usado só no Chess960, é GPL 3. Quem quiser instala à parte.
