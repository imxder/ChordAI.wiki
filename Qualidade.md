O que eu uso pra saber se o app e o modelo estão certos, e o que eu não tenho.

## Testes

| | Testes | Cobertura |
|---|---:|---|
| App | 571 (561 passam e 10 são pulados de propósito), mais 2 de integração | no SonarCloud (badge do [README](https://github.com/imxder/ChordAI#readme)) |
| Backend | 224, todos passando, em 18 arquivos | 99% no código de produção (611 de 615 linhas) e 94% no repositório inteiro, medido em 23/11/2026 |

No app, os 10 testes pulados são do `imagens_docs_test.dart`, que só roda num Windows. Os 2 de integração (`integration_test/`) precisam de um aparelho: eles conferem que o `.tflite` dá, no aparelho, as mesmas probabilidades que o backend gravou no `example_expected.json`, que é o teste de equivalência.

Cada arquivo de teste, o que ele cobre e como eu contei estão no [docs/testes.md do app](https://github.com/imxder/ChordAI/blob/master/docs/testes.md) e no [docs/testes.md do backend](https://github.com/imxder/ChordAI-backend/blob/main/docs/testes.md). Os números vêm de lá.

As regras da prática (quando um acorde conta, quando o treino marca aprendido, o que o tocar junto considera certo) são classes pequenas, sem tela, cada uma com teste ([Arquitetura](Arquitetura)). No celular eu também testo à mão, com o [roteiro de teste no Android](https://github.com/imxder/ChordAI/blob/master/docs/roteiro_teste_android.md), que lista cada tela e o que conferir.

## CI/CD

GitHub Actions nos dois repositórios, em todo push e pull request: formatação, análise estática, testes, hash dos modelos e compilação do APK e do app do Mac. A release sai sozinha numa tag. O detalhe está em [Instalação e deploy](Instalacao-e-deploy).

## SonarCloud

Os dois repositórios passam pelo SonarCloud, com o Quality Gate no PR (os badges ficam no topo dos READMEs). Os PRs do Dependabot não rodam a análise, porque o GitHub não passa os secrets pra eles. Os testes rodam do mesmo jeito.

## Segurança e Dependabot

O Dependabot confere toda segunda os pacotes do `pub` e as Actions. O `tflite_flutter` fica de fora: ele roda os modelos congelados, e só troco de versão testando no celular.

O app de release só pede o microfone. Não pede internet em nenhuma plataforma. A keystore do APK fica nos secrets do GitHub, fora do repositório. Os detalhes estão em [docs/seguranca.md](https://github.com/imxder/ChordAI/blob/master/docs/seguranca.md).

## Privacidade

O app não tem conta, anúncio nem analytics. O áudio só existe na memória enquanto o modelo analisa a janela de 1,5 s, e nada sai do aparelho. O que o app guarda (acordes aprendidos, preferências e as músicas que eu crio) fica no aparelho e não é dado pessoal. A política completa está em [PRIVACY.md](https://github.com/imxder/ChordAI/blob/master/PRIVACY.md).

## Monitoramento

O app não tem monitoramento em produção. Ele não usa internet e não coleta dados, então não manda nada pra lugar nenhum: nem Firebase, nem Crashlytics, nem analytics. Foi decisão minha, por causa da privacidade.

O que existe hoje:

- O tocar junto escreve um registro (`[tj]`) e o reconhecimento escreve o tempo de cada inferência (`inferencia_us`), mas só quando o app roda em modo debug (`kDebugMode`, em `lib/services/tocar_junto_log.dart`). Na versão de release esses registros não saem.
- A API Flask do backend mostra mensagens no terminal (`print`) ao carregar o modelo. Ela é uma ferramenta pra eu testar um modelo no computador e só atende o meu computador.

O que o app registra, por que não tem Firebase e o que eu usaria depois da entrega está em [docs/observabilidade.md](https://github.com/imxder/ChordAI/blob/master/docs/observabilidade.md), no app (esse documento entra com o PR #44).
