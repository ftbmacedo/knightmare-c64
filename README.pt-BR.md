# KNIGHTMARE — Commodore 64

*Um projeto de fã — Fausto Macedo (2026)*

[English](README.md) | **Português (Brasil)**

**Versão 1.0.1 — Jogo Completo (NTSC)**

[Baixe a versão mais recente](https://github.com/ftbmacedo/knightmare-c64/releases)

🎮 [Assista ao vídeo de gameplay no YouTube](https://youtu.be/-jxq235NC5Y)

Knightmare, lançado pela Konami em 1986 para o MSX, ocupa um lugar muito especial no meu coração. Foi o primeiro jogo que joguei em um MSX durante a minha infância e continua sendo um dos títulos mais icônicos da plataforma.

Décadas depois, como colecionador e entusiasta da retrocomputação, tive a oportunidade de conhecer melhor o Commodore 64. Foi então que surgiu uma ideia: por que não trazer Knightmare também para essa máquina? Achei que seria interessante ver um dos meus jogos favoritos chegar a outro clássico computador de 8 bits, preservando ao máximo a experiência original do MSX.

Em 2026, quando Knightmare comemora seu 40º aniversário, essa ideia se tornou uma adaptação para o Commodore 64.

O desenvolvimento começou com uma adaptação inicial para o Commodore 64 criada com o auxílio do Claude, inteligência artificial desenvolvida pela Anthropic, utilizando como ponto de partida recursos da recriação de Knightmare em MMBasic desenvolvida por Leonardo Nicolas para o Colour Maximite 2.

O projeto passou então por um extenso processo de desenvolvimento e refinamento com o auxílio do ChatGPT, desenvolvido pela OpenAI. Utilizando a ROM original do MSX e seu disassembly Z80 como principais referências, foram realizadas inúmeras correções, reimplementações, melhorias gráficas, adaptações de músicas e efeitos sonoros, além de extensivos testes e comparações com o jogo original. O objetivo sempre foi alcançar o maior nível de fidelidade possível, respeitando as capacidades e limitações do hardware do Commodore 64.

O projeto chegou à versão 1.0.0 em 30 de novembro de 2026. A versão 1.0.1, lançada em 1º de dezembro de 2026, introduz melhorias gráficas, refinamentos na jogabilidade, otimizações de desempenho e correções de bugs.

O que começou como um experimento pessoal finalmente se tornou um jogo completo. Quarenta anos após seu lançamento original, a aventura de Popolon pode agora ser vivenciada do início ao fim no Commodore 64.

Este é um projeto pessoal, não comercial, desenvolvido por um fã, motivado pela admiração pelo trabalho original da Konami e pelo simples prazer de trazer um dos maiores clássicos do MSX para outra plataforma de 8 bits.

Espero que vocês se divirtam jogando esta adaptação tanto quanto eu me diverti — e me desafiei — durante seu desenvolvimento!

Fausto Macedo

## Esforço de Desenvolvimento

- **Início do desenvolvimento:** 27/10/2026
- **Conclusão do desenvolvimento:** 30/11/2026
- **Período de desenvolvimento:** 35 dias
- **Dedicação pessoal estimada:** 250 horas
- **Desenvolvimento, análises e testes assistidos por IA:** 100 horas estimadas

Esses valores são estimativas aproximadas e refletem uma intensa colaboração entre criatividade humana, conhecimento técnico e inteligência artificial. Os períodos estimados podem se sobrepor.

## Novidades da versão 1.0.1

- Aprimoramento dos sprites do Ghost, Zombie, Bat e Fire Monster.
- Correção das sombras e animações de morte dos inimigos.
- Correção da colisão dos disparos durante o confronto com o chefe da fase 1.
- Ajustes na velocidade e nas posições de reaparecimento do chefe da fase 7.
- Correção da coleta de recompensas e da travessia do rio na fase 6.
- Melhorias na distribuição das ondas de inimigos e no desempenho da fase 6.
- Implementação do modo Turbo Fire.

## Controles

- **Joystick (porta 2):** Movimentação e disparo.
- **F1:** Pausar / Retomar.
- **T:** Ativar / Desativar o Turbo Fire.

Com o Turbo Fire ativado, basta manter pressionado o botão de disparo do joystick para que Popolon atire continuamente, reduzindo o esforço repetitivo e o desgaste do joystick.

A versão 1.0.1 passou por uma extensa regressão integral das oito fases no VICE 3.9 NTSC, tanto em IEC virtual quanto em true drive.

## Compatibilidade

Desenvolvido para o Commodore 64 NTSC, com testes realizados utilizando o emulador VICE e o hardware original do Commodore 64.

A compatibilidade com sistemas PAL ainda não foi verificada.

## Formato de Distribuição

A partir da versão 0.4.0, o projeto é distribuído exclusivamente no formato D64 (imagem de disco do Commodore 1541).

Devido ao tamanho crescente do jogo e à limitação de 64 KB de RAM do Commodore 64, foi implementada uma nova arquitetura de carregamento por disco. Os recursos individuais de cada fase são carregados conforme necessário, permitindo um gerenciamento mais eficiente da memória.

Essa arquitetura permite jogar todas as oito fases do jogo completo em uma única imagem de disco.

As versões anteriores permanecem disponíveis para fins históricos.

## Créditos e Agradecimentos

- **Konami** — Criadora do Knightmare original para MSX (1986).
- **Leonardo Nicolas** — Recriação em MMBasic cujos recursos serviram como ponto de partida para esta adaptação.
- **Claude (Anthropic)** — Adaptação inicial para o Commodore 64.
- **ChatGPT (OpenAI)** — Desenvolvimento, refinamentos, correções de bugs e implementação de funcionalidades.
- **Fausto Macedo** — Idealização, coordenação, testes, validação e direção do desenvolvimento do projeto.

Projeto independente, não oficial, não comercial e desenvolvido por um fã.

Recriação em MMBasic para o Colour Maximite 2:
[https://github.com/leonicolas/knightmare-cmm2](https://github.com/leonicolas/knightmare-cmm2)

## Capturas de Tela

### Tela de Abertura
![Tela de abertura do Knightmare C64](screenshots/title.png)

### Jogabilidade
![Jogabilidade do Knightmare C64](screenshots/gameplay.png)

### Ponte sobre o Rio
![Ponte sobre o rio](screenshots/bridge.png)

### Fase 1 — Chefe
![Chefe da fase 1](screenshots/stage1-boss.png)

### Fase 2 — Jogabilidade
![Jogabilidade da fase 2](screenshots/stage2_gameplay.png)

### Fase 2 — Robôs
![Robôs da fase 2](screenshots/stage2_robots.png)

### Fase 2 — Esqueletos
![Esqueletos da fase 2](screenshots/stage2_skeletons.png)

### Fase 2 — Chefe
![Chefe da fase 2](screenshots/stage2_boss.png)

### Fase 3 — Jogabilidade
![Jogabilidade da fase 3](screenshots/stage3_gameplay.png)

### Fase 3 — Inimigos em Espiral
![Inimigos em espiral da fase 3](screenshots/stage3_spirals.png)

### Fase 3 — Rio e Pontes
![Rio e pontes da fase 3](screenshots/stage3_river.png)

### Fase 3 — Chefe
![Chefe da fase 3](screenshots/stage3_boss.png)

### Fase 4 — Jogabilidade
![Jogabilidade da fase 4](screenshots/stage4_gameplay.png)

### Fase 4 — Demônios
![Demônios da fase 4](screenshots/stage4_demons.png)

### Fase 4 — Rio e Pontes
![Rio e pontes da fase 4](screenshots/stage4_river.png)

### Fase 4 — Chefe
![Chefe da fase 4](screenshots/stage4_boss.png)

### Fase 5 — Jogabilidade
![Jogabilidade da fase 5](screenshots/stage5_gameplay.png)

### Fase 5 — Fantasmas
![Fantasmas da fase 5](screenshots/stage5_ghosts.png)

### Fase 5 — Inimigos Amarelos
![Inimigos amarelos da fase 5](screenshots/stage5_yellowfaces.png)

### Fase 5 — Chefe
![Chefe da fase 5](screenshots/stage5_boss.png)

### Fase 6 — Jogabilidade
![Jogabilidade da fase 6](screenshots/stage6_gameplay.png)

### Fase 6 — Feiticeiros
![Feiticeiros da fase 6](screenshots/stage6_sorcerers.png)

### Fase 6 — Zumbis
![Zumbis da fase 6](screenshots/stage6_zombies.png)

### Fase 6 — Chefe
![Chefe da fase 6](screenshots/stage6_boss.png)

### Fase 7 — Convés
![Convés da fase 7](screenshots/stage7_deck.png)

### Fase 7 — Jogabilidade
![Jogabilidade da fase 7](screenshots/stage7_gameplay1.png)

### Fase 7 — Inimigos
![Inimigos da fase 7](screenshots/stage7_gameplay2.png)

### Fase 7 — Chefe
![Chefe da fase 7](screenshots/stage7_boss.png)

### Fase 8 — Jogabilidade
![Jogabilidade da fase 8](screenshots/stage8_gameplay.png)

### Fase 8 — Chefe Final
![Chefe final da fase 8](screenshots/stage8_boss.png)

### Vitória
![Tela de vitória](screenshots/stage8_beaten.png)

### Encerramento do Jogo
![Encerramento do jogo](screenshots/stage8_end.png)
