---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para crear el filtrado desde una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una funcionalidad pequeña al proyecto. Sin embargo, los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para funcionar con el flujo existente de una organización y garantizar que construyamos lo correcto de la manera adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso típico de desarrollo dirigido por agentes: comenzarás con una incidencia para generar una nueva funcionalidad, validarás el código, comprobarás que la funcionalidad se comporta como se espera y, finalmente, la combinarás correctamente en el proyecto.

> [!NOTE]
> Utilizarás la misma conversación y rama mientras avanzas por el flujo de la funcionalidad. Normalmente tendrías ramas o PR distintas para los diferentes tipos de archivos con los que trabajaras, pero usaremos un atajo para centrarnos en los conceptos principales.

En esta lección empezarás por:

- iniciar una conversación nueva con Copilot desde una incidencia de GitHub.
- definir los requisitos en el modo Plan.
- implementar la nueva funcionalidad con el modo Autopilot.
- revisar el código.
- validar la funcionalidad manualmente en un navegador redirigido.

Mientras continúas con esta funcionalidad, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás validación MCP, crearás un agente QA y abrirás la PR de la funcionalidad.

## Escenario

El catálogo de Tailspin Toys está creciendo y las personas visitantes necesitan limitar los juegos por categoría y editor. La incidencia del backlog describe la funcionalidad, pero hay detalles, como la combinación de categorías, que requieren un acuerdo antes de escribir código. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Antecedentes

La incorporación de agentes de programación con IA al flujo de desarrollo no cambia los fundamentos. ¡Si acaso, los hace aún más importantes! La mayoría de los desarrolladores sigue un flujo similar a este:

1. Empezar desde una incidencia registrada que describa qué debe hacerse.
2. Crear un plan de lo que debe construirse.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Cuando el código haya sido revisado y el proceso de integración continua haya terminado correctamente, combinar el código.

> [!NOTE]
> Las particularidades exactas variarán según el equipo y la organización, pero la mayoría será una variante del flujo anterior.

Al seguir este enfoque estándar, garantizas que el código generado por IA cumpla los requisitos establecidos y pase por el mismo proceso de comprobación que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla el grado de autonomía del agente. Presiona <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre modos:

- **Interactive**: Tú y el agente trabajáis juntos. El agente propone cambios y espera tu respuesta antes de continuar.
- **Plan**: El agente crea primero un plan y no puede editar archivos del proyecto.
- **Autopilot**: El agente trabaja de forma autónoma: escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y, después, utiliza Autopilot para implementarlo.

## Empieza desde la incidencia

Antes de comenzar el trabajo de filtrado, vuelve a tu Codespace y asegúrate de que el repositorio y el terminal estén preparados.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de valoraciones por estrellas esté combinada.
3. Si el terminal no está abierto, presiona <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Presiona <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Presiona <kbd>A</kbd> para mostrar todas las incidencias.
8. Utiliza las teclas de dirección para resaltar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Presiona <kbd>C</kbd> para añadir la incidencia a la indicación y volver a la pestaña **Session**.

Observa cómo la indicación empieza ahora por `#7` (o un número similar). El carácter `#` permite incorporar al contexto una incidencia o solicitud de incorporación de cambios (PR) de GitHub.

## Planifica la funcionalidad de filtrado

Planificar te permite definir el enfoque que se utilizará para implementar una funcionalidad o realizar tareas antes de entregársela a Copilot. Siempre es una buena idea dedicar algo de tiempo a planificar cualquier trabajo complejo. Cambiaremos al modo Plan y pediremos a Copilot que cree el plan.

1. Presiona <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador de modo situado debajo de la indicación muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce la siguiente indicación:

   ```plaintext
   Create a plan for implementing this feature.
   ```

¡Copilot empezará a crear el plan! Primero explorará el proyecto y, después, determinará el mejor enfoque.

3. Durante el proceso, Copilot puede hacer preguntas sobre el funcionamiento del filtrado. Respóndelas según tus preferencias. ¡Aquí no hay respuestas incorrectas!
4. Cuando el plan esté completo, presiona <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para expandir el plan.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprueba Autopilot

Con el plan escrito y revisado, ¡es el momento de implementarlo! Permite que Copilot haga su trabajo utilizando Autopilot.

Autopilot permitirá a Copilot iterar sobre el problema hasta considerar que está completo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con una etiqueta similar de tu versión instalada.
2. Confirma que el indicador de modo situado debajo de la indicación muestra **Autopilot**.
3. Observa cómo Copilot itera sobre el plan establecido, genera código y ejecuta pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot informa de dependencias ausentes o un conflicto de puertos, resuelve el problema de configuración antes de considerar completas las comprobaciones.

## Revisa y verifica la implementación

Una vez generado el código, debe revisarse antes de combinarlo, como ocurre con cualquier otro código. Revisaremos el código y ejecutaremos el sitio para asegurarnos de que todo funciona correctamente.

1. Presiona <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Confirma que el indicador de modo ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` e inspecciona la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones que tomaste durante la planificación.
4. Cuando hayas revisado el código, presiona <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los posibles fallos.

## Explora la nueva funcionalidad

Vale, el código tiene buena pinta, pero ¿funciona? Iniciaremos la aplicación como antes y abriremos el sitio mediante el puerto redirigido de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones acordadas en el plan.
4. Confirma que el restablecimiento y el comportamiento sin resultados coinciden con la incidencia y tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor de desarrollo iniciado.

## Resumen y próximos pasos

Has utilizado diferentes modos de conversación para crear y revisar una funcionalidad. En esta lección:

- has iniciado una conversación nueva con Copilot desde una incidencia de GitHub.
- has definido los requisitos en el modo Plan.
- has implementado la nueva funcionalidad con el modo Autopilot.
- has revisado el código.
- has validado la funcionalidad manualmente en un navegador redirigido.

A continuación, profundizaremos un poco más en cómo se genera el código para asegurarnos de que siga las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
