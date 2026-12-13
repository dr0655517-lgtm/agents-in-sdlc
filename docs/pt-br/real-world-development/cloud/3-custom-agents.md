---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Agentes personalizados][custom-agents-concept] permitem criar assistentes de IA especializados para tarefas ou áreas específicas do fluxo de desenvolvimento. Cada agente é definido por um arquivo Markdown em `.github/agents`. Ele pode codificar instruções, padrões de código e conhecimento especializado reutilizável.

O agente pode ser voltado a acessibilidade, segurança, testes ou outra área. Assim como skills são ferramentas reutilizáveis, um agente personalizado é o profissional que orquestra essas ferramentas.

## Cenário

A Tailspin Toys quer garantir que sua plataforma seja acessível. O feedback recente indica que o tema escuro atual tem contraste insuficiente. A equipe pediu um modo de alto contraste que o usuário possa ativar e desativar.

## Revise o agente de acessibilidade

O repositório já contém um agente de acessibilidade em `.github/agents/accessibility.md`.

1. Retorne ao codespace.
2. Abra `.github/agents/accessibility.md`.
3. Revise os campos obrigatórios `name` e `description` no frontmatter.
4. Examine responsabilidades principais, melhores práticas de acessibilidade, exemplos HTML/CSS/JavaScript e armadilhas comuns.

## Crie e atribua uma issue

1. No repositório, abra **Issues** e selecione **New issue**.
2. Selecione **Blank issue**.
3. Use o título `Add high contrast mode to website`.
4. Use a descrição:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Selecione **Create**.
6. Em **Assign to Copilot**, selecione o **Accessibility agent**.
7. Confirme a atribuição. O Copilot começará a trabalhar em segundo plano.

## Resumo e próximos passos

Você revisou agentes personalizados e atribuiu uma tarefa especializada ao agente de acessibilidade. Em seguida, [monitore e conduza a sessão do agente][next-lesson].

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar agentes personalizados em uma organização][org-custom-agents]
- [Preparar agentes personalizados em uma empresa][enterprise-custom-agents]

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
