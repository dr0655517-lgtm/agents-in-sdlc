---
title: "Lição 9 - Comandos de barra no GitHub Copilot CLI"
description: "Explore comandos de barra para gerenciar contexto, selecionar modelos, compartilhar sessões e delegar opcionalmente ao agente de nuvem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como toda boa ferramenta de linha de comando, o GitHub Copilot CLI inclui muitos comandos de barra. Eles disponibilizam recursos avançados, informações internas e opções de configuração. Você já usou `/diff`, `/mcp`, `/skills`, `/agent` e `/pr`. Agora veremos alguns outros úteis.

Nesta lição, você vai:

- usar `/context` e `/compact` para entender como o Copilot gerencia o contexto da conversa;
- usar `/model` para explorar os modelos disponíveis;
- aprender como `/share` exporta ou compartilha uma sessão;
- conhecer comandos opcionais para trabalho paralelo, worktrees e delegação ao agente de nuvem.

## Explore o contexto do Copilot CLI

Em tarefas maiores, a janela de contexto do modelo pode se aproximar do limite. O Copilot CLI compacta a conversa automaticamente quando necessário e permite inspecionar ou compactar o contexto manualmente.

1. Retorne ao Codespace e, se necessário, inicie o Copilot CLI na raiz do repositório.
2. Digite:

   ```plaintext
   /context
   ```

3. Observe o modelo, o uso atual de tokens e como o contexto é dividido entre instruções do sistema, ferramentas, mensagens e espaço livre.
4. Compacte a conversa:

   ```plaintext
   /compact
   ```

5. Digite `/context` novamente e compare o resultado.

> [!NOTE]
> Use `/compact` quando quiser escolher o momento da compactação. Use `/clear` ou `/new` ao mudar para uma tarefa não relacionada e iniciar uma conversa limpa.

## Escolha seu modelo

1. Digite:

   ```plaintext
   /model
   ```

2. Explore os modelos disponíveis e as informações de uso.
3. Mantenha o modelo atual, selecione outro ou pressione <kbd>Esc</kbd> para fechar a lista.

## Compartilhe uma sessão

A `/share` pode exportar uma sessão para um arquivo Markdown ou HTML, criar um link compartilhável ou publicar um gist no GitHub.

1. Digite `/help` e revise as opções de `/share` da sua versão.
2. Escolha o destino adequado, como `/share file` para uma exportação Markdown local.
3. Revise o conteúdo exportado antes de enviá-lo ou publicá-lo. Exports de sessão podem incluir prompts, respostas e detalhes do projeto.

Não publique conteúdo de repositório ou conversa que sua equipe não pretenda compartilhar.

## Opcional: escale ou delegue

O workshop principal já está concluído. O Copilot CLI também oferece comandos para tarefas maiores:

- `/fleet` divide subtarefas independentes entre subagentes e executa-as em paralelo;
- `/worktree` cria uma worktree Git isolada;
- `/delegate` envia uma tarefa ao [Copilot cloud agent][about-cloud-agent], que trabalha de forma assíncrona e pode abrir um pull request.

Esses comandos são opcionais porque podem criar worktrees ou trabalho remoto adicional. Comece uma tarefa nova e bem definida e revise o resultado pelo fluxo normal. Para aprofundar o trabalho assíncrono, continue no [workshop do cloud agent][cloud-workshop].

## Resumo e próximos passos

Nesta lição, você:

- usou `/context` e `/compact` para explorar o gerenciamento de contexto;
- usou `/model` para explorar modelos;
- aprendeu como `/share` exporta ou compartilha uma sessão;
- conheceu comandos para trabalho paralelo, worktrees e delegação ao agente de nuvem.

[Finalize sua jornada revisando o que aprendeu][next-lesson] e os próximos passos.

## Recursos

- [Referência de comandos do Copilot CLI][cli-reference]
- [Gerenciamento de contexto no Copilot CLI][context-management]
- [Sobre o Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
