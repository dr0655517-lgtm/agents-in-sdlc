---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Son muy pocas las organizaciones que no tienen deuda técnica. Puede tratarse de incidencias de seguridad pendientes, código heredado que necesita actualizaciones o solicitudes de funcionalidades que llevan mucho tiempo en la lista porque nunca había tiempo para implementarlas. El agente de GitHub Copilot en la nube puede realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando termina, crea una solicitud de incorporación de cambios en borrador lista para que la revise una persona desarrolladora. Esto permite delegar tareas tediosas y acelerar el proceso de desarrollo, para que puedas centrarte en aspectos de mayor alcance.

Con el agente de Copilot en la nube explorarás:

- cómo personalizar el entorno de generación de código,
- cómo garantizar que las operaciones se realizan de forma segura,
- la importancia de definir bien el alcance de las incidencias,
- cómo asignar incidencias a Copilot.

## Escenarios

Tailspin Toys tiene cierta deuda técnica que quiere resolver. Las personas contratistas que crearon la primera versión dejaron el estado de la documentación lejos de ser óptimo: de hecho, prácticamente no existe. Como primer paso, quieren que se añadan comentarios de documentación TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño quiere mejorar el descubrimiento de juegos. Quiere que la página de detalles de cada juego muestre juegos relacionados, es decir, otros títulos de la misma categoría, para que las personas puedan seguir navegando. No necesitan una implementación pulida; quieren algo utilizable para realizar pruebas de aceptación de la experiencia de usuario. Esta es una funcionalidad bloqueante, aunque hay otras incidencias con mayor prioridad.

Ambos son ejemplos de tareas que pueden posponerse fácilmente y que son adecuadas para asignar al agente de Copilot en la nube. El agente podrá trabajar de forma asincrónica, permitiéndote centrarte en otras tareas y revisar después el trabajo de Copilot.

## Presentación del agente de GitHub Copilot en la nube

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, de forma similar a una persona desarrolladora. Al igual que con una persona desarrolladora, puedes asignar una [incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Al asignarla, Copilot crea una solicitud de incorporación de cambios en borrador para seguir el progreso, prepara un entorno y comienza a trabajar. Puedes explorar su sesión mientras está en curso o después de completarla. Cuando esté lista para revisión, te mencionará en la solicitud de incorporación de cambios.

## La importancia de instrucciones bien acotadas

No existe una magia en GitHub Copilot: no puedes saltarte el proceso de pensamiento. Incluso las operaciones aparentemente sencillas adquieren complejidad al analizar sus detalles, así que [define con cuidado el alcance de las tareas para el agente en la nube][cloud-agent-best-practices]. Trátalo como a una persona de programación por parejas con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian con la incorporación de IA generativa.

## Instrucciones personalizadas de este repositorio

Los ejercicios anteriores presentaron las instrucciones personalizadas y cómo orientan a Copilot. Si ya has completado un ejercicio de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción. Si no, este es un buen momento para echarle un vistazo. Antes de asignar trabajo al agente en la nube, consulta los archivos de instrucciones incluidos en el repositorio para observar después su efecto.

Abre los siguientes archivos en la interfaz web de GitHub o en un codespace:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas de convenciones TypeScript y comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation` a Copilot en la siguiente sección, observa la solicitud de incorporación de cambios resultante: los comentarios TSDoc, las convenciones TypeScript y los encabezados de archivo proceden de estos archivos de instrucciones.

## Configura el entorno de desarrollo del agente en la nube

Crear código requiere un entorno específico y scripts de configuración que garanticen que todo esté en buen estado. Lo mismo ocurre al asignar tareas a Copilot, que realiza tareas de forma similar a un agente de ingeniería de software.

El agente en la nube utiliza [GitHub Actions][github-actions] para su entorno. Puedes personalizarlo mediante un [flujo de trabajo de configuración especial][setup-workflow], definido en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que empiece a trabajar. Esto permite a Copilot disponer de las herramientas y dependencias necesarias. Ya está preconfigurado para el laboratorio y garantiza acceso a Node.js, las dependencias del proyecto, los navegadores de Playwright y la base de datos SQLite migrada y poblada de la aplicación Astro:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña "Actions" del repositorio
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

Tiene una única tarea llamada `copilot-setup-steps`. GitHub Actions la ejecuta antes de que Copilot empiece a trabajar en la solicitud de incorporación de cambios. El activador `workflow_dispatch` permite ejecutar el flujo de trabajo manualmente desde la pestaña **Actions**.

## Añade documentación

Aunque todo el mundo entiende la importancia de la documentación, muchos proyectos tienen información obsoleta o carecen de ella por completo. Este es el tipo de deuda técnica que suele quedarse sin resolver y dificulta la productividad y la incorporación de nuevas personas. Por suerte, Copilot puede crear documentación y esta es una incidencia perfecta para asignar al agente en la nube.

1. Navega hasta tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue**.
4. Para el **Title**, escribe `Code lacks documentation`.
5. Para el **Description**, escribe:

    ```plaintext
    Nuestra organización exige que las funciones y los métodos incluyan comentarios de documentación TSDoc cuando resulten útiles. Por desgracia, las actualizaciones recientes no han seguido este estándar. Tenemos que actualizar el código existente para garantizar que se incluyen comentarios de documentación cuando aclaran el comportamiento.
    ```

6. Selecciona **Create**.
7. En la zona derecha, selecciona **Assign to Copilot**.

  ![Asignación de un agente de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

8. Selecciona **Assign**.

Cuando Copilot comience a trabajar, verás una solicitud de incorporación de cambios titulada de forma similar a `[WIP]: Code lacks documentation`. Revisa la sesión y vuelve a esta lección después de que termine.

## Añade una sección de juegos relacionados

Asignaremos una segunda tarea al agente en la nube para que puedas trabajar en otra cosa mientras Copilot se ocupa de ella.

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Issues** y después **New issue**.
3. Para el título, escribe `Show related games on the game details page`.
4. Para la descripción, usa:

    ```markdown
    Queremos ayudar a las personas a descubrir más juegos mostrando juegos relacionados en la página de detalles de cada juego. El equipo de diseño quiere explorar la experiencia de usuario y realizar pruebas de aceptación. Nuestros requisitos son:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. Selecciona **Create** y asigna la incidencia a Copilot.

El agente en la nube trabajará sobre tu segunda solicitud de forma asincrónica. Deja que termine y dedica este tiempo a conocer los agentes personalizados.

## Resumen y próximos pasos

Esta lección presentó [el agente de GitHub Copilot en la nube][copilot-agents]. Con él puedes asignar incidencias para que las trabaje de forma asincrónica y abordar deuda técnica, crear nuevas funcionalidades o migrar una aplicación a otro framework.

Ahora puedes pasar a crear y utilizar agentes personalizados. [El agente en la nube también puede utilizar servidores MCP][cloud-agent-mcp] y dispone de instrucciones personalizadas.

## Recursos

- [Acerca del agente de Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas del flujo de trabajo de configuración del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
