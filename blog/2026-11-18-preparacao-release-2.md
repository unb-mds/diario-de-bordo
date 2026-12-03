---
title: "Preparação para a Release 2"
authors: Nicolas Zanin
tags: [segundo-envio]
date: 2026-11-18
---

## Compare como você está se sentindo na preparação desta segunda entrega com a forma como se sentiu na primeira.

Estou mais tenso do que na Release 1. Por ser a última entrega, tenho medo de não suprir as expectativas da professora. O que mudou na prática foi o volume de trabalho: na última semana tivemos um número de commits bem mais elevado, corrigindo coisas e adicionando as ideias finais, como a moderação e os termos de uso.

Isso me mostrou que, mesmo com sprints curtas e um bom planejamento, as funcionalidades de "fechamento" (moderação, termos de uso) tendem a ficar para o fim, e é isso que concentra o esforço na última semana, como já havia acontecido na R1. Se tivéssemos colocado esses itens como issues desde as primeiras sprints, a pressão seria menor.

## Descreva como as decisões técnicas estão sendo tomadas na sua equipe nesta fase — quem decide, como se chega a um consenso.

No geral, as decisões principais e as ideias partem de mim, como PO, e depois discutimos e decidimos em grupo. A parte de hospedagem e infraestrutura (Vercel, Render e Neon) ficou toda por minha conta.

Isso funciona para andar rápido, mas concentra em uma só pessoa o conhecimento de como o sistema está no ar. Quero registrar isso na documentação para que outra pessoa da equipe consiga fazer o deploy sem depender de mim.

## Que lacunas técnicas ainda te incomodam, e o que você tem feito, ou pretende fazer, a respeito?

A lacuna que mais me incomodava era a segurança, principalmente depois da criação de contas e da moderação, que passam a lidar com dados de usuários. Para reduzir esse risco, inserimos uma skill de cibersegurança, criada pelo Codex (GPT), para garantir e evitar problemas de segurança no projeto.

Sei que isso não substitui entender as vulnerabilidades por conta própria. Por isso, o próximo passo é revisar manualmente os pontos que a skill apontar, em vez de apenas aceitar o resultado.
