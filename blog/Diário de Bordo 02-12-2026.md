---
title: "Otimização da API e conclusão da disciplina"
authors: [Vitor Piau Morhy]
tags: [otimizacao, refatoracao, api, backend, encerramento]
date: 2026-12-02
---

**1. Quais melhorias você priorizou nesta reta final do projeto e como foi o processo de ajustar o que já estava pronto?**

Nas entregas anteriores, o meu foco principal foi fazer a API funcionar e conseguir puxar todas as informações necessárias do SIGAA para o site de monitoria, como as disciplinas, turmas, professores e equivalências. Porém, quando juntamos tudo isso e começamos a testar o sistema de verdade, percebi que a API estava demorando muito para responder. Demorava um tempo ate que as informações ficassem disponiveis para busca, esse tempo acabava atrapalhando a navegação no site.

Por isso, nesta reta final, decidi parar de adicionar funcionalidades novas e focar em melhorar o que já existia. Reestruturei a organização do código para deixar cada parte no seu devido lugar, cortei etapas repetitivas que estavam deixando o processo lento e ajustei a forma como as informações são consultadas e reaproveitadas. Com isso, conclui que um sistema não precisa apenasfuncionar, mas funcionar bem para quem vai usar.


**2. Reflita sobre toda a disciplina: o que essa experiência te aproximou, ou não, de como você imagina o trabalho profissional em desenvolvimento de software?**

Essa disciplina foi o mais próximo que já cheguei de um ambiente real de desenvolvimento na graduação. O ponto que mais me aproximou da prática profissional foi perceber que programar vai muito além de escrever código que funciona apenas no meu computador. Tivemos que lidar com limitações reais, como a falta de um sistema oficial do SIGAA para puxar os dados, alinhar o formato das informações entre back-end e front-end, revisar o trabalho dos colegas, adaptar o projeto quando surgiam novas regras de negócio e, por fim, reestruturar um código que nós mesmos escrevemos semanas antes. Acredito que a dinâmica de colaboração foi bem fiel ao mercado.

**3. Se você pudesse voltar ao início do semestre sabendo o que sabe agora, o que faria diferente?**

Se eu pudesse voltar ao começo do semestre com o conhecimento que tenho hoje, investiria muito mais tempo planejando a organização do projeto antes de sair escrevendo código. No início, pela pressa de testar se a coleta de dados do SIGAA funcionava, acabei deixando tudo muito misturado em um mesmo lugar e deixei a preocupação com a velocidade para depois bem como esqueci de puxar informações relevantes que tiveram que ser adicionadas depois. Isso exigiu uma reestruturação maior para deixar a API rápida e completa.