Como o ChordAI está montado, em três níveis do C4: contexto, contêineres e componentes. O texto completo e a tabela de telas e arquivos estão em [docs/arquitetura.md](https://github.com/imxder/ChordAI/blob/master/docs/arquitetura.md), no app.

## 1. Contexto

Quem usa o app só fala com o app. O modelo é treinado antes, em outro repositório, e chega ao app como arquivo.

```mermaid
C4Context
    title ChordAI no contexto

    Person(pessoa, "Quem está aprendendo violão", "Toca perto do aparelho")
    System(app, "ChordAI", "Escuta o violão e diz qual acorde saiu. iPhone, Android, Windows e Mac")
    System(backend, "ChordAI-backend", "Treina, avalia e exporta os modelos")
    System_Ext(kaggle, "Kaggle", "Guitar Chords V3 e o dataset próprio")
    System_Ext(github, "GitHub Releases", "Guarda o APK, os .zip e os modelos")

    Rel(pessoa, app, "toca e olha o resultado")
    Rel(kaggle, backend, "dados de treino")
    Rel(backend, github, "publica os modelos")
    Rel(github, app, "os modelos entram no app; o app sai daqui")
```

O app não usa a internet. O modelo roda dentro do aparelho ([ADR 0001](https://github.com/imxder/ChordAI/blob/master/docs/adr/0001-inferencia-no-aparelho.md)), e o modo servidor saiu do app ([ADR 0003](https://github.com/imxder/ChordAI/blob/master/docs/adr/0003-sem-modo-servidor.md)).

## 2. Contêineres

```mermaid
C4Container
    title ChordAI: contêineres

    Person(pessoa, "Quem está aprendendo violão")

    Container_Boundary(aparelho, "No aparelho") {
        Container(appflutter, "App Flutter", "Dart", "Telas, estado, serviços de áudio e as regras da prática")
        Container(modelos, "Modelos TFLite", "assets/models", "v3 e v3_meu, com a chroma dentro do arquivo")
        Container(nativa, "Biblioteca do TFLite", "blobs/", "dll no Windows e dylib no Mac. O celular não usa")
        ContainerDb(prefs, "Preferências", "shared_preferences", "Acordes aprendidos, tema, modelo escolhido, músicas criadas")
    }

    Container_Boundary(treino, "No computador de desenvolvimento") {
        Container(pipeline, "Pipeline de IA", "Python, TensorFlow, librosa", "Dados, features, treino, avaliação e exportação")
    }

    System_Ext(github, "GitHub Releases", "model-v3, model-v3-meu e as versões do app")

    Rel(pessoa, appflutter, "usa")
    Rel(appflutter, modelos, "carrega e roda")
    Rel(appflutter, nativa, "no computador, roda o modelo por ela")
    Rel(appflutter, prefs, "lê e grava")
    Rel(pipeline, github, "publica os modelos")
    Rel(github, modelos, "os arquivos vêm daqui, conferidos pelo hash")
```

O `tool/conferir_modelos.py` compara o sha256 de cada `.tflite` com o `sha256.float32` do `model_info.json` da mesma pasta, e esse hash vem da release do modelo no backend. O CI roda isso em todo push.

## 3. Componentes do app

O reconhecimento fica separado das telas. As telas só conhecem a interface `ChordRecognizer`. Quem implementa é o `OnDeviceChordService`, e nos testes entram reconhecedores falsos no lugar dele.

```mermaid
C4Component
    title App Flutter: componentes

    Container_Boundary(appflutter, "App Flutter (lib/)") {
        Component(telas, "Telas e casca", "screens/ e widgets/", "AppShell, DesktopShell e as telas")
        Component(estado, "Estado do app", "state/app_state.dart", "ChangeNotifier global, salvo em shared_preferences")
        Component(iface, "ChordRecognizer", "services/chord_recognizer.dart", "A interface que as telas conhecem")
        Component(reco, "OnDeviceChordService", "services/", "Grava, guarda 1,5 s, roda o modelo a cada 0,5 s")
        Component(estab, "ChordStabilizer", "services/", "Só repassa o acorde que sai em 2 de 3 leituras")
        Component(afin, "TunerService e PitchSmoother", "services/", "YIN e ponteiro estável")
        Component(tocar, "PlayAlongEngine", "services/", "Acertou, errou ou não contou, com a tolerância")
        Component(regras, "Regras puras", "models/", "ChordRepeatGate, EchoGuard e dados")
        Component(sons, "AppSounds", "services/", "Clique, acorde aprendido e corda afinada")
    }

    ContainerDb(modelos, "Modelos TFLite", "assets/models")

    Rel(telas, estado, "escuta e muda")
    Rel(telas, iface, "pede as leituras")
    Rel(iface, reco, "implementado por")
    Rel(reco, estab, "passa as leituras")
    Rel(reco, modelos, "roda")
    Rel(telas, afin, "afinador")
    Rel(telas, tocar, "tocar junto")
    Rel(telas, regras, "treino do acorde")
    Rel(telas, sons, "toca os sons")
```

As camadas seguem uma regra: quem está embaixo não conhece quem está em cima. `models/` não importa ninguém do app, `services/` usa `models/`, e as telas juntam tudo. As poucas exceções estão listadas em [docs/arquitetura.md](https://github.com/imxder/ChordAI/blob/master/docs/arquitetura.md).

## O pipeline de IA

Do dado até o app:

```mermaid
flowchart LR
    D["Dados<br/>V3 (Kaggle) e dataset próprio"] --> S["Divisão<br/>treino, validação e teste"]
    S --> J["Janelas de 1,5 s<br/>22 050 Hz"]
    J --> A["Augmentation<br/>e classe _none"]
    A --> F["chroma_stft 8192<br/>12 × 65"]
    F --> R["CNN 1D<br/>GAP e BatchNorm"]
    R --> V["Avaliação e limiar<br/>na validação"]
    V --> E["export/build_tflite.py<br/>.tflite com a feature dentro"]
    E --> G["Release no GitHub<br/>model-v3 e model-v3-meu"]
    G --> P["App: assets/models/"]
```

Cada etapa, com o arquivo do backend, está em [Pipeline de IA](Pipeline-de-IA).

## Decisões de arquitetura

- [ADR 0001](https://github.com/imxder/ChordAI/blob/master/docs/adr/0001-inferencia-no-aparelho.md): o modelo roda no aparelho, não num servidor.
- [ADR 0002](https://github.com/imxder/ChordAI/blob/master/docs/adr/0002-dois-modelos-no-app.md): o app traz dois modelos, v3 (padrão) e v3_meu.
- [ADR 0003](https://github.com/imxder/ChordAI/blob/master/docs/adr/0003-sem-modo-servidor.md): sem modo servidor, e sem permissão de internet.
- O estado é um objeto global só (`appState`), porque o app é pequeno e o jeito mais curto de explicar é esse. O que seria feito num app maior está em [docs/arquitetura.md](https://github.com/imxder/ChordAI/blob/master/docs/arquitetura.md).
