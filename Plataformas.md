O ChordAI roda no iPhone, no Android, no Windows e no Mac, com o mesmo código em Flutter. As telas são as mesmas nas quatro, e muda a casca: o visual, a navegação e o nome de alguns botões. Tudo que verifica em que sistema o app está rodando fica num arquivo só, o [`lib/theme/platform_style.dart`](https://github.com/imxder/ChordAI/blob/master/lib/theme/platform_style.dart).

![ChordAI no Android e no Windows](https://raw.githubusercontent.com/imxder/ChordAI/master/docs/imagens/produto-android-windows.png)

| | iPhone | Android | Windows | Mac |
|---|---|---|---|---|
| Visual | liquid glass | Material | cara de Windows 11 | cara de macOS |
| Navegação | abas de baixo | abas de baixo | barra lateral | barra lateral |
| Configurações | "Ajustes" | "Configurações" | "Configurações" | "Ajustes" |
| Entrada de áudio | a do aparelho | a do aparelho | escolhida no app | escolhida no app |
| Modelo roda com | `tflite_flutter`, sem `blobs/` | `tflite_flutter`, sem `blobs/` | `tflite_flutter` e `libtensorflowlite_c-win.dll` de `blobs/` | `tflite_flutter` e a `.dylib` de `blobs/` |
| Instalação | pelo Mac, com cabo | APK | `.zip` | `.zip` |

Fonte: [docs/desktop.md](https://github.com/imxder/ChordAI/blob/master/docs/desktop.md) e [docs/arquitetura.md](https://github.com/imxder/ChordAI/blob/master/docs/arquitetura.md), no app.

## No celular

As abas de baixo são Início, Acordes, Reconhecer e Afinador. O guia do iniciante fica no Início, e as músicas abrem pelo card "Tocar músicas". A engrenagem no canto da tela inicial abre os Ajustes ou as Configurações.

No iPhone o visual é o liquid glass, o vidro do iOS, com o pacote `liquid_glass_widgets`. O Mac usa o mesmo vidro. O Android usa Material, sem vidro.

## No computador

Windows e Mac usam as mesmas telas com a casca de programa de computador (`isDesktop`). No lugar das abas fica uma barra lateral, com Início, Afinador, Aprender acordes, Reconhecer acorde, Guia do iniciante e Músicas. No pé dela ficam a Entrada de áudio e as Configurações (Ajustes no Mac). Abaixo de 1000 px de largura a barra recolhe e fica só com os ícones.

A janela abre com 1200 × 800 e o mínimo é 800 × 560. Onde ajuda, a tela usa duas colunas: a lista de acordes com o acorde aberto do lado, e a cifra com o painel do tocar junto. O mouse mostra realce no que dá para clicar, a barra de espaço começa e para a prática e o tocar junto, e o Esc volta uma tela.

No computador é comum trocar de microfone, então a entrada de áudio fica sempre à mão na barra. O app também avisa se o microfone foi bloqueado ou desconectado.

A pasta `blobs/` tem as bibliotecas do TensorFlow Lite para o Windows e para o Mac, com origem e hash em [`blobs/LEIAME.md`](https://github.com/imxder/ChordAI/blob/master/blobs/LEIAME.md). O celular não usa essa pasta.

### A cara do Windows 11

Fonte Segoe UI Variable, barra lateral no estilo do NavigationView, cantos de 8 nos cards e botões retangulares de 36 px. Nenhum pacote novo foi usado para isso. Ficaram de fora o fundo Mica e uma barra de título própria, porque os pacotes para isso são antigos ou pedem o Flutter 3.50, e o projeto está no 3.47.1.

### A cara do Mac

Barra de título integrada, com os três botões do Mac por cima do app, e barra lateral translúcida, como a do Finder. Isso saiu com umas 30 linhas de Swift, sem pacote novo. O app é universal, para Apple Silicon e Intel.

## O celular não mudou

O layout de computador não podia mexer no que já funcionava no celular. A conferência foi feita de três jeitos ([docs/desktop.md](https://github.com/imxder/ChordAI/blob/master/docs/desktop.md)). O `test/layout_sizes_test.dart` roda as telas nos tamanhos de celular e nas janelas do Windows. O `test/desktop_test.dart` confere a barra lateral no Windows e no Mac e a barra de abas no celular. E 18 telas no iPhone e 18 no Android, a partir da master e da branch do layout de computador, foram comparadas pixel a pixel: ficaram iguais.
