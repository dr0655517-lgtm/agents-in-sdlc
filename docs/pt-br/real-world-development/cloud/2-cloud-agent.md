---
title: "Exercício 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Instruções personalizadas][previous-lesson] |
|:--|

Dívidas técnicas podem incluir problemas de segurança não resolvidos, código legado ou recursos atrasados no backlog. O GitHub Copilot cloud agent pode trabalhar nessas tarefas de forma assíncrona e criar um pull request em rascunho para revisão humana.

Neste exercício, você vai:

- personalizar o ambiente usado para gerar código;
- atribuir issues ao Copilot;
- compreender a importância de requisitos claros;
- executar tarefas em segundo plano enquanto revisa o resultado.

## Cenários

A Tailspin Toys precisa atualizar sua documentação e melhorar a descoberta de jogos. Uma issue pode pedir comentários TSDoc em todas as funções exportadas; outra pode solicitar uma seção de jogos relacionados na página de detalhes.

Ambas são tarefas adequadas para delegar ao cloud agent. Ele poderá trabalhar em segundo plano enquanto você realiza outras atividades.

## Apresentando o cloud agent

O [GitHub Copilot cloud agent][copilot-agents] funciona em segundo plano e pode trabalhar de maneira semelhante a um desenvolvedor humano. Ao atribuir uma issue, o Copilot cria um pull request em rascunho, prepara um ambiente e começa a tarefa. Você pode acompanhar a sessão durante ou após sua execução.

## Requisitos bem definidos

Mesmo tarefas simples podem conter complexidade. Defina o objetivo, os limites e os critérios de conclusão para o agente. Trate-o como um parceiro de programação e comece por etapas pequenas.

## Revise as instruções do repositório

Antes de atribuir trabalho, revise:

- `.github/copilot-instructions.md`, especialmente a seção **Code standards**;
- `.github/instructions/unit-tests.instructions.md`, observando o frontmatter `applyTo` com `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation`, observe comentários TSDoc, convenções de TypeScript e cabeçalhos de arquivo no pull request gerado.

## Ambiente de desenvolvimento

O cloud agent usa GitHub Actions em seu ambiente. O fluxo `.github/workflows/copilot-setup-steps.yml` prepara Node.js, dependências npm, navegadores Playwright e o banco SQLite:

```yaml
name: "Copilot Setup Steps"
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

## Adicione documentação

1. No github.com, abra a guia **Issues** e selecione **New issue**.
2. Crie uma issue em branco com o título `Code lacks documentation`.
3. Use esta descrição:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

4. Selecione **Assign to Copilot** na barra lateral.
5. Aguarde o pull request aparecer e revise o progresso na sessão do agente.

![Atribuindo o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

## Adicione jogos relacionados

Em outra issue, solicite:

- um auxiliar de acesso a dados em `src/lib/` que retorne jogos da mesma categoria, excluindo o jogo atual;
- uma seção **Related games** na página de detalhes;
- tratamento para nenhum jogo relacionado;
- testes unitários para o auxiliar;
- execução de todos os testes antes da criação da PR.

Atribua essa issue ao cloud agent e volte a atenção para outra atividade enquanto o agente trabalha.

## Resumo e próximos passos

O cloud agent permite delegar tarefas assíncronas, de dívida técnica ou novos recursos. Depois, você pode revisar o resultado e iterar por meio de comentários no pull request. No próximo exercício, usará agentes personalizados.

## Recursos

- [Sobre o Copilot cloud agent][copilot-agents]
- [Atribuir GitHub issues ao Copilot][assign-issue]
- [Melhores práticas de configuração do cloud agent][cloud-agent-best-practices]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
