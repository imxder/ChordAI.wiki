Como instalar o app, rodar em desenvolvimento, treinar e exportar o modelo, e como funcionam o CI/CD e a release.

## Instalar o app

Para só usar o app, a página [Baixar](Baixar) tem os arquivos e o passo a passo de cada plataforma.

## Rodar em desenvolvimento

Precisa do Flutter 3.47 (Dart 3.13) e, para o iOS, do Xcode com CocoaPods.

```bash
git clone https://github.com/imxder/ChordAI.git
cd ChordAI
flutter pub get
flutter run
```

Para instalar no iPhone em modo release, com o iPhone no cabo ou na mesma rede:

```bash
flutter run --release -d <id-do-iphone>
```

O `flutter devices` mostra o id. **Não use o `flutter install`**: ele desinstala o app antes de instalar de novo, e isso apaga os acordes aprendidos, as preferências e as músicas. No Mac e no Windows, uso `flutter run --release -d macos` e `flutter run --release -d windows`.

Os testes e a análise são `flutter analyze` e `flutter test`. A explicação do teste de equivalência do modelo, que roda no aparelho, está no [README do app](https://github.com/imxder/ChordAI#testes).

## Treinar e exportar o modelo

Tudo isso fica no [ChordAI-backend](https://github.com/imxder/ChordAI-backend). Precisa de Python 3.11 ou mais novo. Os resultados saíram com Python 3.12.10, librosa 1.0.0 e TensorFlow 2.21.0. A instalação usa o `requirements.lock.txt`, e não o `requirements.txt`, porque a exportação replica detalhes do librosa que mudam entre versões.

```bash
git clone https://github.com/imxder/ChordAI-backend.git
cd ChordAI-backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.lock.txt

python baixar_dataset.py              # Guitar Chords V3
python baixar_dataset.py --proprio    # o dataset próprio
python baixar_dataset.py --antigo     # a pasta antiga (do Google Drive)
python -m scripts.montar_sources      # monta o data/sources.csv
```

Para treinar e exportar o v3:

```bash
python -m experiments.run_seeds --only aug2_chroma_stft8192_scalerfeat_gapbn_none
python -m experiments.threshold --feature aug2_chroma_stft8192
python export/build_tflite.py
```

Para treinar e exportar o v3_meu:

```bash
python -m scripts.comparar_modelos --modelos F9 --feature chroma_stft8192 --aug 2
python export/build_tflite.py --duas-fontes F9_stft8192_aug2
```

O `build_tflite.py` sempre grava em `export/`, então exportar um modelo apaga o outro de lá. Por isso cada modelo exportado fica guardado numa GitHub Release (`model-v3` e `model-v3-meu`). Os modelos estão congelados.

Fonte: [README do backend](https://github.com/imxder/ChordAI-backend#4-como-reproduzir).

## CI/CD

Tudo roda no GitHub Actions.

O CI do app (`.github/workflows/ci.yml`) roda em todo push e pull request, em três jobs. O `testes` confere a formatação, roda o `flutter analyze` e o `flutter test`, confere o hash dos modelos (`tool/conferir_modelos.py`) e manda a cobertura para o SonarCloud. O `apk` compila o APK de release. O `macos` compila o app do Mac e confere o `.app`.

O CI do backend (`.github/workflows/ci.yml`) roda os testes com o Python 3.12.10 e o `requirements.lock.txt`, e manda a cobertura para o SonarCloud. O teste da exportação TFLite tem um passo só dele.

A release do app (`.github/workflows/release.yml`) sai quando uma tag `v*` é criada. Três jobs rodam nas máquinas do GitHub e põem os arquivos na mesma Release, com nome fixo. Por isso o link `releases/latest/download/` sempre baixa a versão mais nova.

| Job | Máquina | Arquivo |
|---|---|---|
| `apk` | Linux | `ChordAI.apk`, assinado com a chave do projeto |
| `windows` | Windows | `ChordAI-windows.zip` |
| `macos` | Mac | `ChordAI-macos.zip`, universal e com assinatura ad-hoc |

O que cada job faz, em ordem:

1. Antes de publicar, ele confere o hash dos modelos. Se não forem os das releases do backend, o job para.
2. O APK é assinado com uma keystore que fica nos secrets do GitHub, em base64. Ela vira arquivo só durante o build e nunca entra no repositório. Se faltar algum secret, o job para, para não publicar um APK assinado com a chave de debug. Depois do build, ele confere que o certificado não é o de debug.
3. Os jobs do Windows e do Mac esperam o do APK, porque é ele que cria a Release.
4. Tag com sufixo (como `v1.0.0-rc1`) ou abaixo da v1 vira pré-lançamento e não vira a "latest". Da v1.0.0 em diante é release normal.
5. As notas saem sozinhas, com os commits desde a tag anterior. Para usar um texto próprio, a release é editada depois com `gh release edit --notes-file`.

Para criar uma versão: `git tag -a v1.0.0 -m "ChordAI 1.0.0"` e `git push origin v1.0.0`. Antes da v1.0.0 o caminho todo foi ensaiado com a tag `v1.0.0-rc1`, e a release foi apagada depois.

No backend a release `v1.0.0` é manual: uma tag e uma Release curta, que aponta para o app e para as releases dos modelos.

Fonte: `.github/workflows/ci.yml` e `.github/workflows/release.yml`, no app.
