O que ficou de fora desta versão, com o motivo quando eu sei. Nada disso está no app de hoje.

## Ideias de funcionalidade

Um banco compartilhado de músicas. Hoje as músicas que eu crio ficam só no aparelho. Um banco compartilhado pediria login, moderação do que as pessoas publicam e cuidado com a LGPD, e o app de hoje não tem conta nem internet, o que é parte da privacidade dele.

Compartilhar uma música por QR Code, sem precisar de banco.

Sincronizar com o YouTube, usando fone, pra tocar junto com o vídeo.

Trocar o idioma do app entre português, inglês e espanhol.

## O que ainda não medi

O tempo de cada leitura no celular e a demora entre tocar o acorde e ele aparecer na tela. No meu computador, o `.tflite` leva 8,78 ms por janela com 1 thread (`export_report.json` do backend). No celular eu ainda não medi. O método está na seção 7 do [docs/como-funciona.md](https://github.com/imxder/ChordAI/blob/master/docs/como-funciona.md).

A tolerância do tocar junto, hoje 1000 ms (`lateTolerance`, em `lib/services/play_along_engine.dart`). É uma escolha minha, e eu não medi qual valor serve num violão de verdade. O método está na seção 7.3 do mesmo documento.

## Arrumação do código

Isso está explicado em [docs/arquitetura.md](https://github.com/imxder/ChordAI/blob/master/docs/arquitetura.md), em "O que eu arrumaria depois da entrega".

Renomear os `lyric_*` pra `song_*`. O app não tem mais letra, então "lyric" não bate com o que o código faz. Não fiz agora porque o nome está em uns 30 arquivos, nos assets e numa preferência salva no aparelho, que não pode mudar de nome sem migrar.

Separar o `widgets/page_parts.dart`, que ficou com 24 classes num arquivo só.

Num app maior, passar o estado pelas telas com um `provider` em vez de um objeto global, e separar o que é salvar no aparelho num repositório.
