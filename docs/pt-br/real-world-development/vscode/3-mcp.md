---
title: "Exercício 3 - Testar o recurso com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Exercício anterior: modo de agente][previous-lesson] · [Próximo exercício: agentes personalizados →][next-lesson]

Antes de abrir um pull request, confirme que o recurso funciona no navegador. Neste exercício, você conectará o **servidor MCP do Playwright** e permitirá que o Copilot teste a funcionalidade em um navegador real.

Você vai:

- aprender o que é Model Context Protocol (MCP);
- adicionar o Playwright MCP ao workspace;
- pedir ao Copilot para testar a filtragem;
- publicar a branch e abrir uma PR.

## O que é MCP?

O Model Context Protocol (MCP) permite que agentes de IA usem ferramentas e serviços externos. Um servidor MCP atua como ponte entre o agente e essas ferramentas.

![Diagrama do modo de agente e das ferramentas fornecidas por servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

Servidores populares incluem o [GitHub MCP Server][github-mcp-server], para repositórios e issues, e o [Playwright MCP Server][playwright-mcp-server], para automação de navegador.

> [!CAUTION]
> Trate servidores MCP como dependências. Revise o código-fonte, confirme o editor e considere os riscos de segurança antes de conceder acesso.

## Revise a configuração MCP

O arquivo `.vscode/mcp.json` define os servidores disponíveis no workspace.

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

O servidor `github` já vem configurado no template e permite ao Copilot acessar o backlog.

## Adicione o Playwright MCP

Adicione o servidor `playwright` ao arquivo:

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

Salve o arquivo. Selecione **Start** acima da entrada `playwright` e confirme que confia no servidor.

## Teste a filtragem

Com o aplicativo em execução em `http://localhost:4321`, envie ao Copilot:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Revise o relatório contra os critérios da issue. Se algo estiver incorreto, peça ao agente para corrigir antes da PR.

## Publique a branch

1. No painel **Source Control**, revise as alterações.
2. Selecione **+** para preparar os arquivos.
3. Gere uma mensagem de commit.
4. Selecione **Publish** para enviar a branch.

## Crie o pull request

1. No Copilot Chat, selecione **New Chat**.
2. Confirme que **Agent** está selecionado.
3. Envie:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Quando solicitado, autentique-se no GitHub.
5. Abra a PR criada e revise-a, mas não faça o merge neste exercício.

## Resumo e próximos passos

Você configurou o Playwright MCP, testou a filtragem em um navegador e abriu uma PR. Em seguida, [crie um agente personalizado][next-lesson] para tarefas focadas, como revisões de acessibilidade.

## Recursos

- [O que é MCP][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
