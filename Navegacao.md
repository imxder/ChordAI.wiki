Os diagramas saem do código: `lib/screens/app_shell.dart` no celular, `lib/widgets/desktop_shell.dart` no computador e os `Navigator.push` de cada tela. A tabela de telas e arquivos está em [docs/arquitetura.md](https://github.com/imxder/ChordAI/blob/master/docs/arquitetura.md).

## No celular (iPhone e Android)

Na primeira abertura o app mostra a apresentação e a pergunta "Seu violão está afinado?". Nas outras vezes abre direto na casca com as quatro abas.

```mermaid
flowchart TD
    Abre["Abrir o app"] -->|primeira vez| Onb["Apresentação"]
    Onb --> Afinado["Seu violão está afinado?"]
    Afinado -->|Afinar agora| Afinador
    Afinado -->|Já está afinado| Inicio
    Abre -->|nas outras vezes| Inicio

    subgraph Abas["Abas de baixo (AppShell)"]
        Inicio["Início"]
        Acordes["Acordes"]
        Reconhecer["Reconhecer"]
        Afinador["Afinador"]
    end

    Inicio -->|card Aprender acordes| Acordes
    Inicio -->|card Reconhecer acorde| Reconhecer
    Inicio -->|card Afinador| Afinador
    Inicio -->|card Tocar músicas| Musicas["Músicas"]
    Inicio -->|engrenagem| Ajustes["Ajustes ou Configurações"]
    Inicio -->|Guia do iniciante| Guia["Guia: lista e tópico"]
    Inicio -->|Seus acordes| Detalhe

    Acordes --> Detalhe["Acorde aberto"]
    Detalhe -->|Tocar e testar| Treino["Treino do acorde"]
    Treino -->|Ver meus acordes| Acordes

    Musicas -->|Nova música| Editor["Editor de música"]
    Musicas -->|uma música| Tocar["Tocar junto"]
    Musicas -->|Sequências de acordes| Seq["Sequências"]
    Tocar -->|lápis| Editor

    Afinador -->|Afinação| Escolher["Escolher afinação"]
    Afinador -->|Afinação personalizada| Pers["Afinação personalizada"]
    Afinador -->|Primeira vez?| Guia

    Ajustes -->|Afinação| Escolher
    Ajustes -->|Reconhecimento| Reco["Reconhecimento: modelo"]
    Ajustes -->|Privacidade| Priv["Privacidade"]
```

No diagrama, uma seta para "Reconhecer" ou "Afinador" nem sempre troca de aba. Dos cards do Início, só o "Aprender acordes" troca para a aba Acordes (`onOpenChords`). Os cards "Afinador" e "Reconhecer acorde", o "Tocar músicas" e o "Afinar agora" abrem a tela por cima, com `Navigator.push` (`home_screen.dart`, `app_shell.dart` e `tuning_check_screen.dart`). Para quem usa o app é a mesma tela, então o diagrama usa uma seta só.

## No computador (Windows e Mac)

No computador as mesmas telas ficam numa barra lateral (`DesktopShell`). Cada item da barra tem a própria pilha de telas: abrindo um acorde ou uma música, a barra continua do lado.

```mermaid
flowchart LR
    subgraph Barra["Barra lateral (DesktopShell)"]
        direction TB
        I["Início"]
        A["Afinador"]
        AC["Aprender acordes"]
        R["Reconhecer acorde"]
        G["Guia do iniciante"]
        M["Músicas"]
        E["Entrada de áudio"]
        C["Configurações ou Ajustes"]
    end

    AC --> Det["Acorde aberto, ao lado da lista"]
    Det --> Tr["Treino do acorde"]
    M --> Lista["Lista de músicas"]
    Lista --> TJ["Tocar junto, com o painel ao lado"]
    Lista --> Seq["Sequências"]
    C --> Reco["Reconhecimento: modelo e entrada de áudio"]
    C --> Priv["Privacidade"]
    E --> Dlg["Diálogo para escolher o microfone"]
```

Diferenças para o celular, na [página das plataformas](Plataformas): o guia, o afinador e o reconhecer viram itens da barra, e a Entrada de áudio fica sempre à mão no pé dela.
