---
title: "Lição 7 - Crie e use um agente de QA"
description: "Crie um agente personalizado de QA que reúna requisitos da issue, a skill quality-checks e o Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você já usou a skill `quality-checks` para executar verificações automatizadas e o Playwright MCP para observar a filtragem em um navegador. Agora, reunirá esses recursos em um agente personalizado com um processo de QA claramente definido.

Nesta lição, você vai:

- explorar como um agente personalizado usa instruções, skills e ferramentas MCP;
- criar e revisar um perfil reutilizável de garantia de qualidade;
- selecionar o agente de QA e comparar suas descobertas com a issue de filtragem.

## Cenário

A Tailspin Toys deseja uma revisão consistente de requisitos, qualidade do código, verificações automatizadas, cobertura de testes e comportamento no navegador antes de abrir um pull request (PR). Um agente personalizado pode coordenar esse processo e gerar um relatório reutilizável.

## O que é um agente personalizado?

Um agente personalizado é uma versão especializada do Copilot definida em um perfil Markdown. Ele descreve o objetivo, as instruções e as ferramentas disponíveis do agente. Nesta lição, você criará uma função de QA em `.github/agents/qa.agent.md` e a selecionará no Copilot CLI.

- Instruções do repositório definem os padrões da equipe.
- A skill `quality-checks` reúne verificações repetíveis.
- O Playwright MCP fornece ferramentas de navegador.
- O perfil de QA explica como usar esses recursos para avaliar requisitos e informar descobertas.

## Crie o perfil de QA

Antes de abrir a PR do recurso, peça ao agente padrão para criar o perfil reutilizável.

1. Retorne ao Codespace e confirme que a conversa de filtragem está no modo Interactive.
2. Envie este prompt ao agente padrão:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecione o perfil

Antes de usar o agente, revise o perfil e confirme que ele define o fluxo de QA e seus limites.

1. Digite `/diff` e abra `.github/agents/qa.agent.md`.
2. Leia o frontmatter. O campo `description` é obrigatório; `name` é opcional, mas ajuda a identificar o agente.
3. Confirme que o QA começa pelos requisitos, segue as instruções do repositório, executa a skill `quality-checks` e usa o Playwright MCP.
4. Confirme que ele informa evidências, pede antes de alterar código de implementação e não faz commits nem abre pull requests.
5. Se algum requisito ou limite estiver ausente, peça ao agente padrão para revisar o perfil.

## Execute o QA contra a issue

1. Ative o agente com:

   ```plaintext
   /agent QA
   ```

   > [!NOTE]
   > O agente recém-criado pode não aparecer imediatamente na lista. Use o comando acima para ativá-lo.

2. Peça ao agente de QA que revise o recurso:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Leia o relatório fornecido pelo agente.

## Resumo e próximos passos

Você adicionou uma função especialista reutilizável ao fluxo de trabalho. Em seguida, [reúna o trabalho em uma PR de recurso e use o Agent Merge][next-lesson].

## Recursos

- [Criar agentes personalizados para o Copilot CLI][create-agents]
- [Configuração de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
