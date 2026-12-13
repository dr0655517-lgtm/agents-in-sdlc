---
title: "Exercício 5: Iteração sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Gerenciamento de agentes][previous-lesson] |
|:--|

## Revise o trabalho

Ao longo deste laboratório, você pediu ao GitHub Copilot que adicionasse documentação, implementasse jogos relacionados e criasse recursos de acessibilidade. Agora, revise as alterações e forneça feedback quando necessário.

## Segurança

Como o cloud agent trabalha de forma assíncrona, o acesso é limitado:

- o Copilot tem acesso de leitura ao repositório e grava apenas na branch destinada ao trabalho;
- o agente roda em GitHub Actions em um ambiente temporário;
- os workflows exigem aprovação humana;
- o acesso a recursos externos é limitado por padrão.

Para detalhes, consulte [como configurar o firewall do cloud agent][agent-firewall].

## Revise a documentação gerada

1. Abra o pull request criado pelo cloud agent para adicionar documentação.
2. Na guia **Files changed**, revise comentários TSDoc, convenções de TypeScript e cabeçalhos de arquivo.
3. Quando estiver satisfeito, volte à guia **Conversation**, aprove os workflows aguardando e aguarde os testes.

## Solicite alterações

Marque `@copilot` em um comentário do pull request para pedir ajustes:

- adicionar cabeçalhos aos arquivos;
- adicionar comentários TSDoc;
- criar um README que explique a estrutura do aplicativo Astro.

O Copilot iniciará uma nova sessão para aplicar os pedidos. Revise o novo commit e continue iterando até ficar satisfeito; depois, converta o PR de rascunho para pronto e faça o merge.

## Revise jogos relacionados

1. Abra o PR criado para a funcionalidade de jogos relacionados.
2. Revise os arquivos alterados.
3. Aprove os workflows pendentes e aguarde as verificações.
4. Se desejar, mude para a branch no Codespace e execute testes manuais.

## Revise os recursos de acessibilidade

1. Abra o PR criado pelo agente de acessibilidade.
2. Confira o modo de alto contraste e o modo claro solicitado.
3. Revise componentes de controle, local storage, CSS, atributos ARIA e navegação pelo teclado.
4. Aprove os workflows pendentes e aguarde as verificações.
5. Execute testes manuais no Codespace e solicite ajustes pelo `@copilot` quando necessário.

## Exercício opcional

Delegue novos itens do backlog, como:

- criar um formulário de interesse em apoiar um jogo;
- implementar paginação na lista;
- adicionar validação e tratamento de erros aos auxiliares de dados.

## Resumo

Você completou a trilha do cloud agent. Ao longo das lições, você:

- examinou arquivos de instruções personalizados;
- atribuiu issues ao cloud agent;
- criou e usou um agente de acessibilidade;
- monitorou e conduziu sessões;
- revisou e iterou sobre pull requests.

Para continuar, compare esta experiência com as trilhas do [VS Code][vscode] e da [CLI][cli].

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir GitHub issues ao Copilot][assign-issue]
- [Firewall do Copilot cloud agent][agent-firewall]

[previous-lesson]: ../4-managing-agents/
[github-copilot]: https://github.com/features/copilot
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-copilot-agents
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[vscode]: ../../vscode/
[cli]: ../../cli/
