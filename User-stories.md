Estas user stories foram escritas a partir do app final e não saíram da RFC, que não tem user stories. Há uma por fluxo (afinar, aprender um acorde, reconhecer e tocar uma música), cada uma com critérios de aceite e o teste que cobre cada critério, quando existe. Onde não existe teste automático, está escrito, e a conferência é à mão.

Os fluxos passo a passo estão em [Fluxos de uso](Fluxos-de-uso), e os requisitos em [Requisitos](Requisitos). Os testes ficam em [`test/`](https://github.com/imxder/ChordAI/tree/master/test), no app, e o nome de cada teste vem copiado do arquivo.

## História 1: afinar o violão

> Como iniciante, quero saber se cada corda do violão está afinada, para não tocar desafinado.

1. O afinador abre no modo "Reconhecer a corda sozinho". Teste: `afinador abre no Auto`, em `afinador_tela_test.dart`.
2. Tocar na casinha de uma corda escolhe a corda e desliga o modo automático. Teste: `tocar na casinha escolhe a corda e desliga o Auto`, em `afinador_tela_test.dart`.
3. O ponteiro fica estável: uma leitura isolada não mexe nele. Testes: `leitura isolada com confiança baixa é descartada` e `outlier isolado é ignorado`, em `pitch_smoother_test.dart`.
4. O harmônico no fim da nota não troca de corda. Teste: `harmônico no fim da nota não troca de corda`, em `pitch_smoother_test.dart`.
5. A corda só fica "Afinada" dentro de 3 cents, e só sai quando passa de 6. Teste: `entra em afinado só dentro de 3 cents e sai só acima de 6`, em `pitch_smoother_test.dart`.
6. Quando a corda afina, o app vibra e toca um som, uma vez só. Testes: `vibra uma vez quando a corda fica afinada`, em `afinador_tela_test.dart`, e `toca uma vez por entrada na afinação`, em `sons_test.dart`. A vibração no iPhone com o microfone ligado ainda não foi conferida à mão.
7. O microfone desliga quando sai do afinador. Testes: `o afinador desliga o microfone quando sai da tela`, em `abas_test.dart`, e `afinador desliga escondido e liga sozinho quando o app volta`, em `segundo_plano_test.dart`.
8. "Primeira vez?" abre o guia com o desenho das cordas. Teste: `Primeira vez? abre o guia com o desenho das cordas`, em `afinador_tela_test.dart`.
9. Na primeira abertura, o app pergunta "Seu violão está afinado?", com "Afinar agora" e "Já está afinado". Sem teste automático: a conferência é à mão, pelo [roteiro de teste no Android](https://github.com/imxder/ChordAI/blob/master/docs/roteiro_teste_android.md).

Código: `lib/screens/tuner_screen.dart`, `lib/services/tuner_service.dart`, `lib/services/pitch_smoother.dart`.

## História 2: aprender um acorde

> Como iniciante, quero treinar um acorde e saber quando ele foi aprendido, para seguir para o próximo.

1. Cada acerto precisa de uma batida nova: o acorde soando sem parar conta uma vez só. Teste: `o mesmo acorde soando sem parar conta 1`, em `chord_repeat_gate_test.dart`.
2. Com silêncio entre as batidas, três batidas contam 3. Teste: `Em, silêncio, Em, silêncio, Em conta 3`, em `chord_repeat_gate_test.dart`.
3. Silêncio e "não reconheci" não contam como acerto. Teste: `silêncio e não reconheci não contam como acerto`, em `chord_repeat_gate_test.dart`.
4. Tocar outro acorde zera a contagem. Teste: `um acorde errado zera a contagem`, em `chord_repeat_gate_test.dart`.
5. Com 3 acertos seguidos, o acorde fica aprendido. Teste: `três acertos seguidos marcam o acorde como aprendido`, em `chord_repeat_gate_test.dart`.
6. O app só repassa um acorde quando ele sai em 2 das últimas 3 leituras. Teste: `sem 2 de 3 concordando, não emite nada`, em `chord_stabilizer_test.dart`.
7. Quando o acorde fica aprendido, toca um som uma vez só. Teste: `acorde aprendido toca uma vez só`, em `sons_test.dart`.
8. O app ignora as leituras logo depois do som, para ele não virar leitura. Teste: `ignora as leituras logo depois do som de aprendido`, em `sons_test.dart`.
9. O botão "Ver meus acordes" volta para a aba Acordes. Teste: `Ver meus acordes volta pra aba Acordes`, em `sons_test.dart`.
10. Um acorde que já estava aprendido continua com "Começar". Teste: `acorde que já estava aprendido continua com Começar`, em `sons_test.dart`.
11. O braço do violão fica verde no acerto e vermelho no erro, e a tela diz "Ouvi X. Tente de novo". Sem teste automático: a conferência é à mão.
12. O acorde aprendido aparece na tela inicial, em "Seus acordes". Teste: `acorde do mapa do início abre o acorde e mostra os aprendidos`, em `widget_test.dart`.

Código: `lib/screens/chord_practice_screen.dart`, `lib/models/chord_repeat_gate.dart`, `lib/models/echo_guard.dart`, `lib/services/chord_stabilizer.dart`.

## História 3: reconhecer um acorde

> Como iniciante, quero tocar um acorde e ver qual acorde o app ouviu, para saber se saiu certo.

Essa é a função principal do app.

1. O app mostra o acorde que ouviu, com o desenho e a confiança. Sem teste automático da tela: a conferência é à mão.
2. Um acorde só aparece com 2 leituras iguais entre as 3 últimas, e no máximo uma vez a cada 1,5 s. Testes: `sem 2 de 3 concordando, não emite nada` e `depois de emitir, espera 1.5s antes de emitir de novo`, em `chord_stabilizer_test.dart`.
3. Quando o modelo não tem confiança, o app diz "Não reconheci o acorde" em vez de chutar. Sem teste automático da tela. O comportamento do treino com "não reconheci" é testado em `chord_repeat_gate_test.dart`.
4. O modelo, dentro do aparelho, dá as mesmas probabilidades que o backend gravou. Teste: `integration_test/chord_model_equivalence_test.dart`, que precisa de um aparelho.
5. O microfone só liga na aba que está aparecendo. Teste: `o microfone só liga na aba que está aparecendo`, em `abas_test.dart`.
6. O reconhecimento para quando o app vai para o segundo plano e fica parado na volta. Teste: `reconhecer acorde para escondido e fica parado na volta`, em `segundo_plano_test.dart`.
7. Se o reconhecimento falha, aparece uma mensagem fixa, sem mostrar áudio nem detalhe do erro. Teste: o grupo `se o reconhecimento falha, aparece a mensagem fixa`, em `navegacao_test.dart`.
8. Funciona sem internet, e o som não sai do aparelho. Sem teste de tela: o app de release não pede internet em nenhuma plataforma, o que está nos manifestos, em [docs/seguranca.md](https://github.com/imxder/ChordAI/blob/master/docs/seguranca.md).

Código: `lib/screens/recognize_screen.dart`, `lib/services/on_device_chord_service.dart`, `lib/services/chord_stabilizer.dart`. Como o modelo foi treinado e avaliado está em [Pipeline de IA](Pipeline-de-IA).

## História 4: tocar uma música

> Como iniciante, quero tocar uma música com a cifra e o metrônomo, para praticar a troca de acordes no tempo.

O tocar junto é uma funcionalidade a mais, e a limitação dele é a janela de 1,5 s do modelo.

1. Abrir uma música da lista vai direto para o tocar junto. Teste: `abrir uma música da lista vai direto pro tocar junto`, em `musicas_test.dart`.
2. O metrônomo clica, mais forte no tempo 1, e dá para desligar o clique. Testes: `o tocar junto toca o clique, forte no tempo 1` e `sem o som do metrônomo o tocar junto não clica`, em `musicas_test.dart`.
3. O BPM muda de 1 em 1 e o escolhido fica salvo para a próxima vez. Testes: `BPM muda de 1 em 1 e segurando o botão vai mudando sozinho`, em `tocar_junto_tela_test.dart`, e `o BPM escolhido fica salvo pra próxima vez`, em `musicas_test.dart`.
4. Sem o microfone, a cifra anda no tempo (a 60% do andamento) e nada é conferido. Testes: `sem o microfone a cifra anda no tempo e nada é conferido` e `sem o microfone a música começa a 60% do tempo`, em `musicas_test.dart`.
5. Com o microfone, o acorde certo fica verde e o errado fica vermelho e riscado na cifra. Teste: `acorde certo fica verde e errado fica riscado na cifra`, em `tocar_junto_tela_test.dart`.
6. Acorde que passa rápido demais, ou que está fora do modelo, não conta. Testes: `acorde que passa rápido demais não conta` e `toca no tocar junto e o acorde fora do modelo não conta`, em `minhas_musicas_test.dart`.
7. No fim, o resumo mostra primeiro os acordes mais errados. Teste: `relatório põe os acordes mais errados primeiro`, em `minhas_musicas_test.dart`.
8. Com o app em segundo plano, a música pausa e continua de onde parou. Teste: `tocar junto pausa escondido e continua quando o app volta`, em `segundo_plano_test.dart`.
9. Dá para criar, editar, apagar e reabrir uma música própria. Teste: `criar, editar, apagar e reabrir`, em `minhas_musicas_test.dart`.
10. Uma música tocada certinho, com um reconhecedor falso, dá todos os acertos. Testes: os casos `certinho (Riptide)` e `certinho (All Too Well)`, em `tocar_junto_test.dart`. O reconhecedor é falso, então eles testam a regra do tocar junto e não o modelo.

Código: `lib/screens/lyric_player_screen.dart`, `lib/services/play_along_engine.dart`, `lib/widgets/cifra_line.dart`, `lib/models/play_along_report.dart`.
