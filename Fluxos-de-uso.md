Os três fluxos a seguir são do jeito que o app faz hoje. Cada passo diz a tela, e a tabela de telas e arquivos está em [docs/arquitetura.md](https://github.com/imxder/ChordAI/blob/master/docs/arquitetura.md). Os textos dos botões vêm do [roteiro de teste no Android](https://github.com/imxder/ChordAI/blob/master/docs/roteiro_teste_android.md), que serve para conferir cada fluxo à mão.

Os três usam o mesmo reconhecimento: o microfone grava, o modelo roda dentro do aparelho e a tela mostra o acorde ou o "Não reconheci o acorde". Como ele funciona está em [Pipeline de IA](Pipeline-de-IA) e [Arquitetura](Arquitetura).

## Fluxo 1: afinar o violão

Quem abre o app pela primeira vez cai aqui.

1. A primeira abertura mostra as páginas de apresentação (`onboarding_screen.dart`). "Pular" e "Certo" levam para o fim delas.
2. Depois vem a pergunta "Seu violão está afinado?" (`tuning_check_screen.dart`), com dois botões: "Afinar agora" e "Já está afinado".
3. "Afinar agora" abre o afinador (`tuner_screen.dart`). Na primeira vez, o app pede acesso ao microfone.
4. Toque uma corda solta. Com "Reconhecer a corda sozinho" ligado, o app descobre qual corda é e acende a casinha certa. Desligado, a corda é escolhida na mão.
5. O ponteiro mostra se a nota está grave ou aguda e acompanha a tarraxa enquanto ela é apertada ou afrouxada. Quando chega perto, fica verde e mostra "Afinada", e o app toca um som (o "di-ding") uma vez.
6. Se o violão já estava afinado, o "Já está afinado" leva direto para o Início, sem passar pelo afinador.

Depois da primeira abertura, o afinador fica na aba Afinador (no computador, na barra lateral).

## Fluxo 2: aprender um acorde

1. Na aba Acordes (`chord_list_screen.dart`) escolha um acorde, por exemplo o Em. Abre o desenho dele no braço do violão, com a lista de onde apertar cada corda (`chord_detail_screen.dart`).
2. Toque em "Tocar e testar" (`chord_practice_screen.dart`) e depois em "Começar", e faça o acorde. O app ouve e mostra o que reconheceu.
3. Se saiu o acorde certo, o contador de acertos seguidos sobe. Cada acerto precisa de uma batida nova: deixar o acorde soando conta uma vez só (`ChordRepeatGate`).
4. Se saiu outro acorde, aparece "Ouvi X. Tente de novo" e o contador volta para zero.
5. Com 3 acertos seguidos, o acorde fica marcado como aprendido. O app toca um som, desliga o microfone e mostra "Ver meus acordes".
6. Esse botão leva para a aba Acordes, onde o acorde aparece com o "Aprendido". Ele aparece também no Início, em "Seus acordes".

Para só ouvir o que o app reconhece, sem treino, serve a aba Reconhecer (`recognize_screen.dart`): aperte "Ouvir", toque o acorde e a tela mostra o nome, o desenho e a confiança.

## Fluxo 3: tocar uma música

1. No Início, toque no card "Tocar músicas" (`lyric_sheet_list_screen.dart`). A lista tem "Nova música", as músicas que vêm com o app e "Sequências de acordes".
2. Escolha uma música, por exemplo a Riptide. Ela abre direto no tocar junto (`lyric_player_screen.dart`), com a cifra só com os acordes e as setas da batida.
3. Ajuste o andamento com o − e o + e toque em "Começar". Aparece a contagem de quatro tempos com o clique do metrônomo, e depois o acorde a tocar e o próximo.
4. Enquanto o acorde é tocado, o app ouve e conta os acertos. Ele pode seguir o andamento da música ou esperar a troca de acorde, que são os dois modos.
5. No "Aa" dá para desligar o "Ouvir pelo microfone" (a cifra anda só no tempo, sem acertos) e o "Som do metrônomo".
6. No fim aparece o "Resumo da música" (`play_along_report.dart`), com os acertos e os acordes mais errados.

O tocar junto é uma funcionalidade a mais e tem uma limitação: o modelo decide em janelas de 1,5 s. Dois acordes que trocam dentro da mesma janela, como uma troca a cada 1 s, não dão uma leitura limpa. Por isso existe a regra do acorde curto, explicada em [docs/como-funciona.md](https://github.com/imxder/ChordAI/blob/master/docs/como-funciona.md).
