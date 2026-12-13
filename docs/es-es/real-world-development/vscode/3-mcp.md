---
title: "Ejercicio 3 - Probar tu funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Acabas de crear la funcionalidad de filtrado con el modo agente. Antes de abrir una solicitud de incorporación de cambios, debes confirmar que funciona en el navegador. En lugar de recorrerla tú manualmente, conectarás el **servidor MCP de Playwright** y dejarás que Copilot controle un navegador real para probarla.

En este ejercicio podrás:

- aprender qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían Copilot,
- añadir el servidor MCP de Playwright a tu espacio de trabajo,
- pedir a Copilot que lo utilice para probar manualmente el filtrado,
- publicar la rama y abrir una solicitud de incorporación de cambios.

## Qué es Model Context Protocol (MCP)?

El modo agente se vuelve mucho más potente cuando puede acceder a servicios fuera del editor. Model Context Protocol (MCP) permite a Copilot comunicarse con herramientas y servicios externos.

![Diagrama del funcionamiento interno del modo agente y su interacción con el contexto, el modelo y las herramientas, incluidos MCP y extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) proporciona a los agentes de IA una forma de comunicarse con herramientas y servicios externos en tiempo real.

Las herramientas se acceden mediante un servidor MCP que actúa como puente entre el agente y las herramientas externas. Dos servidores populares son:

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: permite gestionar repositorios, actualizar recursos y administrar incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright](https://github.com/microsoft/playwright-mcp)**: proporciona automatización de navegador.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia. Antes de utilizarlos, revisa el código fuente, verifica el editor y considera las implicaciones de seguridad.

## Revisa la configuración de MCP

El archivo `.vscode/mcp.json` configura los servidores disponibles en este espacio de trabajo.

1. Abre `.vscode/mcp.json`.
2. Deberías ver configurado el servidor `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

Esta entrada permite a Copilot leer el backlog de incidencias que creó la plantilla.

## Añade el servidor MCP de Playwright

1. Añade una entrada `playwright` junto a `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Guarda el archivo.

VS Code iniciará el servidor local bajo demanda mediante `npx @playwright/mcp@latest`. El indicador `--headless` es necesario dentro de un codespace sin escritorio.

## Inicia y autoriza el servidor

1. En `.vscode/mcp.json`, selecciona la acción **Start** sobre la entrada `playwright`.
2. Si VS Code solicita autorización para confiar en el servidor, revisa la configuración y selecciona la opción apropiada.

El inicio manual es opcional: VS Code también puede iniciarlo la primera vez que Copilot necesite sus herramientas.

## Prueba la funcionalidad de filtrado

Con el servidor conectado y la aplicación en ejecución, pide a Copilot que ejerza la funcionalidad:

```text
Usando el servidor MCP de Playwright, abre un navegador en la aplicación que se ejecuta en http://localhost:4321 y verifica la nueva funcionalidad de filtrado:

1. Ve a la página de juegos y anota cuántos juegos aparecen.
2. Aplica un filtro por categoría y confirma que la lista solo muestra los juegos de esa categoría.
3. Borra el filtro y aplica un filtro por editor; confirma que la lista se actualiza con ese editor.
4. Combina un filtro por categoría y otro por editor y confirma que los resultados respetan ambos.

Informa de lo que observes en cada paso y señala cualquier comportamiento inesperado.
```

Copilot abrirá el navegador, recorrerá los pasos y comunicará los resultados. Contrasta el resumen con los criterios de aceptación de la incidencia.

## Publica la rama y crea la solicitud de incorporación de cambios

1. Abre la vista **Source Control** y revisa los cambios.
2. Prepara los cambios con el icono **+**.
3. Crea un mensaje de confirmación y selecciona **Publish**.
4. Abre una conversación nueva en Copilot Chat y pide que encuentre la incidencia y cree una PR para la rama actual.

No combines todavía la solicitud de incorporación de cambios.

## Resumen y próximos pasos

En este ejercicio:

- has aprendido qué es MCP y cómo amplía Copilot,
- has añadido Playwright MCP,
- has utilizado el navegador para probar la funcionalidad antes de publicar,
- has creado una solicitud de incorporación de cambios.

A continuación, [crearás un agente personalizado][next-lesson] para tareas específicas como las revisiones de accesibilidad.

## Recursos

- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Configuración de servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[github-mcp-server]: https://github.com/github/github-mcp-server
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
