Os requisitos são os da RFC do projeto (o PDF de 07/06/2025), com a mesma numeração: RF01 a RF16 e RNF01 a RNF06. Para cada um aparecem o estado no app final e onde está no código. Onde a RFC previa uma coisa e o app faz de outro jeito, ou não faz, está escrito, com o motivo.

Os estados são atendido, parcial, mudou (o app resolve de outro jeito), fora desta versão e não medido.

## Requisitos funcionais

| Req. | O que a RFC pede | Estado | Onde |
|---|---|---|---|
| RF01 | Selecionar a fonte de entrada de áudio (microfone ou interface externa) | Atendido no Windows e no Mac. No celular o app usa o microfone que o sistema entrega | `lib/services/audio_input.dart`, `lib/widgets/audio_input_section.dart`, `lib/screens/recognition_settings_screen.dart`. Teste: `test/entrada_audio_test.dart` |
| RF02 | Capturar e enviar chunks de áudio para o backend em tempo real | Mudou. O app captura o áudio, mas não manda nada para o backend | `lib/services/on_device_chord_service.dart` (captura), `lib/services/latest_samples_buffer.dart` (guarda os últimos 1,5 s) |
| RF03 | O backend reconhece o acorde | Mudou. O modelo é treinado no backend e roda no aparelho, em TFLite | `lib/services/on_device_chord_service.dart`, `assets/models/`. O backend treina e exporta ([Pipeline de IA](Pipeline-de-IA)) |
| RF04 | Carregar uma partitura com uma sequência de acordes | Atendido, sem importar arquivo. O app traz músicas prontas (cifras só com os acordes) e sequências, e dá para montar uma música própria em "Minhas músicas", que fica só no aparelho | `assets/lyrics/` e `assets/scores/`, `lib/screens/song_editor_screen.dart`, `lib/models/user_song.dart`, `lib/services/user_song_store.dart`. Teste: `test/minhas_musicas_test.dart` |
| RF05 | Exibir a partitura de forma interativa, rolando e destacando o acorde atual | Atendido no tocar junto | `lib/screens/lyric_player_screen.dart` (`_scrollToCurrentLine`), `lib/widgets/cifra_line.dart` (acorde e linha destacados) |
| RF06 | Configurar o BPM do metrônomo | Atendido, de 40 a 160, de 1 em 1, e o BPM de cada música fica salvo | `lib/screens/lyric_player_screen.dart` (`playAlongMinBpm`, `playAlongMaxBpm`), `lib/state/app_state.dart` (`songBpm`). Testes: `test/tocar_junto_tela_test.dart`, `test/musicas_test.dart` |
| RF07 | Metrônomo com feedback sonoro e visual da batida | Atendido. Nas Sequências, o metrônomo tem o clique (mais forte no tempo 1) e a batida piscando na tela. No tocar junto o clique toca igual e a seta da batida anda na cifra. Dá para desligar o som | `lib/widgets/metronome.dart`, `lib/screens/practice_session_screen.dart`, `lib/screens/lyric_player_screen.dart`, `lib/services/app_sounds.dart`. Testes: `test/sons_test.dart`, `test/musicas_test.dart` |
| RF08 | Sincronizar o reconhecimento do acorde com o metrônomo e a partitura | Atendido, com uma limitação: o modelo decide em janelas de 1,5 s, então acorde que dura menos de 1 s não conta. A tolerância de tempo (1000 ms de atraso e 300 ms de adiantamento) é uma escolha de projeto, ainda sem medida | `lib/services/play_along_engine.dart`. Testes: `test/tocar_junto_test.dart` (simulações com reconhecedor falso), `test/tocar_junto_tela_test.dart` |
| RF09 | Mostrar no braço do violão a digitação correta do acorde esperado | Atendido. No acorde, no treino e no painel do tocar junto (esse dá para desligar) | `lib/widgets/guitar_neck.dart`, `lib/screens/chord_detail_screen.dart`, `lib/screens/chord_practice_screen.dart` |
| RF10 | Feedback visual (verde e vermelho) no braço e na partitura | Atendido em partes. No treino do acorde o braço fica verde ou vermelho. No tocar junto a cifra marca cada acorde (verde se acertou, vermelho e riscado se errou), mas o braço do painel fica neutro | `lib/widgets/guitar_neck.dart` (`ChordMatchState`), `lib/widgets/cifra_line.dart`. Teste: `acorde certo fica verde e errado fica riscado na cifra`, em `test/tocar_junto_tela_test.dart` |
| RF11 | Iniciar, pausar e parar a sessão de prática | Parcial. Tem "Começar" e "Parar", no treino e no tocar junto. Não tem botão de pausa. O tocar junto pausa sozinho quando o app vai para o segundo plano e continua de onde parou quando volta | `lib/screens/lyric_player_screen.dart` (`_stop`, `_pausedInBackground`). Teste: `tocar junto pausa escondido e continua quando o app volta`, em `test/segundo_plano_test.dart` |
| RF12 | Dar XP pela precisão e pelo cumprimento de metas | Fora desta versão | não existe no código |
| RF13 | Mostrar o nível e o XP acumulado | Fora desta versão | não existe no código |
| RF14 | Desafios diários com objetivos e recompensas | Fora desta versão | não existe no código |
| RF15 | Notificar conquistas e mostrar emblemas | Fora desta versão | não existe no código |
| RF16 | Moeda virtual para desbloquear itens | Fora desta versão | não existe no código |

### RF02 e RF03 mudaram

A RFC previa o app mandando o áudio para o backend. Hoje o modelo roda dentro do aparelho, e o app não pede permissão de internet. Os motivos estão no [ADR 0001](https://github.com/imxder/ChordAI/blob/master/docs/adr/0001-inferencia-no-aparelho.md), sobre a inferência no aparelho, e no [ADR 0003](https://github.com/imxder/ChordAI/blob/master/docs/adr/0003-sem-modo-servidor.md), sobre a saída do modo servidor. O backend continua existindo, para treinar e exportar o modelo.

### RF12 a RF16 e RNF06 ficaram de fora

A gamificação (XP, nível, desafios, conquistas e moeda) saiu do escopo no começo do semestre, para o projeto caber no prazo. Ela não está no app.

A tela inicial mostra os acordes já acertados 3 vezes seguidas no treino. Isso não conta XP nem nível. Um teste confere que o app não mostra XP, nível, moedas, conquistas, desafios nem loja (`não sobrou nada da gamificação`, em `test/widget_test.dart`).

## Requisitos não funcionais

| Req. | O que a RFC pede | Estado | Evidência |
|---|---|---|---|
| RNF01 | Compatível com Windows, Android e iOS | Atendido, e também no Mac | pastas `android/`, `ios/`, `windows/` e `macos/`. Testado no iPhone 11, num Android, no Windows e no Mac. Veja [Plataformas](Plataformas) |
| RNF02 | Latência total entre tocar e o feedback minimizada (ex.: menos de 300 ms) | Não medido | Ainda não foi medido, nem a demora até a tela nem o tempo de cada leitura no celular. O app só mostra o acorde depois de leituras iguais seguidas, então não há expectativa de que a meta da RFC seja atendida. O método de medir está na seção 7 do [docs/como-funciona.md](https://github.com/imxder/ChordAI/blob/master/docs/como-funciona.md) |
| RNF03 | Precisão acima de 85% nos acordes de treinamento | Atendido no teste independente, por pouco no v3_meu | v3: 87,4% e v3_meu: 85,7% no Test do V3. Os outros testes estão na tabela abaixo e na página [Pipeline de IA](Pipeline-de-IA) |
| RNF04 | Interface intuitiva, responsiva e performática | Parcial | veja abaixo |
| RNF05 | Lidar com variações de timbre e de técnicas de toque | Parcial | veja abaixo |
| RNF06 | A gamificação não pode deixar o app lento nem aumentar a latência | Fora desta versão | não tem gamificação |

### RNF03: os números, com o teste de cada um

Cada acerto abaixo é sem limiar e só nos 8 acordes do v3. O teste independente é o Test do V3.

| Teste | v3 | v3_meu |
|---|---:|---:|
| Test do V3: 1508 janelas de 10 pessoas e violões que não aparecem no treino | 87,4% | 85,7% |
| Sorteado da pasta antiga: as mesmas pessoas do treino | 95,3% | não se aplica |
| `take02`: takes próprios, da mesma sessão do treino | 98,0% | 100,0% |
| Falso aceite com sem acorde gravado: 48 janelas (quanto menor, melhor) | 81,2% | 22,9% |
| Falso aceite com sem acorde sintético: 260 janelas | 1,9% | 1,5% |

Fonte: [README do backend](https://github.com/imxder/ChordAI-backend#resultados). A RFC pede mais de 85% nos acordes de treinamento. A comparação é feita com o Test do V3, que é o teste que mais se parece com alguém novo usando o app, e nele os dois modelos passam, o v3_meu por menos de 1 ponto. O sorteado e o `take02` dão números mais altos porque têm as mesmas pessoas ou a mesma sessão do treino. O falso aceite de 81,2% do v3 com sem acorde gravado é alto, e esse teste é pequeno.

### RNF04: o que existe e o que falta

As telas rodam nos quatro tamanhos de celular e nas janelas do Windows (1200 × 800 e a mínima, 800 × 560) em `test/layout_sizes_test.dart`. No computador, a barra lateral recolhe abaixo de 1000 px.

O app tem uma apresentação na primeira abertura e o guia do iniciante, com 12 tópicos. Não há teste de usabilidade com outras pessoas registrado no repositório. Também não foi medido o desempenho (quadros por segundo) em nenhum aparelho.

O teste foi feito em poucos aparelhos: iPhone 11, um Android (o APK da v0.2.x), um Windows e um Mac. O roteiro do que foi conferido no Android está em [docs/roteiro_teste_android.md](https://github.com/imxder/ChordAI/blob/master/docs/roteiro_teste_android.md).

### RNF05: o que existe e o que falta

O modelo treinou com o Guitar Chords V3 (várias pessoas e violões, do Kaggle) e com gravações próprias: um violão gravado no iPhone 11 e uma Tagima estilo Jazzmaster. No treino, cada janela ganha versões com ruído, ganho, passa-banda e deslocamento (`experiments/augment.py`, no backend). O Test do V3 tem 10 pessoas e violões que não aparecem no treino, e é onde dá 87,4% e 85,7%.

Falta avaliar técnicas de toque separadamente (dedilhado, batidas diferentes), e o violão próprio não foi gravado em outras condições: a sessão `s3` não existe.

## Considerações de segurança da RFC

A RFC falava em proteger a API e usar HTTPS. Isso mudou: o app não usa internet, então não tem API para proteger nem HTTPS para configurar. O som do microfone é analisado no aparelho e não sai dele, e o app de release só pede o microfone. A API Flask do backend ficou só como ferramenta de experimento e só atende o próprio computador. Os detalhes estão em [docs/seguranca.md](https://github.com/imxder/ChordAI/blob/master/docs/seguranca.md) e no [ADR 0003](https://github.com/imxder/ChordAI/blob/master/docs/adr/0003-sem-modo-servidor.md).
