![ChordAI no MacBook e no iPhone](https://raw.githubusercontent.com/imxder/ChordAI/master/docs/imagens/produto-apple.png)

O ChordAI é o app do meu TCC de Engenharia de Software. Quem começa no violão toca sozinho e não tem ninguém do lado pra dizer se o acorde saiu certo. No app você toca, ele escuta e diz qual acorde ouviu.

O reconhecimento de acordes é a função principal. O app escuta o violão pelo microfone e mostra o acorde que ouviu, com uma rede neural (CNN 1D) que roda dentro do aparelho, sem internet.

Em volta disso tem o treino de acorde ("Tocar e testar", que marca o acorde como aprendido depois de 3 acertos seguidos), o afinador, o guia do iniciante, os sons do app e o tocar junto. O tocar junto é uma funcionalidade a mais, com cifras só com os acordes e metrônomo. Ele tem uma limitação: o modelo decide em janelas de 1,5 s, então acorde que dura menos de 1 s não conta.

O app não tem conta, anúncio nem analytics, e não guarda dado pessoal. A [política de privacidade](https://github.com/imxder/ChordAI/blob/master/PRIVACY.md) explica melhor.

## Páginas

- [Baixar](Baixar): o app pra Android, Windows, Mac e iPhone.
- [Plataformas](Plataformas): o que muda em cada uma.
- [Requisitos](Requisitos) e [User stories](User-stories).
- [Fluxos de uso](Fluxos-de-uso) e [Navegação](Navegacao).
- [Arquitetura](Arquitetura) e [Pipeline de IA](Pipeline-de-IA).
- [Instalação e deploy](Instalacao-e-deploy) e [Qualidade](Qualidade).
- [Trabalho futuro](Trabalho-futuro).

## Links

- App: [github.com/imxder/ChordAI](https://github.com/imxder/ChordAI)
- Treino e exportação do modelo: [github.com/imxder/ChordAI-backend](https://github.com/imxder/ChordAI-backend)
- Pôster: [CONFERIR] o link do PDF, que sai na sessão 17.

Alexandre Salgado, Engenharia de Software, Católica SC, 2026.
