---
title: "Ejercicio 4 - Supervisión y gestión de agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios pediste a Copilot que asumiera tres tareas independientes centradas en mejorar la experiencia de usuario y añadir funcionalidades. Aunque el agente en la nube está diseñado para funcionar de manera asincrónica y autónoma, supervisar estas tareas sigue siendo importante.

Hay varias herramientas disponibles para gestionar las tareas asignadas al agente en la nube, incluida [la página de agentes][agents-page] de GitHub.com. Desde este centro de control puedes ver todas las tareas con solicitudes de incorporación de cambios abiertas. Puedes explorar las operaciones realizadas e incluso dirigir una sesión en curso para ayudar a orientar el trabajo.

En esta lección podrás:

- explorar la página de agentes para supervisar las tareas del agente en la nube,
- dirigir una sesión activa para solicitar funcionalidades adicionales.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo considera que sería un buen momento para añadir también un modo claro. Como ya se están actualizando los estilos y añadiendo controles de cambio, parece lógico incluir esta funcionalidad. Quieres dirigir el trabajo del agente para que añada tanto el modo claro como el de alto contraste.

## Revisa las tareas del agente de GitHub Copilot en la nube

Veamos el estado actual de todas las tareas asignadas al agente en la nube.

1. Navega hasta la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas, tanto en el panel principal como en el lateral. Deberías ver las tareas asignadas a Copilot, incluidos:
   - Actualizar la documentación del código.
   - Generar API para modificar juegos.
   - Añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las tareas realizadas por Copilot, que pueden incluir:
   - Crear una copia del código del repositorio.
   - Preparar el entorno de Copilot.
   - Configurar servidores MCP.
   - Ejecutar distintos pasos para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos pueden variar según el estado del trabajo de Copilot y el enfoque utilizado.

4. También observa el panel de solicitudes de incorporación de cambios situado a la derecha para supervisar la PR y los archivos modificados.

## Dirige el agente en la nube

Ahora que has visto las tareas activas, pediremos a Copilot que incluya el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual del trabajo.

    ![Sesión de accesibilidad en Mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos hasta que indique que ha terminado la configuración y ha iniciado el trabajo.
3. En el diálogo **Steer active session while Copilot is working**, añade esta indicación:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de la tarea del agente en la nube con el diálogo de dirección resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Presiona <kbd>Enter</kbd> para enviar la indicación.
5. Observa cómo Copilot reconoce la indicación y la incorpora a su flujo.

## Deja que Copilot haga su trabajo

Como antes, ¡Copilot se pondrá a trabajar en la tarea actualizada! Incorporará la nueva solicitud a su flujo después de completar el paso concreto que estaba ejecutando cuando enviaste el mensaje.

Esta tarea tardará varios minutos, así que puedes aprovechar para reflexionar sobre todo lo que has aprendido.

## Resumen y próximos pasos

Esta lección presentó la página de agentes de Copilot, tu centro de control para supervisar y orientar las tareas del agente de Copilot en la nube. Desde este entorno puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso.

Has aprendido a:

- utilizar Mission control y la página de agentes para supervisar las tareas.
- redirigir una sesión en curso para solicitar funcionalidades adicionales.

Mientras Copilot completa el trabajo de accesibilidad, pasaremos a [iterar sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
