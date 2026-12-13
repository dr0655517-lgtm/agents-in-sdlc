---
title: "Exercício 4 - Monitoramento e gerenciamento de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O cloud agent funciona de forma assíncrona e autônoma, mas o monitoramento continua sendo importante. A [página de agentes][agents-page] no GitHub permite ver todas as tarefas com pull requests abertos, revisar suas operações e conduzir uma sessão em andamento.

Neste exercício, você vai:

- usar a página de agentes para monitorar tarefas;
- conduzir uma sessão ativa para solicitar funcionalidade adicional.

## Cenário

Depois que o agente começou a criar o modo de alto contraste, a equipe decidiu adicionar também um modo claro. Como o trabalho já está alterando estilos e controles, você pode enviar essa solicitação à sessão ativa.

## Revise as tarefas do cloud agent

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe tarefas ativas e concluídas no painel principal e no painel lateral.
3. Selecione uma tarefa e revise ações como checkout do código, preparação do ambiente, configuração do MCP e execução dos passos necessários.
4. Use o painel de pull request à direita para monitorar arquivos e alterações.

> [!NOTE]
> Os passos exatos variam conforme o estado da sessão e a abordagem usada pelo Copilot.

## Conduza o agente

1. Selecione a sessão responsável pelo modo de alto contraste.
2. Aguarde o término da preparação e o início do trabalho.
3. Na caixa **Steer active session while Copilot is working**, envie:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. Pressione <kbd>Enter</kbd>.
5. Observe o Copilot reconhecer o novo requisito e incorporá-lo ao fluxo.

## Resumo e próximos passos

Você explorou a central de monitoramento de agentes e conduziu uma sessão em andamento para ampliar o escopo. Em seguida, [itere sobre os pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
