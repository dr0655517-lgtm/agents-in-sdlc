---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe realizarse de una forma concreta o Copilot necesita información general, debes asegurarte de que ese contexto sea accesible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación sobre la generación de código.

En este ejercicio podrás:

- explorar cómo el contexto específico del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot mediante instrucciones del repositorio y archivos específicos por ruta,
- generar el primer fragmento de datos para el filtrado con las instrucciones actuales,
- añadir un nuevo estándar de repositorio a `.github/copilot-instructions.md`,
- volver a ejecutar el mismo mensaje y comprobar cómo el código generado adopta el nuevo estándar,
- confirmar la actualización de instrucciones y el fragmento de filtrado en `main`.

> [!CAUTION]
> El código generado puede diferir de algunos estándares establecidos. Copilot no es determinista. El objetivo es observar el cambio de tendencia después de actualizar las instrucciones, no obtener una salida idéntica carácter por carácter.

## Archivos de instrucciones

### Escenario

Como corresponde a una buena empresa de desarrollo, Tailspin Toys tiene directrices y requisitos de desarrollo que incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe utilizar un tema oscuro y una estética moderna.
- El código debe incluir documentación mediante comentarios TSDoc.
- Debe añadirse un bloque de comentarios al inicio de cada archivo.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de código y tus requisitos. Puedes crear instrucciones para todo el repositorio o para tipos de archivo específicos.

Hay dos tipos de archivos:

- `.github/copilot-instructions.md`, enviado a Copilot en **cada** solicitud del repositorio.
- `.github/instructions/*.instructions.md`, que proporcionan directrices para lenguajes, tipos de archivo o tareas concretas.

> [!NOTE]
> Los archivos de instrucciones solo se utilizan para la generación de código en Copilot Chat, no para los completados ni las siguientes ediciones.

## Explora los archivos de instrucciones

Tómate un momento para leer los archivos de instrucciones incluidos en el repositorio.

1. Abre `.github/copilot-instructions.md`.
2. Observa la descripción del proyecto y las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**.
3. Abre la carpeta `.github/instructions` y explora sus archivos. Encontrarás instrucciones para Astro, Drizzle, pruebas y otras tareas.
4. Abre `.github/instructions/unit-tests.instructions.md` y observa el campo `applyTo`.
5. Abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final para ver los enlaces a otros archivos de instrucciones.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` no exige aún documentación dentro del código. La añadirás en los siguientes pasos.

## Crea una rama para los cambios

1. Vuelve al codespace del ejercicio anterior.
2. Abre un terminal nuevo presionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y activa una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Utiliza Copilot Chat antes de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de empezar, abre Copilot Chat, selecciona **New Chat** y empieza una conversación limpia.

Para observar el efecto de las instrucciones personalizadas, envía primero un mensaje con el archivo de instrucciones actual.

1. Cierra las pestañas abiertas para que Copilot utilice solo el contexto necesario.
2. Abre `src/lib/publishers.ts`.
3. Selecciona **Agent** en el selector de agentes de la vista Chat.
4. Envía este mensaje:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explorará el proyecto y aplicará cambios en el archivo y sus pruebas.
6. Observa que el auxiliar propuesto es una función tipada que recibe un cliente `db` y devuelve una matriz tipada de editores.
7. Observa que el código generado no incluye comentarios TSDoc ni encabezados de archivo.

> [!CAUTION]
> Copilot puede añadir comentarios de documentación incluso sin una regla explícita. Si ocurre, la comparación de consistencia después de actualizar las instrucciones sigue siendo el objetivo.

## Añade un nuevo estándar del repositorio

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, cerca de la línea 27.
3. Añade justo debajo:

   ```markdown
   - Cada función exportada debe tener un comentario TSDoc que describa su finalidad, parámetros y valor de retorno.
   - Antes de las importaciones o de cualquier código, añade al archivo un bloque de comentarios que explique su finalidad.
   ```

4. Guarda el archivo.

## Vuelve a ejecutar el mensaje y observa el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat**.
2. Abre de nuevo `src/lib/publishers.ts`.
3. Envía el mismo mensaje:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo propuesto comienza con un bloque de comentarios similar a:

   ```typescript
   /**
    * Auxiliares de acceso a datos de editores para la plataforma Tailspin Toys Crowd Funding.
    * Proporciona funciones para recuperar información de editores desde la base de datos.
    */
   ```

5. Observa que la función incluye un comentario TSDoc similar a:

   ```typescript
   /**
     * Devuelve una lista de todos los editores con su identificador y nombre.
    *
     * @param db - El cliente de base de datos Drizzle.
     * @returns Una promesa que se resuelve en una matriz de objetos de editor.
    */
   ```

## Confirma las instrucciones y la rama

1. Ejecuta `git status`.
2. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Envía la rama:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y combina una solicitud de incorporación de cambios

Abre Copilot Chat y pide a Copilot que encuentre la incidencia relacionada con las instrucciones, cree una PR desde la rama y la relacione con la incidencia. Después, pide que combine la PR y vuelva a `main`.

Ejemplo:

```text
Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
```

## Resumen y próximos pasos

Has comprobado cómo Copilot utiliza los archivos de instrucciones y has aplicado un nuevo estándar al proyecto. A continuación, pondrás esas instrucciones en acción en [el modo agente][next-lesson] para que Copilot añada una nueva funcionalidad.

## Recursos

- [Archivos de instrucciones para GitHub Copilot][instruction-files]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [Awesome Copilot — colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[awesome-copilot]: https://github.com/github/awesome-copilot
