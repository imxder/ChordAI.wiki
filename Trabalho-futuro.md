O que ficou de fora desta versão, com o motivo quando ele é conhecido. Nada disso está no app de hoje.

## Ideias de funcionalidade

Um banco compartilhado de músicas. Hoje as músicas criadas no app ficam só no aparelho. Um banco compartilhado pediria login, moderação do que as pessoas publicam e cuidado com a LGPD, e o app de hoje não tem conta nem internet, o que é parte da privacidade dele.

Compartilhar uma música por QR Code, sem precisar de banco.

Sincronizar com o YouTube, usando fone, para tocar junto com o vídeo.

Trocar o idioma do app entre português, inglês e espanhol.

## O que ainda não foi medido

O tempo de cada leitura no celular e a demora entre tocar o acorde e ele aparecer na tela. No computador de desenvolvimento, com 1 thread, o `.tflite` leva 9,02 ms por janela no v3 e 8,78 ms no v3_meu (`export_report.json` das releases `model-v3` e `model-v3-meu` do backend). No celular ainda não foi medido. O método está na seção 7 do [docs/como-funciona.md](https://github.com/imxder/ChordAI/blob/master/docs/como-funciona.md).

A tolerância do tocar junto, hoje 1000 ms (`lateTolerance`, em `lib/services/play_along_engine.dart`). É uma escolha de projeto, e ainda não foi medido qual valor serve num violão de verdade. O método está na seção 7.3 do mesmo documento.

## Arrumação do código

Isso está explicado em [docs/arquitetura.md](https://github.com/imxder/ChordAI/blob/master/docs/arquitetura.md), em "O que arrumar depois da entrega".

Renomear os `lyric_*` para `song_*`. O app não tem mais letra, então "lyric" não bate com o que o código faz. Não foi feito agora porque o nome está em uns 30 arquivos, nos assets e numa preferência salva no aparelho, que não pode mudar de nome sem migrar.

Separar o `widgets/page_parts.dart`, que ficou com 24 classes num arquivo só.

Num app maior, passar o estado pelas telas com um `provider` em vez de um objeto global, e separar o que é salvar no aparelho num repositório.
