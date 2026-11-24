O ChordAI roda no Android, no Windows e no Mac, e no iPhone eu instalo pelo Mac. Ele não está em nenhuma loja de apps: o arquivo é baixado direto daqui.

| Plataforma | Arquivo |
|---|---|
| Android | [ChordAI.apk](https://github.com/imxder/ChordAI/releases/latest/download/ChordAI.apk) |
| Windows | [ChordAI-windows.zip](https://github.com/imxder/ChordAI/releases/latest/download/ChordAI-windows.zip) |
| Mac | [ChordAI-macos.zip](https://github.com/imxder/ChordAI/releases/latest/download/ChordAI-macos.zip) |
| iPhone | sem arquivo, veja [mais embaixo](#iphone) |

Versão: [![versão](https://img.shields.io/github/v/release/imxder/ChordAI?label=vers%C3%A3o)](https://github.com/imxder/ChordAI/releases/latest)

Os links sempre baixam a versão mais recente. O que mudou em cada uma está nas [notas da release](https://github.com/imxder/ChordAI/releases/latest). Versões mínimas: Android 7.0, macOS 12 e iOS 15.

## Android

Como o app não vem da Play Store, o Android pede uma confirmação a mais. É normal.

1. Toque no link do `ChordAI.apk`. O navegador baixa o arquivo.
2. Quando terminar, toque na notificação do download (ou abra o arquivo na pasta Downloads).
3. Se aparecer "Por segurança, seu telefone não tem permissão para instalar apps desconhecidos desta fonte", toque em "Configurações", ligue "Permitir desta fonte" e volte.
4. Toque em "Instalar".
5. Se o Play Protect avisar que não conhece o app, toque em "Mais detalhes" e depois em "Instalar mesmo assim". Ele avisa porque o app não passou pela Play Store, não porque achou algum problema.

Os nomes das opções mudam um pouco de uma marca de celular pra outra. Se não achar, procure por "Instalar apps desconhecidos" nas configurações do celular e libere o navegador que você usou pra baixar. Depois de instalar, dá pra desligar de novo essa permissão. O app continua funcionando.

## Windows

1. Baixe o `ChordAI-windows.zip` e extraia a pasta `ChordAI`.
2. Abra o `chordai.exe`, que está dentro dela.
3. Como o app não é assinado, o SmartScreen avisa. A janela diz "O Windows protegeu o computador" e "O Microsoft defender SmartScreen impediu que um aplicativo não reconhecido fosse iniciado".
4. Clique em "Mais informações". Aparecem o aplicativo (`chordai.exe`) e o fornecedor ("Fornecedor desconhecido").
5. Clique em "Executar assim mesmo".

O Windows não pede permissão de microfone por app. Ele depende da opção do sistema pros apps da área de trabalho.

## Mac

1. Baixe o `ChordAI-macos.zip` e arraste o `ChordAI.app` pra pasta Aplicativos. O app é universal e roda em Mac com Apple Silicon e com Intel.
2. Na primeira vez, o Gatekeeper não deixa abrir. Eu só assino o app de forma ad-hoc, sem conta paga da Apple, então ele avisa que não consegue verificar o app.
3. Meu Mac está em inglês, e os nomes abaixo são os que aparecem na tela dele. A janela diz *"ChordAI" Not Opened* e *Apple could not verify "ChordAI" is free of malware that may harm your Mac or compromise your privacy*. Clique em "Done".
4. Abra Ajustes do Sistema, depois Privacidade e Segurança (*Privacy & Security*), e role até *Security*.
5. Ao lado de *"ChordAI" was blocked to protect your Mac*, clique em "Open Anyway".
6. Na janela *Open "ChordAI"?*, clique de novo em "Open Anyway".

## iPhone

Não tem pacote pra baixar. Eu instalo pelo Mac, com o iPhone no cabo, em modo release: `flutter run --release -d <id-do-iphone>`. O passo a passo está no [README do app](https://github.com/imxder/ChordAI#como-rodar). **Não use o `flutter install`**, porque ele desinstala o app antes e apaga os acordes aprendidos.

## Primeiro uso

Na primeira vez que você abrir uma tela que escuta o violão (o afinador, por exemplo), o app pede acesso ao microfone. Sem isso ele não consegue ouvir o que você toca.

O reconhecimento roda dentro do aparelho. Funciona sem internet, e o som não é gravado nem enviado pra lugar nenhum.

## Privacidade

O app não tem conta, anúncio nem analytics, e não me manda nada. Tudo que ele guarda fica no seu aparelho. Os detalhes estão na [política de privacidade](https://github.com/imxder/ChordAI/blob/master/PRIVACY.md).
