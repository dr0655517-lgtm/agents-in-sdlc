---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Agentes personalizados][custom-agents-concept] permitem criar assistentes especializados para tarefas ou áreas específicas. Eles são definidos por arquivos Markdown em `.github/agents` e podem conter instruções, padrões, conhecimento de domínio e responsabilidades.

Um agente de acessibilidade pode aplicar requisitos WCAG, enquanto um agente de segurança pode seguir práticas de codificação segura. Um agente personalizado é o profissional que coordena tools e skills para um tipo específico de trabalho.

## Cenário

A Tailspin Toys quer garantir acessibilidade para todos. A equipe recebeu feedback de que o tema escuro dificulta a leitura de alguns usuários. Solicita-se um modo de alto contraste que possa ser ativado e desativado.

Neste exercício, você vai:

- revisar um agente personalizado de acessibilidade;
- usá-lo no Copilot Chat para implementar o modo de alto contraste.

## Revise o agente

Crie uma nova branch:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abra `.github/agents/accessibility.md`.
2. Revise os campos `name` e `description` no frontmatter.
3. Examine responsabilidades principais, melhores práticas, exemplos e erros comuns.

> [!CAUTION]
> Os campos `name` e `description` são obrigatórios.

## Use o agente no Copilot Chat

1. Selecione **Agent** no seletor de agentes.
2. Abra o seletor de agentes na parte inferior do Chat.
3. Selecione **Accessibility agent**.
4. Envie:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

O agente explorará o projeto e proporá alterações em componentes Astro, CSS e testes. Revise cada diff.

## Resumo e próximos passos

Você revisou um agente personalizado e o usou para implementar acessibilidade. Em seguida, [monitore e conduza o trabalho do agente][next-lesson].

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
