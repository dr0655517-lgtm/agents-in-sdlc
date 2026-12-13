---
title: "Exercício 1 - Instruções personalizadas (cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Exercício anterior: Pré-requisitos][previous-lesson] · [Próximo exercício: Copilot cloud agent →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisa ser executada de uma maneira específica ou há informações que o Copilot deve conhecer, esse contexto precisa estar acessível. Os [arquivos de instruções][instruction-files] permitem fornecer essa orientação sobre geração de código.

Neste exercício, você vai:

- explorar como contexto específico do projeto, padrões de código e documentação chegam ao Copilot por meio de instruções do repositório e arquivos com escopo por caminho;
- adicionar um novo padrão global em `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente das trilhas do VS Code e da CLI, aqui não faremos uma comparação lado a lado em tempo real. O Copilot cloud agent trabalha de forma assíncrona em GitHub issues, e o impacto das instruções aparecerá quando você revisar os pull requests gerados pelo agente.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem diretrizes para suas práticas de desenvolvimento:

- a camada de dados deve ter testes unitários;
- a interface deve usar tema escuro e aparência moderna;
- o código deve incluir documentação TSDoc;
- cada arquivo deve começar com um bloco de comentários que descreva seu propósito.

### Tipos de instruções

- `.github/copilot-instructions.md` fornece informações a todas as solicitações feitas ao repositório;
- `.github/instructions/*.instructions.md` fornece orientações para linguagens, tipos de arquivo ou tarefas específicas.

O arquivo global deve conter contexto amplo sobre a pilha técnica, a estrutura do projeto e os padrões de código. Arquivos com escopo por caminho devem ser usados para unit tests, componentes Astro, camada de dados e outras tarefas específicas.

> [!NOTE]
> O Copilot Chat, o Copilot CLI e o Copilot cloud agent podem usar arquivos de instruções quando geram código. Consulte o [suporte a instruções personalizadas][custom-instructions-support] para formatos disponíveis em cada ambiente.

## Explore as instruções do projeto

1. Abra `.github/copilot-instructions.md`.
2. Revise seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions` e explore os arquivos de Astro, Drizzle, testes e outras tarefas.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`. No exemplo `**/*.test.ts`, as instruções se aplicam aos testes TypeScript.
5. Abra `.github/instructions/drizzle.instructions.md` e observe como ele aponta para outros arquivos e exemplos.

## Adicione um novo padrão ao repositório

Crie uma branch e edite `.github/copilot-instructions.md`:

```bash
git checkout -b custom-instructions-cloud
```

Na seção **Code formatting requirements**, adicione:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Salve o arquivo.

## Faça commit, push e merge da atualização

O cloud agent lerá as instruções a partir da branch indicada pela issue. Depois que o código for revisado, faça:

```bash
git add .github/copilot-instructions.md
git commit -m "Add doc comment and file-header standards to copilot instructions"
git push -u origin custom-instructions-cloud
```

Abra um pull request da branch `custom-instructions-cloud` para `main` e faça o merge. O agente de nuvem usará essas instruções ao trabalhar nas próximas issues.

## Resumo e próximos passos

Você explorou como arquivos de instruções fornecem contexto ao Copilot e adicionou um padrão global ao repositório. No próximo exercício, atribuirá sua primeira issue ao Copilot cloud agent.

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
