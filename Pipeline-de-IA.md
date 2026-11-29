O pipeline de IA fica no repositório [ChordAI-backend](https://github.com/imxder/ChordAI-backend). Aqui está o resumo de cada etapa. O passo a passo completo está no [docs/como-funciona.md](https://github.com/imxder/ChordAI-backend/blob/main/docs/como-funciona.md) do backend.

O problema é descobrir, a partir de 1,5 s de áudio de violão, qual acorde está tocando, ou se não tem nenhum. O modelo é uma CNN 1D pequena, treinada neste projeto, e ela roda dentro do aparelho.

```mermaid
flowchart LR
    D["Dados<br/>V3 (Kaggle) e dataset próprio"] --> S["Divisão<br/>treino, validação e teste"]
    S --> J["Janelas de 1,5 s<br/>22 050 Hz"]
    J --> A["Augmentation<br/>e classe _none"]
    A --> F["chroma_stft 8192<br/>12 × 65"]
    F --> R["CNN 1D<br/>GAP e BatchNorm"]
    R --> V["Avaliação e limiar<br/>na validação"]
    V --> E["export/build_tflite.py"]
    E --> G["Release no GitHub"]
    G --> P["App: assets/models/"]
```

## As etapas

1. Dados: duas fontes, em pastas separadas, e um CSV com uma linha por áudio (`baixar_dataset.py`, `scripts/montar_sources.py`, `data/sources.csv`).
2. Divisão: treino, validação e teste por arquivo. O Test do V3 já vem separado, com pessoas e violões que não estão no treino (`scripts/dividir_treino.py`, `pipeline.py`).
3. Janelas: cada áudio vira janelas de 1,5 s, com salto de 0,75 s e no máximo 8 por arquivo (`pipeline.py`).
4. Augmentation: no treino, cada janela de acorde ganha 2 versões, com ruído, ganho, passa-banda e deslocamento (`experiments/augment.py`).
5. Classe `_none`: a rede aprende "nenhum acorde" com ruído, percussão e acorde em volume baixo, gerados por código (`pipeline.py`).
6. Chroma: cada janela vira uma matriz de 12 notas por 65 quadros, com chroma_stft de n_fft 8192 (`pipeline.py`).
7. Treino: CNN 1D com BatchNorm e GlobalAveragePooling, com parada antecipada pela validação (`pipeline.py`, `train_model.py`).
8. Limiar: o de maior cobertura com no máximo 5% de falso aceite e acurácia mínima de 98% nos aceitos, medido na validação (`pipeline.py`, `experiments/threshold.py`).
9. Exportação: junta chroma, scaler e CNN num grafo só e converte para TFLite (`export/build_tflite.py`).
10. Release: cada modelo exportado fica numa GitHub Release, [`model-v3`](https://github.com/imxder/ChordAI-backend/releases/tag/model-v3) ou [`model-v3-meu`](https://github.com/imxder/ChordAI-backend/releases/tag/model-v3-meu).

Fonte: a tabela de passos do `docs/como-funciona.md` do backend.

## Por que cada escolha

A janela de 1,5 s é o tamanho do trecho que o app guarda e manda para o modelo: 33 075 amostras a 22 050 Hz (`input_samples` do `model_info.json`).

O MFCC foi trocado pela chroma. A chroma mostra quanto de cada uma das 12 notas há na janela, que é o que distingue um acorde de outro. Foi a mudança que mais fez diferença: +7,75 ± 0,78 pontos (`experiments/results/comparativo.md`, "Efeitos isolados").

A CNN é pequena. O GAP com BatchNorm custou uns 0,6 ponto e deixou a rede 5,5 vezes menor, de 259 mil para 47 mil parâmetros (README do backend, seção 5).

A chroma vai dentro do `.tflite`: o app manda o áudio bruto e recebe as probabilidades, sem calcular chroma, FFT nem MFCC em Dart. O motivo está no [ADR 0001](https://github.com/imxder/ChordAI/blob/master/docs/adr/0001-inferencia-no-aparelho.md).

## Os dois modelos do app

| | v3 (padrão) | v3_meu |
|---|---|---|
| Acordes | Am, Bb, Bdim, C, Dm, Em, F e G | os 8 e o A |
| Dados de treino | Training do V3 e 42 gravações antigas próprias | Training do V3 e o dataset próprio |
| Limiar | 0,50 | 0,55 |
| Seed | 44 (experimento C1) | 43 (experimento F9) |

Fonte: `model_info.json` de cada release e [README do backend](https://github.com/imxder/ChordAI-backend#2-os-modelos-do-app). Por que são dois, e por que o padrão é o v3, está no [ADR 0002](https://github.com/imxder/ChordAI/blob/master/docs/adr/0002-dois-modelos-no-app.md). Os dois estão congelados: não foram retreinados nem recalibrados depois da exportação.

## Validação e métricas

Cada número é de um teste diferente. Estão aqui os cinco, inclusive os que dão números mais altos:

| Teste | O que é | Janelas | v3 | v3_meu |
|---|---|---:|---:|---:|
| Test do V3 | 10 pessoas e violões que não aparecem no treino | 1508 | 87,4% | 85,7% |
| Sorteado da pasta antiga | 20% dos arquivos da pasta `dataset/`, sorteados | 1545 | 95,3% | não se aplica |
| `take02` | o `take02` próprio de cada acorde, da mesma sessão do treino | 256 | 98,0% | 100,0% |
| Falso aceite, sem acorde gravado | takes próprios de cordas abafadas e afinando (quanto menor, melhor) | 48 | 81,2% | 22,9% |
| Falso aceite, sem acorde sintético | ruído, percussão e acorde em volume baixo | 260 | 1,9% | 1,5% |

Fonte: [README do backend](https://github.com/imxder/ChordAI-backend#resultados), seção "Resultados", que aponta o `metrics.json` de cada modelo, e [`experiments/results_duas_fontes/comparativo.md`](https://github.com/imxder/ChordAI-backend/blob/main/experiments/results_duas_fontes/comparativo.md). O acerto é sem limiar e só nos 8 acordes do v3.

O Test do V3 é o teste que mais se parece com um usuário novo, porque as pessoas e os violões dele não aparecem no treino. É onde o v3 ganha, e por isso ele é o padrão.

O sorteado e o `take02` dão números mais altos porque têm as mesmas pessoas ou a mesma sessão do treino: o modelo já conhece o violão e o jeito de tocar. Eles servem para comparar os modelos entre si. O sorteado nem se aplica ao v3_meu, que treinou com o Training inteiro.

O teste de sem acorde gravado é pequeno: são 48 janelas, da mesma sessão do resto do dataset próprio. É onde o v3_meu ganha, mas um teste desse tamanho não sustenta conclusão forte. As limitações estão no ADR 0002.

A seed foi escolhida pela validação, nunca pelo teste: as seeds 42, 43 e 44 foram treinadas e ficou a de maior acurácia na validação (`choose_seed`, em `export/build_tflite.py`). O treino é determinístico por seed, então rodar de novo dá os mesmos pesos e as mesmas métricas.

O `.tflite` dá o mesmo resultado que o librosa. A exportação confere a equivalência em 200 janelas: erro máximo de 1,07e-6 na feature, 7,7e-7 nas probabilidades e `class_agreement` 1,0 (`export/export_report.json`, campo `equivalence`).

A explicação de cada teste, com o caminho do `metrics.json`, está no [README do backend](https://github.com/imxder/ChordAI-backend#resultados).

## Os dados e a ética

O Guitar Chords V3, do Kaggle, é da Fabiana Vinci, com licença CC BY-SA 4.0. Com autorização da autora, dada por escrito [num comentário do dataset](https://www.kaggle.com/datasets/fabianavinci/guitar-chords-v3/discussion/757671#3552939), o dataset é usado para treinar, avaliar e distribuir os pesos no app gratuito, com crédito e link.

O dataset próprio é o [ChordAI Guitar Chords](https://www.kaggle.com/datasets/imxder/chordai-guitar-chords-v1), também CC BY-SA 4.0: um violão gravado no iPhone 11 (sessão `s1`) e uma Tagima TW-61 estilo Jazzmaster (sessão `g1`). A gravação está descrita em [docs/roteiro-gravacao.md](https://github.com/imxder/ChordAI-backend/blob/main/docs/roteiro-gravacao.md).

O app não grava nem envia o áudio. A janela de 1,5 s existe só na memória, enquanto o modelo analisa, e o app não tem permissão de internet. A política está em [PRIVACY.md](https://github.com/imxder/ChordAI/blob/master/PRIVACY.md).

O código é MIT, mas a licença MIT não vale para os áudios, que continuam CC BY-SA 4.0.

## Limitações

A sessão `s3`, o teste do violão em outras condições, não foi gravada. Os `take02` são da mesma sessão do treino, então o número deles sai otimista.

O tempo de cada leitura no celular ainda não foi medido. No computador de desenvolvimento, com 1 thread, o `.tflite` leva 9,02 ms por janela no v3 e 8,78 ms no v3_meu (`export_report.json` das releases `model-v3` e `model-v3-meu` do backend).

O tocar junto decide em janelas de 1,5 s, então acorde que dura menos de 1 s não conta.
