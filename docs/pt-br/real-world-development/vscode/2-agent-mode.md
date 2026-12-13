---
title: "Exercício 2 - Adicionar novos recursos com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Alterações simples em aplicativos podem exigir vários arquivos, testes e verificações. O modo de agente do Copilot explora o projeto, identifica os arquivos relevantes, aplica alterações coordenadas, executa tarefas e corrige erros encontrados.

Neste exercício, você vai aprender como:

- o modo de agente explora o projeto e implementa alterações;
- o GitHub Copilot cria recursos na interface e na camada de dados;
- revisar alterações e testes antes do merge.

> [!NOTE]
> Modo de agente e cloud agent são experiências diferentes. O modo de agente trabalha no IDE com ciclos rápidos de feedback; o cloud agent trabalha de forma assíncrona em issues e pull requests.

## Cenário

À medida que a lista de jogos cresce, os usuários precisam filtrar por categoria e editora. No exercício anterior, você criou um auxiliar de editoras; agora completará a camada de dados, a interface e os testes.

## Execute o Tailspin Toys

1. Retorne ao codespace e confirme que está em `main`.
2. Crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

3. Inicie o aplicativo:

   ```bash
   npm run dev
   ```

4. Abra o endereço exibido no terminal. Em um Codespace, o endereço será encaminhado para uma URL privada semelhante a `https://<nome-do-codespace>-4321.app.github.dev/`.

## Explore o backlog

1. No Copilot Chat, selecione **Agent**.
2. Selecione um modelo disponível, como **Claude Sonnet 4.5**.
3. Pergunte pelo backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Revise as issues geradas e priorize o recurso de filtragem.

## Revise as instruções

Abra `.github/instructions/ui.instructions.md` e observe:

- a arquitetura;
- os princípios de componentes, testabilidade e acessibilidade;
- os links para instruções de Astro, Tailwind CSS e Drizzle.

## Implemente a filtragem

São necessárias alterações em pelo menos três áreas:

- camada de dados em `src/lib/`;
- testes da filtragem;
- página de jogos e controles de interface.

No Copilot Chat:

1. Selecione **Add Context → Instructions → ui**.
2. Confirme que **Agent** está ativo.
3. Envie:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Quando solicitado, selecione **Continue** para executar testes.
5. Revise o código e os diffs gerados.
6. Na janela do navegador, teste a filtragem por categoria e editora.
7. Quando estiver satisfeito, selecione **Keep**.

> [!CAUTION]
> Sempre revise o código criado por ferramentas de IA.

## Resumo e próximos passos

Você usou o modo de agente para criar alterações coordenadas na interface, na camada de dados e nos testes. Agora, [teste o recurso com o Playwright MCP][next-lesson].

## Recursos

- [Modos Ask, Edit e Agent do Copilot][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
