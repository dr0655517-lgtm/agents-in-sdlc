---
title: "Ejercicio 5: Iteración sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisión del trabajo

Durante este laboratorio has trabajado con GitHub Copilot en varias tareas centradas en mejorar la experiencia de usuario y añadir funcionalidades. Le pediste que añadiera documentación al código, creara una funcionalidad de juegos relacionados para el equipo de diseño e implementara funcionalidades de accesibilidad, incluidos los modos de alto contraste y claro. Vamos a explorar los cambios de código y, si hace falta, proporcionar comentarios a Copilot para mejorar su trabajo.

### Escenario

Como hemos señalado varias veces, los fundamentos del diseño de software y de DevOps no cambian con la incorporación de IA generativa. Siempre queremos revisar el código generado y seguir el proceso habitual de DevOps. Con eso en mente, revisaremos las sugerencias de GitHub Copilot para crear la documentación, la funcionalidad de juegos relacionados y las funciones de accesibilidad antes de activar la revisión para el resto del equipo.

## Seguridad y agente de GitHub Copilot en la nube

Dado que el agente en la nube realiza sus tareas de forma asincrónica y sin supervisión, se han establecido ciertas restricciones de seguridad:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura únicamente a la rama que utilizará para el código.
- El agente en la nube se ejecuta dentro de GitHub Actions y crea un entorno separado y temporal.
- Los flujos de trabajo de GitHub Actions requieren la aprobación de una persona antes de ejecutarse.
- [El acceso a recursos externos está limitado de forma predeterminada][agent-firewall], incluidos los servidores MCP.

## Revisión de la documentación generada

Empieza por explorar la primera solicitud de incorporación de cambios creada por el agente en la nube para añadir documentación al código.

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests**.
3. Abre la solicitud titulada de forma similar a **Add missing documentation**.
4. Cuando la solicitud esté lista, selecciona la pestaña **Files changed** y revisa los cambios.
5. Explora el código actualizado, que incluye los comentarios TSDoc y la documentación creada.
6. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation**.
7. Comprueba si algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo pendientes, selecciona **Approve and run workflows**.
9. Observa cómo las comprobaciones pasan a la cola y se completan para la aplicación Astro.

## Solicita cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de incorporación de cambios no es una vía de sentido único. Puedes mencionar a Copilot en comentarios de la solicitud o en comentarios dentro del código. Copilot iniciará otra sesión para resolverlos.

Algunas ideas de cambios:

- Añadir encabezados de comentario al inicio de cada archivo.
- Añadir comentarios TSDoc a los archivos TypeScript y Astro.
- Crear un README con una descripción de la estructura de la aplicación Astro.

Pide el cambio, etiqueta a **@copilot** y selecciona **View Session** para observar cómo realiza las modificaciones.

Cuando termine, revisa los nuevos cambios y continúa iterando hasta que estés satisfecho. Después, convierte la PR de borrador a lista para revisión y combínala en `main`.

## Revisa la funcionalidad de juegos relacionados

Vuelve a la PR generada para mostrar juegos relacionados en la página de detalles.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona **Pull Requests**.
3. Abre la PR titulada de forma similar a **Show related games on the game details page**.
4. Selecciona **Files changed** y revisa el código generado.
5. Vuelve a **Conversation** y comprueba si hay flujos de trabajo esperando aprobación.
6. Si corresponde, selecciona **Approve and run workflows**.
7. Confirma que las comprobaciones del proyecto superan el resultado.

## Revisa las funciones de accesibilidad

Por último, revisa las funciones de accesibilidad implementadas mediante el agente personalizado de accesibilidad. Esta PR debería incluir tanto el modo de alto contraste como el modo claro solicitado desde Mission control.

1. Vuelve a tu repositorio en GitHub.com.
2. Abre la PR titulada de forma similar a **Add high contrast mode to website**.
3. Selecciona **Files changed** y revisa el código generado.
4. Presta especial atención a:
   - Los componentes de interfaz que permiten cambiar entre modos.
   - El uso de almacenamiento local para guardar las preferencias.
   - Los cambios de CSS o estilos para los modos de alto contraste y claro.
   - Los atributos de accesibilidad, como las etiquetas ARIA y la navegación con el teclado.
   - El código JavaScript o TypeScript que controla el cambio de modo.

Observa cómo el agente personalizado de accesibilidad orientó a Copilot para seguir las mejores prácticas de accesibilidad.

## Ejercicio opcional: sigue delegando

El agente en la nube funciona mejor cuando puedes entregar elementos reales del backlog y dedicarte a otras tareas. Crea más incidencias y asígnalas a Copilot:

- Crear un formulario de interés de patrocinadores en la página de detalles de un juego.
- Implementar paginación en la lista de juegos.
- Añadir validación de entrada y gestión de errores a los auxiliares de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. A lo largo de estas lecciones:

- has inspeccionado los archivos de instrucciones personalizados del repositorio.
- has asignado incidencias al agente de Copilot en la nube y supervisado su entorno, plan y ejecución asincrónica.
- has creado y utilizado un agente personalizado para añadir modos de alto contraste y claro.
- has utilizado la página de agentes de Copilot como centro de control para supervisar y dirigir sesiones.
- has revisado e iterado sobre las solicitudes de incorporación de cambios del agente.

## Revisión y próximos pasos

Ya has completado el recorrido del agente en la nube. Los otros recorridos complementan lo aprendido:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración MCP directamente desde el IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde la terminal con modos Plan y Autopilot, habilidades de agente, un agente QA personalizado, Playwright MCP y un puente opcional `/delegate`.

En tu propio repositorio puedes probar estas ideas:

- asignar a Copilot una incidencia de refactorización o aumento de cobertura de pruebas,
- crear un agente personalizado para otro ámbito,
- configurar `copilot-setup-steps.yml` para otra tecnología.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Prácticas recomendadas del flujo de configuración del agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
