# KNIGHTMARE — Commodore 64

*Um projeto de fã — Fausto Macedo (2026)*

[English](README.md) | **Português (Brasil)**

Knightmare, lançado pela Konami em 1986 para o MSX, tem um significado muito especial para mim. Foi o primeiro jogo que joguei no MSX durante minha infância e é um dos títulos mais icônicos da plataforma.

Décadas depois, como colecionador e entusiasta de retrocomputadores, tive a oportunidade de conhecer melhor o Commodore 64. Foi então que surgiu a ideia: por que não trazer Knightmare também para essa máquina? Achei que seria interessante ver um dos meus jogos favoritos ganhar uma versão para outro computador clássico de 8 bits, procurando preservar ao máximo a experiência do MSX original.

Em 2026, ano em que Knightmare celebra seu 40º aniversário, essa ideia se transforma em uma adaptação para o Commodore 64.

O desenvolvimento começou com uma adaptação para o Commodore 64 realizada com a ajuda da inteligência artificial Claude, da Anthropic, utilizando como ponto de partida recursos da recriação de Knightmare em MMBasic, desenvolvida por Leonardo Nicolas para o Colour Maximite 2.

Posteriormente, o projeto passou por um longo processo de desenvolvimento e refinamento com a ajuda do ChatGPT, da OpenAI. Utilizando a ROM original do MSX e seu disassembly Z80 como principais referências, foram realizadas inúmeras correções, reimplementações, ajustes gráficos, adaptações de músicas e efeitos sonoros, além de testes e comparações com o jogo original. O objetivo sempre foi alcançar a maior fidelidade possível, respeitando as características e limitações do hardware do Commodore 64.

O projeto chegou agora à versão 0.6.0 de Knightmare para o Commodore 64 NTSC. As fases 1 a 6 já estão jogáveis. As fases 7 e 8 permanecem em desenvolvimento.

O projeto continua em evolução. Minha intenção é implementar gradualmente as fases restantes até que seja possível jogar Knightmare do início ao fim no Commodore 64, preservando ao máximo a experiência do jogo original.

Este é um projeto pessoal, sem fins comerciais, criado por admiração ao trabalho original da Konami e pelo prazer de trazer um dos grandes clássicos do MSX para outra plataforma de 8 bits.

Espero que vocês se divirtam jogando tanto quanto eu me diverti — e me desafiei — desenvolvendo esta adaptação!

Fausto Macedo

## Compatibilidade

Desenvolvido para o Commodore 64 NTSC, com testes realizados no emulador VICE e em hardware original.

A compatibilidade com computadores PAL ainda não foi validada.

## Formato de distribuição

A partir da versão 0.4.0, o projeto passa a ser distribuído exclusivamente no formato D64 (imagem de disco do Commodore 1541).

Devido ao crescimento do jogo e às limitações dos 64 KB de memória RAM do Commodore 64, foi implementada uma nova arquitetura de carregamento a partir do disco. Os recursos de cada fase são carregados individualmente conforme necessário, permitindo um gerenciamento mais eficiente da memória.

Essa arquitetura estabelece a base para a implementação das oito fases do jogo.

As versões anteriores em formato PRG permanecem disponíveis para fins históricos.

## Créditos e agradecimentos

- **Konami** — Criação do Knightmare original para MSX (1986).

- **Leonardo Nicolas** — Recriação em MMBasic, cujos recursos serviram como ponto de partida para a adaptação.

- **Claude (Anthropic)** — Adaptação inicial para o Commodore 64.

- **ChatGPT (OpenAI)** — Desenvolvimento, refinamentos, correções e implementação de recursos.

- **Fausto Macedo** — Idealização, coordenação do projeto, testes, validação e direção do desenvolvimento.

Projeto independente, não oficial e sem fins comerciais.

Recriação em MMBasic para Colour Maximite 2:
[https://github.com/leonicolas/knightmare-cmm2](https://github.com/leonicolas/knightmare-cmm2)

## Capturas de tela

### Tela de título
![Tela de título do Knightmare C64](screenshots/title.png)

### Jogabilidade
![Knightmare C64 em execução](screenshots/gameplay.png)

### Ponte sobre o rio
![Ponte da primeira fase](screenshots/bridge.png)

### Chefe da primeira fase
![Chefe da primeira fase do Knightmare C64](screenshots/stage1-boss.png)

![Fase 2 - Jogabilidade](screenshots/stage2_gameplay.png)

**Fase 2 — Robôs**

![Fase 2 - Robôs](screenshots/stage2_robots.png)

**Fase 2 — Esqueletos**

![Fase 2 - Esqueletos](screenshots/stage2_skeletons.png)

**Fase 2 — Chefe**

![Fase 2 - Chefe](screenshots/stage2_boss.png)

### Fase 3 — Jogabilidade
![Fase 3 — Jogabilidade](screenshots/stage3_gameplay.png)

### Fase 3 — Inimigos espirais
![Fase 3 — Inimigos espirais](screenshots/stage3_spirals.png)

### Fase 3 — Rio e pontes
![Fase 3 — Rio e pontes](screenshots/stage3_river.png)

### Fase 3 — Chefe
![Fase 3 — Chefe](screenshots/stage3_boss.png)

### Fase 4 — Jogabilidade

![Jogabilidade da fase 4](screenshots/stage4_gameplay.png)

### Fase 4 — Demônios

![Demônios da fase 4](screenshots/stage4_demons.png)

### Fase 4 — Rio e pontes

![Rio e pontes da fase 4](screenshots/stage4_river.png)

### Fase 4 — Batalha contra o chefe

![Chefe da fase 4](screenshots/stage4_boss.png)

### Fase 5 — Gameplay

![Gameplay da fase 5](screenshots/stage5_gameplay.png)

### Fase 5 — Fantasmas

![Fantasmas da fase 5](screenshots/stage5_ghosts.png)

### Fase 5 — Inimigos amarelos

![Inimigos amarelos da fase 5](screenshots/stage5_yellowfaces.png)

### Fase 5 — Chefe

![Chefe da fase 5](screenshots/stage5_boss.png)

### Fase 6 — Gameplay
![Fase 6 Gameplay](screenshots/stage6_gameplay.png)

### Fase 6 — Feiticeiros
![Fase 6 Feiticeiros](screenshots/stage6_sorcerers.png)

### Fase 6 — Zumbis
![Fase 6 Zumbis](screenshots/stage6_zombies.png)

### Fase 6 — Batalha contra o chefe
![Fase 6 Boss](screenshots/stage6_boss.png)
