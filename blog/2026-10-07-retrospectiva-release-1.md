---
title: "Retrospectiva da Release 1"
authors: Nicolas Zanin
tags: [primeiro-envio]
date: 2026-10-07
---

## Olhando para a release que acabou de ser entregue, o que você diria que funcionou bem e o que não funcionou na sua equipe?

Do lado do processo, funcionou bem. Mantivemos um bom ritmo durante todas as sprints e seguimos as issues planejadas sem grandes atrasos. O volume só aumentou de verdade nas semanas anteriores à Release 1, e o ponto mais puxado foi o último fim de semana antes da entrega. Como PO, percebi que o planejamento por issues deu previsibilidade: cada pessoa sabia o que era seu, então o pico final foi de volume e não de desorganização. Uma mudança que ajudou foi quebrar as issues grandes em issues menores, porque eu estava agregando coisas demais em uma só e isso dificultava dividir o trabalho.

Também funcionou a forma como resolvemos os impasses. Tivemos divergência sobre incluir ou não o histórico de matrículas e sobre qual tecnologia usar no front-end. Em ambos os casos decidimos em conjunto: no histórico, escolhemos começar com uma versão simples e aprimorar depois; no front, seguimos a primeira opção que havia sido colocada. Logo depois paramos de dividir o grupo em subgrupos fixos (front, back, docker) e cada um passou a pegar uma coisa diferente. Não vi nenhum efeito negativo, e o trabalho ficou mais dinâmico.

O que não funcionou foi o produto em si. Na entrega, a aplicação só permitia pesquisar e fazer uma avaliação simples de professor, e muitas funcionalidades ficaram de fora. O front-end estava muito básico. Ou seja, cumprimos o processo, mas o escopo entregue foi menor do que a ideia pedia, e o fim de semana de correria provavelmente foi parte desse custo. Para a Release 2, quero que a gente priorize as funcionalidades que mais entregam valor ao usuário já nas primeiras sprints, em vez de deixá-las para o final.

## Como o feedback recebido (de colegas, professora, monitoria) tem influenciado o que vocês estão fazendo agora?

O feedback foi bem direto: a ideia do projeto era boa, mas precisávamos melhorar a jornada do usuário, principalmente no front-end, tornando o site mais visual e intuitivo. Isso fez a gente enxergar que estávamos pensando o produto de dentro para fora, preocupados em fazer funcionar, e pouco em como alguém usaria. Por causa disso, a jornada do usuário e a interface passaram a ser prioridade nas sprints seguintes, e não mais um detalhe a ser feito no fim.

## O que mudou, para você, entre o início da disciplina e este momento — tecnicamente e no seu jeito de trabalhar em equipe?

Tecnicamente, aprendi a usar Git de forma mais séria: o fluxo de Pull Requests com revisão e, também, como funcionam as Actions do GitHub. Isso era algo que eu só conhecia superficialmente em setembro. No Docker, o que mudou foi deixar de copiar comandos e passar a entender de fato o que é um container e como ele se encaixa no projeto.

No trabalho em equipe, aprendi a conversar melhor com o grupo, principalmente em momentos de discordância, e a exercer liderança como PO: organizar issues e sprints, ouvir as opiniões e ainda assim ajudar o grupo a decidir e seguir em frente. Na próxima fase, quero manter essa postura e propor mais reuniões curtas de alinhamento antes de cada sprint.
