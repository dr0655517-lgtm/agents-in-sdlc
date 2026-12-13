---
title: "Lição 8 - Crie e faça o merge da PR do recurso"
description: "Revise juntos filtragem, instruções, atualização da skill, perfil de QA e testes; depois crie uma PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as atualizações das instruções, a skill, o perfil de QA e os testes estão salvos em uma única branch. É hora de revisá-los juntos e abrir um pull request. Você fez o merge da PR das avaliações por estrelas manualmente; desta vez, usará o **Agent Merge** para gerenciar o processo.

> [!NOTE]
> Normalmente, o recurso, as instruções, a skill e o agente de QA ficariam em PRs separadas. Neste workshop, eles permanecem em uma única conversa e branch para simplificar o fluxo.

Nesta lição, você vai:

- aprender o que é Agent Merge e como ele automatiza o ciclo de vida de uma PR;
- revisar a alteração completa e as evidências de verificação;
- criar a PR da filtragem;
- habilitar o Agent Merge somente depois da revisão e confirmar o merge.

## Apresentando o Agent Merge

O **Agent Merge** automatiza o trabalho necessário para concluir um pull request. Quando habilitado, o Copilot pode corrigir verificações de integração contínua que falham, responder a comentários de revisão e fazer rebase quando necessário, além de habilitar o merge automático do GitHub quando permitido pelo repositório.

Você até agora fez o merge pelo botão **Merge pull request**. O Agent Merge pode assumir essa responsabilidade depois que você revisou o trabalho e decidiu que ele está pronto.

## Use o Agent Merge

1. Retorne ao Codespace.
2. Abra o diálogo de agentes com `/agent`.
3. Selecione **Default** e pressione <kbd>Enter</kbd>.
4. Crie uma nova PR com `/pr create`.
5. Ative o Agent Merge com `/pr agentmerge`.
6. O Copilot acompanhará o processo de integração contínua da PR. Quando tudo passar, ele realizará o merge.
7. Confirme uma mensagem semelhante a “PR #14 was squash-merged successfully.”

> [!IMPORTANT]
> O Agent Merge não contorna aprovações obrigatórias, proteções de branch, merge queues, configurações do repositório ou permissões ausentes. Se houver bloqueio, leia o motivo e faça o merge manualmente quando o repositório permitir.

## Resumo e próximos passos

Nesta lição, você:

- aprendeu o que é Agent Merge;
- revisou a alteração completa e as evidências;
- criou a PR da filtragem;
- habilitou o Agent Merge somente após a revisão e confirmou o merge.

Em seguida, [explore outros comandos de barra úteis do Copilot CLI][next-lesson].

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
