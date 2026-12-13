---
title: "Ejercicio 2 - Añadir nueva funcionalidad con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las actualizaciones más sencillas de una aplicación suelen exigir cambios en varios archivos y operaciones como ejecutar pruebas. Como persona desarrolladora, tienes que localizar los archivos necesarios, realizar cambios, ejecutar pruebas, depurar errores, detectar el archivo omitido y realizar otra actualización. La lista continúa.

Aquí entra en juego el modo agente de Copilot.

El modo agente está diseñado para actuar con mayor autonomía en el IDE. Se comporta de forma similar a una persona desarrolladora: comienza explorando la estructura del proyecto, realiza las actualizaciones necesarias, ejecuta tareas como las pruebas y corrige automáticamente los errores encontrados. Exploraremos cómo utilizar el modo agente para incorporar nueva funcionalidad al sitio.

> [!NOTE]
> Aunque sus nombres sean similares, el modo agente y el agente en la nube están diseñados para experiencias distintas. El modo agente realiza su trabajo en el IDE y permite ciclos rápidos de interacción y prueba. El agente en la nube funciona de forma asincrónica como una compañera o compañero del equipo y se comunica mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente puede explorar el proyecto, identificar archivos relevantes y realizar cambios coordinados,
- el modo agente puede implementar nuevas funciones en la interfaz y la capa de datos,
- revisar los cambios y las pruebas generados antes de combinarlos en el código base.

## Escenario

A medida que crece la lista de juegos, quieres permitir que las personas usuarias filtren por categoría y editor. Ya añadiste un auxiliar de editores en el ejercicio anterior y ahora completarás el resto del trabajo en la capa de datos, la interfaz y las pruebas con el modo agente.

## Ejecuta el sitio web de Tailspin Toys

Antes de realizar cambios, exploraremos el sitio para comprender su funcionalidad actual.

Tailspin Toys es una plataforma de financiación colectiva de juegos de mesa con temática de desarrollo. Permite listar juegos y mostrar detalles sobre ellos. Es una única aplicación Astro que convierte sus páginas en HTML estático en el momento de la compilación. Las páginas consultan directamente una base de datos SQLite local desde el frontmatter mediante Drizzle ORM. No existe una API de backend separada ni un framework de interfaz del lado del cliente. Los auxiliares reutilizables se encuentran en `src/lib/` y la interactividad se añade con un pequeño `<script>` de Astro que utiliza las API estándar del DOM.

### Inicia el sitio web

1. Vuelve al codespace. Deberías estar de nuevo en `main` después del ejercicio anterior.
2. Abre un terminal nuevo presionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea una rama nueva:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta:

   ```bash
   npm run dev
   ```

5. Cuando Astro indique que está listo, abre la dirección `http://localhost:4321` desde el terminal.

> [!NOTE]
> En un codespace, al seleccionar el enlace localhost se redirige automáticamente a `https://<nombre-del-codespace>-4321.app.github.dev/`.

### Explora el sitio web

Las funciones principales incluyen:

- **Página principal**: muestra una lista de juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, muestra su título, descripción, editor y categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Abre Copilot Chat, inicia una conversación nueva y selecciona el modo y modelo adecuados.

1. Selecciona **Agent** en el selector de agentes. El agente puede planificar e implementar cambios en varios archivos, ejecutar terminales e invocar herramientas.
2. Selecciona el modelo disponible que prefieras.
3. Pide a Copilot que muestre el backlog:

   ```plaintext
   Muestra los elementos del backlog de mi repositorio de GitHub. Ayúdame a priorizarlos según lo que resulte más útil para la persona usuaria.
   ```

4. Revisa la lista y las prioridades propuestas.

## Revisa los archivos de instrucciones

Antes de pedir al agente que genere código, revisa el archivo de instrucciones que utilizarás como contexto. Vas a aprovechar el archivo de interfaz (UI), que contiene orientación sobre cómo añadir funcionalidades.

1. Navega hasta `.github/instructions/ui.instructions.md`.
2. Observa:
   - la visión general de la arquitectura,
   - los principios de diseño de componentes, pruebas y accesibilidad,
   - los enlaces a instrucciones específicas para archivos Astro, Tailwind CSS y Drizzle.

## Implementa la funcionalidad de filtrado

El filtrado requiere al menos tres tipos de cambios:

- añadir o perfeccionar la lógica de filtrado en la capa de datos,
- añadir o actualizar pruebas,
- actualizar la página de juegos con la interfaz de filtrado.

Las pruebas deben ejecutarse y pasar antes de combinar los cambios.

1. Continúa en la conversación actual o inicia una nueva.
2. Selecciona **Add Context**, **Instructions** y el archivo de instrucciones `ui`.
3. Confirma que **Agent** sigue seleccionado.
4. Pide a Copilot que implemente la funcionalidad basándose en la incidencia del backlog:

   ```plaintext
   Actualiza el sitio para incluir filtros por editor y categoría según los requisitos de la incidencia relacionada del backlog. Ya existe un auxiliar de editores desde el ejercicio anterior, así que conserva y perfecciona ese trabajo según sea necesario mientras completas la capa de datos, la interfaz y las pruebas restantes. Asegúrate de que todas las pruebas pasan antes de terminar. El servidor ya está en ejecución, así que no necesitas iniciarlo.
   ```

5. Observa cómo Copilot explora el proyecto, localiza los auxiliares de datos y la interfaz, modifica los archivos y ejecuta las pruebas.
6. Cuando Copilot solicite confirmación para ejecutar las pruebas, selecciona **Continue**.
7. Revisa el código generado y los posibles problemas.
8. Vuelve al navegador, prueba la nueva funcionalidad y selecciona **Keep** en la vista de Copilot Chat.

> [!CAUTION]
> Recuerda que siempre es importante revisar el código generado por Copilot o cualquier otra herramienta de IA.

## Resumen y próximos pasos

En este ejercicio has aprendido a utilizar el modo agente para añadir nuevas capacidades al sitio de Tailspin Toys:

- el modo agente puede implementar funcionalidades coordinadas en la interfaz y la capa de datos,
- puede explorar el proyecto y ejecutar pruebas,
- debes revisar los cambios antes de combinarlos.

Ahora [probarás la funcionalidad con el servidor MCP de Playwright][next-lesson] y abrirás una solicitud de incorporación de cambios.

## Recursos

- [Modos preguntar, editar y agente de Copilot: qué hacen y cuándo utilizarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
