---
title: "Ejercicio 5 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando ejecutas GitHub Copilot en el modo agente, trabaja de forma autónoma: explora el código base, propone cambios, edita archivos y ejecuta comandos. Como este trabajo ocurre en tu equipo en tiempo real, Copilot Chat de VS Code ofrece una vista continua de cada llamada a herramientas y cada edición. Puedes revisar cada diff en línea, aceptar o rechazar cambios individuales y dirigir la conversación con mensajes de seguimiento.

En este ejercicio podrás:

- supervisar el trabajo del agente de accesibilidad en tiempo real,
- revisar y aceptar las ediciones propuestas,
- dirigir la sesión durante su ejecución para añadir un modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad utilizado en [el Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras el trabajo está en curso, el equipo de diseño solicita un modo claro para quienes encuentran demasiado oscuro el tema predeterminado. En lugar de iniciar una conversación nueva, dirigirás la sesión existente para ampliar el trabajo.

## Supervisa el progreso de Copilot

Copilot Chat muestra cada paso del agente: archivos explorados, comandos ejecutados y ediciones propuestas. Cada edición aparece en línea con controles **Keep** y **Undo**.

1. Vuelve a la vista de Copilot Chat del Ejercicio 4.
2. Mientras el agente trabaja, revisa las llamadas a herramientas y las ediciones.
3. Cuando el agente proponga una edición, revisa el diff:
   - Selecciona **Keep** para aceptar el cambio.
   - Selecciona **Undo** para revertirlo y permitir otro intento.
4. Utiliza el indicador **Files changed** para ver todos los archivos modificados durante la sesión.

> [!NOTE]
> Si una llamada a herramientas solicita permiso, el agente mostrará una petición **Allow**. Aprueba solo los comandos que estés dispuesto a autorizar.

5. Espera a que el agente termine de implementar el modo de alto contraste y lea el resumen final.

## Dirige al agente para añadir el modo claro

Ahora que el modo de alto contraste está listo, ampliarás la misma conversación para añadir un modo claro. Al continuar en la misma sesión, el agente conserva el contexto previo.

1. En Copilot Chat, envía la siguiente indicación:

    ```plaintext
    ¡Buen trabajo! Ahora añade un control de modo claro junto al control de alto contraste. El modo claro debe seguir el mismo patrón: conservarse mediante el almacenamiento local y estar disponible en la misma zona de la interfaz. La persona usuaria debe poder activar el modo de alto contraste y el modo claro de forma independiente.
    ```

2. El agente retomará el trabajo, revisará los cambios realizados y propondrá las adiciones necesarias.
3. Revisa cada edición, igual que hiciste con el modo de alto contraste.
4. Si el agente toma una dirección que no deseas, deténlo con el botón **Stop** y envía una indicación de aclaración.

> [!TIP]
> Dirigir una sesión activa es más rápido que empezar de nuevo. Utiliza indicaciones de seguimiento para pedir ajustes, corregir el enfoque o ampliar el alcance.

## Revisa el conjunto de cambios

Antes de confirmar el trabajo, realiza una revisión rápida de todos los archivos modificados.

1. Abre la vista **Source Control** de VS Code.
2. Revisa la lista completa de archivos modificados.
3. Abre algunos archivos y examina los diff. Confirma que los patrones de accesibilidad del agente personalizado están presentes: atributos ARIA, navegación con teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios.

## Resumen y próximos pasos

Has utilizado el modo agente de Copilot Chat para supervisar y dirigir una sesión activa: has revisado cada edición, aceptado o rechazado cambios y enviado indicaciones de seguimiento.

En esta lección has explorado:

- cómo supervisar el trabajo del agente en tiempo real,
- cómo aceptar o rechazar ediciones individuales,
- cómo dirigir una sesión durante su ejecución.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Utilizar el modo agente][agent-mode]

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
