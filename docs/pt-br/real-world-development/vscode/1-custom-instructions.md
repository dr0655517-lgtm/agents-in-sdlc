---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Exercício anterior: Pré-requisitos][previous-lesson] · [Próximo exercício: modo de agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] informam ao Copilot não apenas *o que* deve ser criado, mas *como* o código deve ser estruturado.

Neste exercício, você vai:

- explorar instruções do repositório e arquivos com escopo por caminho;
- gerar o primeiro conjunto de dados da filtragem com as instruções atuais;
- adicionar um padrão global em `.github/copilot-instructions.md`;
- repetir o mesmo prompt e observar o efeito;
- fazer commit das instruções e da primeira parte da filtragem.

> [!CAUTION]
> O código gerado pode variar entre execuções. O Copilot é probabilístico; o objetivo é observar a tendência após atualizar as instruções, não obter o mesmo texto.

## Arquivos de instruções

A Tailspin Toys possui diretrizes que incluem testes unitários na camada de dados, interface em tema escuro, comentários TSDoc e cabeçalhos de arquivo.

Há dois tipos principais:

- `.github/copilot-instructions.md`, enviado ao Copilot em todas as solicitações do repositório;
- `.github/instructions/*.instructions.md`, usados para linguagens, tipos de arquivo ou tarefas específicas.

## Explore os arquivos do projeto

1. Abra `.github/copilot-instructions.md` e revise suas seções.
2. Abra `.github/instructions` e explore arquivos para Astro, Drizzle, testes e mais.
3. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
4. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outros arquivos e exemplos.

> [!NOTE]
> A seção **Code formatting requirements** ainda não exige documentação no código. Você adicionará essa regra nas próximas etapas.

## Crie uma branch

```bash
git checkout -b custom-instructions
```

## Gere o primeiro auxiliar

1. Abra o painel do Copilot Chat e selecione **New Chat**.
2. Selecione **Agent** no seletor de agentes.
3. Abra `src/lib/publishers.ts`.
4. Envie:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Revise o helper gerado e confirme que ele usa a convenção de dados definida no repositório.
6. Observe se os comentários TSDoc e o cabeçalho do arquivo estão ausentes.

## Adicione o novo padrão

1. Abra `.github/copilot-instructions.md`.
2. Na seção **Code formatting requirements**, adicione:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. Salve o arquivo.

## Repita o prompt

Inicie uma nova conversa e envie novamente o mesmo prompt. O novo código deve começar com um bloco de comentário e incluir comentários TSDoc semelhantes a estes:

```typescript
/**
 * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
 * Provides functions to retrieve publisher information from the database.
 */

/**
 * Returns a list of all publishers with their id and name.
 *
 * @param db - The Drizzle database client.
 * @returns A promise that resolves to an array of publisher objects.
 */
```

O código de exemplo pode variar, mas deve seguir o novo padrão.

## Faça commit e abra uma PR

1. Verifique as alterações:

   ```bash
   git status
   ```

2. Faça o commit:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   git push -u origin custom-instructions
   ```

3. No Copilot Chat, peça ao agente para encontrar a issue relacionada às instruções e criar uma PR que feche essa issue.
4. Revise a PR e faça o merge no `main`.
5. Retorne ao `main` local e execute `git pull`.

## Resumo e próximos passos

Você viu como instruções personalizadas alteram o comportamento do Copilot e criou a primeira parte da funcionalidade de filtragem. No próximo exercício, usará o modo de agente para implementar o recurso.

## Recursos

- [Arquivos de instruções para o GitHub Copilot][instruction-files]
- [Suporte a instruções personalizadas][custom-instructions-support]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[awesome-copilot]: https://github.com/github/awesome-copilot
