---
title: "Lição 4 - Oriente o Copilot com instruções personalizadas"
description: "Explore instruções do repositório, adicione um padrão de documentação e aplique-o ao código da filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser feita de uma maneira específica, essa orientação deve estar disponível ao Copilot. Os [arquivos de instruções][instruction-files] descrevem não apenas *o que* você quer criar, mas *como* o código deve ser estruturado. Agora que a filtragem está pronta, você explorará as instruções usadas pelo Copilot, adicionará um padrão de documentação e o aplicará ao código.

Nesta lição, você vai:

- explorar como instruções do repositório e arquivos de instruções com escopo por caminho chegam ao agente;
- atualizar o arquivo de instruções para garantir a adoção dos padrões de código;
- observar o efeito dos arquivos de instruções no código.

## Cenário

Como em toda boa empresa de desenvolvimento, a Tailspin Toys tem diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- comentários devem explicar a intenção e decisões não óbvias, em vez de repetir o código;
- funções exportadas em `db/` e `src/lib/` devem documentar objetivo, parâmetros e valores de retorno com TSDoc/JSDoc, incluindo um argumento `db` injetável quando aplicável;
- componentes Astro reutilizáveis devem documentar seus contratos de `Props`, e os comentários devem permanecer atuais quando o código relacionado mudar;
- as orientações existentes de formatação e lint devem ser preservadas.

Os arquivos de instruções garantem que o Copilot tenha as informações necessárias para seguir essas práticas.

## Arquivos de instruções

Arquivos de instruções permitem fornecer contexto e preferências ao Copilot. Existem dois tipos:

- `.github/copilot-instructions.md`, enviado ao Copilot em **cada** solicitação feita ao repositório;
- `.github/instructions/*.instructions.md`, que fornecem diretrizes para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> Outros formatos e níveis de suporte variam conforme o ambiente. Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support].

## Explore os arquivos de instruções deste projeto

1. Retorne ao Codespace.
2. No editor do Codespaces, abra `.github/copilot-instructions.md`.
3. Examine o arquivo, observando a descrição do projeto e as orientações de código. Essas instruções se aplicam a todas as interações com o Copilot neste repositório.
4. Abra `.github/instructions` e explore os arquivos. Eles incluem instruções para Astro, a camada de dados Drizzle, testes e muito mais.
5. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo`, que define um glob para determinar quais arquivos recebem essas instruções.
6. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outros arquivos de instruções e exemplos do projeto.

## Atualize as instruções conforme a orientação da equipe

1. Em `.github/copilot-instructions.md`, localize a seção **Code formatting guidance**, próxima da linha 35.
2. Adicione o seguinte como último item:

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

O arquivo será salvo automaticamente.

## Use a orientação atualizada

O Copilot CLI carrega as instruções do repositório quando uma conversa é iniciada. Depois de salvar as instruções atualizadas, saia e retome a conversa da filtragem para que o Copilot use a nova orientação sem perder o contexto.

1. Se a conversa ainda estiver aberta, digite `/exit` para fechá-la.
2. Na raiz do repositório, na branch `game-filters-cli`, retome a conversa:

   ```bash
   copilot --resume
   ```

3. Quando solicitado, selecione a conversa da filtragem e confirme que a branch `game-filters-cli` está ativa.
4. Peça ao Copilot para aplicar a orientação atualizada:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

5. Digite `/diff` e revise os arquivos TypeScript alterados. Observe os comentários TSDoc recém-gerados e confirme que explicam corretamente o código.

## Resumo e próximos passos

Você explorou como o Copilot CLI recebe contexto dos arquivos de instruções e aplicou um novo padrão ao recurso. Em seguida, [personalize e execute a skill reutilizável quality-checks][next-lesson].

## Recursos

- [Adicionar instruções personalizadas ao Copilot CLI][instruction-files]
- [Suporte a instruções personalizadas][custom-instructions-support]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [Awesome Copilot — uma coleção de arquivos de instruções e outros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
