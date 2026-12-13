---
title: "Lição 3 - Modos de agente: Plan e Autopilot"
description: "Use o Plan para concordar com uma abordagem, o Autopilot para criar a filtragem a partir de uma issue e o modo Interactive para revisar o resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Começamos adicionando um recurso pequeno ao projeto. Alterações maiores exigem um processo mais robusto. Felizmente, o GitHub Copilot CLI foi criado para funcionar com o fluxo existente de uma organização, ajudando a construir as coisas certas da maneira correta. Esta é a primeira de várias lições em que você seguirá um processo típico de desenvolvimento orientado por agentes: começará por uma issue, definirá o recurso, validará o código e o comportamento e, por fim, fará o merge no projeto.

> [!NOTE]
> Você usará a mesma conversa e branch ao avançar pelo fluxo do recurso. Normalmente, haveria branches ou PRs diferentes para diferentes tipos de arquivos, mas aqui simplificaremos para manter o foco nos conceitos principais.

Nesta lição, você vai:

- iniciar uma nova conversa do Copilot a partir de uma issue do GitHub;
- definir os requisitos no modo Plan;
- implementar o recurso no modo Autopilot;
- revisar o código;
- validar o recurso manualmente em um navegador encaminhado.

À medida que continuar, atualizará as instruções do repositório, personalizará a skill existente `quality-checks`, adicionará validação por MCP, criará um agente de QA e abrirá a PR do recurso.

## Cenário

O catálogo da Tailspin Toys está crescendo, e os visitantes precisam restringir os jogos por categoria e editora. A issue do backlog descreve o recurso, mas detalhes como a combinação de categorias exigem concordância antes da implementação. Você usará o modo Plan para resolver essas decisões e depois autorizará uma implementação limitada no modo Autopilot.

## Fluxo de desenvolvimento

A introdução de agentes de programação com IA não altera os fundamentos. Os desenvolvedores normalmente seguem um fluxo semelhante:

1. Começar por uma issue registrada que descreva o trabalho.
2. Criar um plano do que precisa ser desenvolvido.
3. Criar e revisar o código.
4. Executar testes para validar o código.
5. Validar manualmente o novo recurso.
6. Criar um pull request (PR).
7. Depois que o código for revisado e a integração contínua passar, mesclar o código.

> [!NOTE]
> Os detalhes exatos variam conforme a equipe e a organização, mas a maioria segue uma variação desse fluxo.

Ao usar essa abordagem, você garante que o código gerado por IA atenda aos requisitos e passe pelo mesmo processo de avaliação do código escrito manualmente.

## Modos de conversa

O **modo de conversa** controla a autonomia do agente. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre os modos:

- **Interactive:** você e o agente trabalham juntos; o agente sugere alterações e aguarda sua entrada antes de continuar.
- **Plan:** o agente cria primeiro um plano e fica impedido de editar arquivos do projeto.
- **Autopilot:** o agente trabalha de forma autônoma, escrevendo código, executando testes e iterando até concluir a tarefa.

Comece no modo Plan, revise o plano e use o modo Autopilot para implementá-lo.

## Comece pela issue

Antes da filtragem, retorne ao Codespace e confirme que o repositório e o terminal estão prontos.

1. Retorne ao Codespace. Se estiver parado, reinicie-o.
2. Confirme que a PR das avaliações por estrelas foi mesclada.
3. Se o terminal não estiver aberto, pressione <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Atualize o `main` e crie uma branch para o trabalho de filtragem:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicie o Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pressione <kbd>Tab</kbd> duas vezes para abrir a guia **Issues**.
7. Pressione <kbd>A</kbd> para mostrar todas as issues.
8. Use as teclas de seta para destacar a issue **Allow users to filter games by category and publisher**.
9. Pressione <kbd>C</kbd> para adicionar a issue ao prompt e retornar à guia **Session**.

O prompt agora começa com `#7` ou um número semelhante. O `#` permite incluir uma issue ou pull request (PR) do GitHub no contexto.

## Planeje o recurso de filtragem

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar para o modo Plan. Confirme que o indicador abaixo do prompt mostra **Plan**.
2. Depois da referência à issue adicionada na etapa anterior, digite:

   ```plaintext
   Create a plan for implementing this feature.
   ```

O Copilot começa a explorar o projeto e a determinar a melhor abordagem.

3. Durante o processo, o Copilot pode fazer perguntas sobre o funcionamento da filtragem. Responda com base em suas preferências.
4. Quando o plano estiver pronto, pressione <kbd>Control</kbd>+<kbd>E</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandir o plano.
5. Percorra o plano e revise-o.
6. Peça ao Copilot para revisar qualquer parte que não corresponda às suas decisões.

## Aprove o Autopilot

Com o plano revisado, selecione **Accept plan and build on autopilot (recommended)** ou a opção equivalente da versão instalada. Confirme que o indicador do prompt mostra **Autopilot** e observe o Copilot percorrer o plano, gerar código e executar testes.

> [!NOTE]
> Aprovar pode iniciar a implementação imediatamente; revise o plano primeiro. Se o Copilot informar dependências ausentes ou conflito de porta, resolva o problema antes de considerar as verificações concluídas.

## Revise e verifique a implementação

1. Pressione <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar no modo Interactive.
2. Digite `/diff` e inspecione a implementação da filtragem e os testes.
3. Compare o resultado com a issue e com as decisões tomadas durante o planejamento.
4. Quando terminar a revisão, pressione <kbd>Esc</kbd> para sair da visualização de diff.
5. Revise a saída das verificações do projeto e peça ao Copilot para corrigir qualquer falha.

## Explore o novo recurso

1. Peça ao Copilot para iniciar o aplicativo:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Quando o Codespaces informar que a porta `4321` está disponível, selecione **Open in Browser**.
3. Teste a filtragem por categoria, por editora e pelas combinações definidas no plano.
4. Confirme o comportamento de redefinição e de resultado vazio.
5. Retorne ao Codespace e peça ao Copilot para parar o servidor de desenvolvimento.

## Resumo e próximos passos

Nesta lição, você:

- iniciou uma conversa do Copilot a partir de uma issue do GitHub;
- definiu requisitos no modo Plan;
- implementou o recurso no modo Autopilot;
- revisou o código;
- validou o recurso manualmente em um navegador encaminhado.

Em seguida, [use instruções personalizadas][next-lesson] para aprofundar como o Copilot gera código conforme práticas documentadas.

## Recursos

- [Autopilot no GitHub Copilot CLI][autopilot]
- [Referência de comandos do Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
