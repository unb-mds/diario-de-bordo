---
title: "Expansão da API de Scraping: professores, turmas e equivalências — 17/11/2026"
authors: [Vitor Piau Morhy]
tags: [scraping, api, backend, python, equivalencias, monitoria]
date: 2026-11-17
--- 

**1. Descreva uma situação recente de colaboração ou feedback, positiva ou difícil, que marcou sua semana.**

Uma situação muito positiva e determinante desta semana aconteceu durante um alinhamento com a equipe sobre o fluxo de inscrição para monitoria. Até então, a nossa extração de dados do SIGAA estava focada no básico das disciplinas. Durante a discussão, percebemos que duas informações muito importantes estavam ausentes, como professores das disciplinas, ja que o aluno vira um monitor de um professor em específico e as materias equivalentes. O que poderia gerar um problema para alguns usuários, muitos estudantes cursam matérias equivalentes (com códigos diferentes, mas ementa equivalente) e devem ter direito de se candidatar à monitoria da disciplina. Se o nosso sistema validasse apenas o código exato da matéria, estariamos impedindo candidatos aptos. Assim tivemos que juntos restruturar grande parte do projeto modificando a api e o banco de dados para que gora receba informações dos professores da disciplina e quais materias são equivalentes. Foi um momento marcante porque mostrou a equipe pensando no usuário final, colaborou para a restruturação de parte do projoto.


**2. Descreva a evolução da colaboração da sua equipe do início ao fim do semestre.**

Olhando para trás, a evolução da nossa dinâmica em equipe do começo do semestre até esta reta final foi gigantesca. Nas primeiras semanas, trabalhávamos de forma muito fragmentada: cada integrante ficava isolado na sua própria *branch*, focado apenas em fazer a sua parte funcionar, e a comunicação acontecia em poucos momentos, como resolver conflitos de *merge* inesperados ou descobrir de última hora que o formato de um dado não batia com a parte do outro. Com o passar das sprints, evoluimos muito como time. Passamos a far reunioes mais frequentes e manter contato continuo para que tudo se encaiasse. As revisões de código nos *Pull Requests* começaram a ocorrer de forma mais correta para que o projeto andasse, onde apontamos melhorias de estrutura e casos de borda juntos. Hoje, temos um fluxo muito mais orgânico, sabendo dividir tarefas de forma equilibrada e tomando decisões em conjunto.

**3. Quais funcionalidades técnicas você desenvolveu nesta reta final do projeto e como elas atendem às regras de negócio do sistema?**

Nesta etapa final, meu foco foi expandir o serviço de *web scraping* em Python e FastAPI para que a API deixasse de entregar apenas uma lista simples de matérias e passasse a refletir a estrutura real de oferta e elegibilidade da universidade. Implementei três frentes principais no módulo de extração:

* **Extração de dados completos das turmas:** Atualizei a api de scrapping para navegar nas tabelas internas de cada componente curricular do SIGAA e capturar o código da turma, turmas e professores ofertados. Isso permite que o aluno saiba exatamente em que está se inscrevendo no site de monitoria.
* **Busca e vinculação de professores:** Desenvolvi a extração dos docentes e suas turmas.
* **Mapeamento de equivalências entre disciplinas:** fiz com que a api busque tambem as disciplinas equivalentes a disciplina solicitada para monitoria. Pois um estudante que cursou uma disciplina equivalente também pode atuar como monitor. Essa modificação permitiu que o sistema valide a candidatura do aluno com precisão e evite rejeições incorretas.