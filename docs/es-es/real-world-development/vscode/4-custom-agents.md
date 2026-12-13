---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

[Los agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados para tareas o ámbitos concretos del flujo de desarrollo. Al definir agentes mediante archivos Markdown en `.github/agents`, puedes proporcionar a Copilot instrucciones específicas, prácticas recomendadas, patrones de código y conocimientos del dominio.

Los agentes se definen mediante archivos Markdown en `.github/agents` de tu proyecto o de forma global en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con los campos `name` y `description`, seguido de una indicación que define su comportamiento.

### Agentes personalizados frente a habilidades de agente

Existe cierto solapamiento con las [habilidades de agente][agent-skills-concept]. Ambos se definen principalmente con Markdown. La diferencia más clara es que un **agente personalizado** es el trabajador y las **habilidades** son herramientas.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Prueba e itera para encontrar el enfoque adecuado a tus entornos y escenarios.

## Escenario

Tailspin Toys quiere garantizar que su plataforma sea accesible para todas las personas. Los comentarios recientes indican que algunas personas encuentran difícil leer el tema oscuro por el contraste insuficiente. El equipo de diseño ha solicitado un modo de alto contraste que puedan activar y desactivar.

En este ejercicio podrás:

- revisar un agente personalizado de accesibilidad existente,
- utilizar el agente de accesibilidad en Copilot Chat para implementar el modo de alto contraste.

## Revisa el agente personalizado de accesibilidad

1. Vuelve al codespace y crea una rama nueva desde `main`:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abre `.github/agents/accessibility.md`.
3. Observa los campos `name` y `description` del frontmatter.

> [!CAUTION]
> Los campos `name` y `description` son obligatorios en el frontmatter de un agente personalizado.

4. Revisa las secciones que describen las responsabilidades principales, las prácticas recomendadas, los ejemplos de HTML/CSS/JavaScript y los errores habituales.

## Utiliza el agente personalizado en Copilot Chat

VS Code muestra los agentes personalizados definidos en `.github/agents` en el selector de agentes de Copilot Chat.

> [!TIP]
> **Abre Copilot Chat**
>
> Vuelve al codespace, abre Copilot Chat y selecciona **New Chat**.

1. Selecciona **Agent** en el selector si aún no está activo.
2. Abre el selector de agentes situado en la parte inferior de la vista de chat.
3. Selecciona **Accessibility agent**.
4. Envía la siguiente indicación:

    ```plaintext
    Añade al sitio un modo de alto contraste. Debe haber un control para activar el alto contraste y la configuración debe mantenerse al recargar la página mediante el almacenamiento local del navegador.
    ```

5. Copilot explorará el código, propondrá cambios y editará el proyecto.
6. Revisa cada edición a medida que aparezca y observa el indicador **Files changed**.

> [!NOTE]
> Copilot puede tardar varios minutos. Editará archivos existentes, componentes de Astro, CSS y pruebas relacionadas.

Revisarás y dirigirás este trabajo en curso en la siguiente lección.

## Resumen y próximos pasos

Esta lección presentó los [agentes personalizados][custom-agents] de GitHub Copilot y cómo utilizarlos en Copilot Chat.

Has aprendido:

- cómo se definen los agentes personalizados,
- cómo utilizar uno en el modo agente de Copilot Chat.

A continuación, [supervisarás y dirigirás el trabajo del agente][next-lesson], revisando los cambios a medida que se producen y añadiendo un modo claro.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en el IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]

| [← Lección anterior: Probar con el servidor MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
