---
title: "Exercício 5 - Monitoramento e gerenciamento de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo de agente, o Copilot trabalha de forma autônoma no IDE: explora o código, edita arquivos, executa comandos e mostra cada passo no Copilot Chat. Você pode revisar diffs, aceitar ou desfazer alterações e enviar prompts de acompanhamento.

Neste exercício, você vai:

- monitorar o trabalho do agente de acessibilidade;
- revisar e aceitar edições;
- conduzir a sessão para adicionar um modo claro.

## Cenário

O agente está implementando o modo de alto contraste. Enquanto o trabalho ocorre, a equipe pede também um modo claro. Em vez de começar uma conversa nova, você adicionará o requisito à sessão atual.

## Monitore o progresso

1. Retorne ao Copilot Chat do exercício anterior.
2. Observe arquivos explorados, comandos executados e edições propostas.
3. Para cada diff:
   - selecione **Keep** para aceitar;
   - selecione **Undo** para desfazer;
   - use **Files changed** para revisar o conjunto completo.
4. Aguarde o agente terminar o modo de alto contraste.

> [!NOTE]
> Se uma chamada de ferramenta exigir aprovação, revise o comando antes de selecionar **Allow**.

## Adicione o modo claro

Envie este prompt de acompanhamento:

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

Revise os novos diffs. Use **Keep** ou **Undo** em cada alteração. Se o agente seguir uma direção incorreta, use **Stop** e envie uma instrução corretiva.

## Revise o conjunto de alterações

1. Abra a visualização **Source Control** no VS Code.
2. Revise todos os arquivos alterados.
3. Confira componentes Astro, estilos, testes e padrões de acessibilidade: atributos ARIA, navegação por teclado, HTML semântico e persistência em local storage.
4. Quando estiver satisfeito, prepare e faça o commit das alterações.

## Resumo e próximos passos

Você monitorou e conduziu uma sessão em andamento, revisando cada edição e enviando prompts adicionais sem perder contexto.

No [próximo exercício][next-lesson], você publicará o trabalho de acessibilidade como pull request e revisará as alterações.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Uso do modo de agente][agent-mode]

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
