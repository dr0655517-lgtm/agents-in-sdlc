---
title: "Lição 6 - Validar a funcionalidade com Playwright MCP"
description: "Configure ou inspecione o Playwright MCP no Copilot CLI e use-o para explorar o recurso de filtragem em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Escrever código é apenas uma parte do trabalho. Também é necessário trabalhar com dados, serviços externos e automatizar tarefas. É nesse contexto que os servidores MCP são usados: eles permitem que o Copilot vá além dos recursos integrados à CLI e use ferramentas adicionais.

Nesta lição, você vai:

- entender o que é Model Context Protocol (MCP) e como o Copilot CLI o utiliza;
- adicionar o servidor MCP do Playwright, caso ele ainda não esteja disponível;
- pedir ao agente para controlar um navegador e explorar o recurso de filtragem.

## Cenário

Embora testes unitários e testes de ponta a ponta sejam importantes, validar uma interface exige interação real. Você quer permitir que o Copilot use o site como um usuário para automatizar a validação e aumentar a confiança de que as alterações funcionam como esperado.

## O que é MCP?

O [Model Context Protocol (MCP)][mcp-blog-post] permite que agentes de IA se comuniquem com ferramentas e serviços externos em tempo real. Isso oferece acesso a informações atuais e permite executar ações em seu nome.

Essas ferramentas são disponibilizadas por meio de um servidor MCP, que atua como ponte entre o agente e os serviços externos. Alguns servidores populares são:

- o [GitHub MCP Server][github-mcp], que fornece acesso a APIs para gerenciar repositórios, issues e pull requests;
- o [Playwright MCP Server][playwright-mcp-server], que fornece recursos de automação de navegador com Playwright.

O GitHub mantém um [registro MCP][mcp-registry] para facilitar a descoberta de servidores. Antes de usar um servidor, revise seu código-fonte, confirme o editor e considere as implicações de segurança.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência do projeto.

## Adicione o servidor MCP do Playwright

Se o Playwright MCP ainda não estiver disponível, adicione-o para que o Copilot possa interagir com o site como um usuário.

1. Retorne ao Codespace.
2. Abra o diálogo de adição de servidor MCP digitando:

   ```plaintext
   /mcp add
   ```

3. Em name, digite `playwright` e pressione <kbd>Tab</kbd>.
4. Confirme o tipo de servidor **STDIO** com <kbd>Enter</kbd>.
5. Cole o seguinte em **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pressione <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para salvar.
7. Pressione <kbd>Esc</kbd> para sair do diálogo.

## Peça ao Copilot para explorar o recurso

1. Use este prompt:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

O Copilot iniciará o aplicativo, usará o Playwright para interagir com o site, interromperá o servidor e fornecerá um relatório. Não é necessário mencionar o MCP explicitamente em todos os casos, pois o Copilot normalmente decide quando usar uma ferramenta disponível.

## Resumo e próximos passos

Nesta lição, você:

- aprendeu o que é MCP e como o Copilot CLI o utiliza;
- adicionou o servidor MCP do Playwright;
- pediu ao agente para controlar um navegador e explorar a filtragem.

Em seguida, [crie um agente personalizado de QA][next-lesson].

## Recursos

- [O que é MCP?][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Adicionar servidores MCP ao Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
