---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Qué son los agentes personalizados

[Los agentes personalizados][custom-agents-concept] de GitHub Copilot te permiten crear asistentes de IA especializados adaptados a tareas o ámbitos concretos de tu flujo de desarrollo. Al definir agentes mediante archivos Markdown en la carpeta `.github/agents` del repositorio, puedes proporcionar a Copilot instrucciones específicas, buenas prácticas, patrones de código y conocimientos del dominio que orienten la realización de determinados tipos de trabajo con mayor eficacia. Los equipos pueden convertir su experiencia en agentes reutilizables: un agente de accesibilidad que aplique [WCAG][wcag], un agente de seguridad que siga prácticas de programación segura o un agente de pruebas que mantenga patrones de prueba coherentes.

Los agentes personalizados se definen mediante archivos Markdown en `.github/agents` o de forma global en `~/.copilot/agents`. Cada archivo tiene un frontmatter YAML con al menos los campos `name` y `description`, seguido de una indicación Markdown que define el comportamiento, la experiencia y las instrucciones del agente.

### Agentes personalizados frente a habilidades de agente

Existe cierto solapamiento entre los agentes personalizados y las [habilidades de agente][agent-skills-concept]. Ambos se definen principalmente con archivos Markdown y indican a una IA cómo realizar operaciones. La diferencia más clara es que un **agente personalizado** es el trabajador y las **habilidades** son herramientas.

Los agentes personalizados tienen su propia ventana de contexto y pueden organizar habilidades e incluso otros agentes para realizar su trabajo. En este laboratorio, el agente personalizado de accesibilidad revisa y actualiza el sitio siguiendo las directrices de accesibilidad. Para ello puede utilizar habilidades como una de flujo de trabajo de solicitudes de incorporación de cambios o una que ejecute y gestione pruebas.

> [!NOTE]
> No existe una única forma correcta de crear un agente personalizado. Como ocurre con cualquier herramienta de IA, prueba e itera para encontrar el enfoque adecuado a tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys se compromete a garantizar que su plataforma de financiación colectiva sea accesible para todas las personas, independientemente de sus capacidades o preferencias visuales. Los comentarios recientes de las personas usuarias han señalado que algunas encuentran difícil leer el tema oscuro actual debido al contraste insuficiente entre el texto y el fondo. Para resolverlo, el equipo de diseño ha solicitado implementar un modo de alto contraste que las personas puedan activar y desactivar.

Como la accesibilidad es fundamental, quieres garantizar que se implemente lo antes posible. Utilizarás un agente personalizado para generar la funcionalidad.

## Revisa el agente personalizado de accesibilidad

Ya se ha creado un agente personalizado para accesibilidad. Revisa su contenido para comprender cómo orientará a Copilot.

Vuelve a tu codespace y revisa el archivo del agente personalizado de accesibilidad:

1. Abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> Los campos `name` y `description` del frontmatter son obligatorios para los agentes personalizados.

3. Después, revisa las secciones siguientes:
   - Responsabilidades principales al generar código para un sitio web accesible.
   - Prácticas recomendadas de accesibilidad.
   - Ejemplos de código HTML, CSS y JavaScript.
   - Lista de problemas y errores habituales.

## Crea y asigna una incidencia

Mission control es la ubicación central para trabajar con todos los agentes del entorno. Puedes asignar tareas al agente de Copilot en la nube, supervisarlas e incluso redirigirlas o proporcionar orientación adicional. Empecemos asignando una tarea para crear el modo de alto contraste a Copilot.

1. Navega hasta tu repositorio.
2. Selecciona la pestaña de incidencias.
3. Selecciona **New issue**.
4. Selecciona **Blank issue**.
5. Para el **Title**, escribe `Add high contrast mode to website`.
6. Para el **Description**, escribe:

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. Selecciona **Create**.
8. En la zona derecha, selecciona **Assign to Copilot**.
9. Selecciona **Accessibility agent** en la lista de agentes personalizados.

    ![Captura de pantalla de la asignación al agente en la nube, con el agente personalizado y la opción de accesibilidad resaltados](../../../_images/ex5-select-custom-agent.png)

10. Selecciona **Assign**.
11. ¡Copilot comenzará a trabajar en segundo plano!

## Resumen y próximos pasos

Esta lección presentó los [agentes personalizados][custom-agents] de GitHub Copilot: asistentes de IA especializados adaptados a tareas y ámbitos concretos. Con los agentes personalizados puedes convertir la experiencia y los estándares del equipo en orientaciones reutilizables que guían a Copilot.

Has aprendido:

- cómo se definen los agentes personalizados,
- cómo asignar una tarea a un agente personalizado.

Mientras Copilot implementa el modo de alto contraste, podemos pasar a [supervisar y dirigir la sesión del agente][next-lesson] desde Mission control.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Prepararse para utilizar agentes personalizados en tu organización][org-custom-agents]
- [Prepararse para utilizar agentes personalizados en tu empresa][enterprise-custom-agents]

| [← Lección anterior: Agente de GitHub Copilot en la nube][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
