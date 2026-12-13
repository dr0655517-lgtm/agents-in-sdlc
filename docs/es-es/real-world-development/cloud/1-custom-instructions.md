---
title: "Ejercicio 1 - Instrucciones personalizadas (Agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente de GitHub Copilot en la nube →][next-lesson]

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe realizarse de una manera determinada o hay información general que Copilot debería conocer, debes garantizar que ese contexto sea accesible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación para que Copilot comprenda no solo *qué* quieres que haga, sino *cómo* quieres que lo haga.

En este ejercicio podrás:

- explorar cómo el contexto específico del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot mediante instrucciones personalizadas del repositorio y archivos de instrucciones específicos por ruta,
- añadir un nuevo estándar de repositorio a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de VS Code y la CLI, aquí no ejecutarás un mensaje de *antes/después*: el agente de Copilot en la nube trabaja de forma asincrónica sobre incidencias de GitHub, por lo que el efecto es más difícil de demostrar en tiempo real. Verás la influencia del archivo de instrucciones más adelante, cuando revises las solicitudes de incorporación de cambios creadas por el agente.

## Archivos de instrucciones

### Escenario

Como corresponde a una buena empresa de desarrollo, Tailspin Toys tiene un conjunto de directrices y requisitos para las prácticas de desarrollo. Estos incluyen:

- La capa de datos siempre necesita pruebas unitarias.
- La interfaz debe utilizar un tema oscuro y tener una estética moderna.
- La documentación debe añadirse al código en forma de comentarios de documentación TSDoc.
- Debe añadirse un bloque de comentarios al comienzo de cada archivo que describa su finalidad.

Mediante los archivos de instrucciones garantizarás que Copilot tenga la información adecuada para realizar las tareas siguiendo las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de código y tus requisitos. Puedes especificar convenciones de código, bibliotecas y tipos de comentarios preferidos. Puedes crear instrucciones para todo el repositorio o para tipos de archivo específicos.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo enviado a Copilot en **cada** solicitud del repositorio. Debe contener información del proyecto, una descripción de lo que se construye, las mejores prácticas y otras directrices globales.
- Los archivos `.github/instructions/*.instructions.md` pueden crearse para tareas o tipos de archivo específicos. Permiten proporcionar directrices para lenguajes como TypeScript o Astro, o para tareas como crear componentes de interfaz o nuevos conjuntos de pruebas unitarias.

> [!NOTE]
> Cuando trabajas en tu IDE, los archivos de instrucciones solo se utilizan para la generación de código en Copilot Chat, no para completar código ni sugerir la siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente de Copilot en la nube utilizan los archivos del nivel de repositorio y `*.instructions.md` (con el frontmatter `applyTo`) al generar código.

### Prácticas recomendadas para gestionar archivos de instrucciones

Mantén las instrucciones de `copilot-instructions.md` centradas en orientaciones del proyecto, como la descripción de lo que se construye, la estructura del proyecto y los estándares globales de código.

- Utiliza archivos `*.instructions.md` para proporcionar instrucciones específicas según el tipo de archivo, como pruebas unitarias, componentes de Astro o la capa de datos.
- Utiliza lenguaje natural. Mantén claras las orientaciones y proporciona ejemplos de cómo debe verse el código y cómo no debe verse.

No existe una única manera correcta de crear archivos de instrucciones. Encontrarás el enfoque que mejor funcione mediante pruebas.

> [!TIP]
> Todo proyecto que utilice GitHub Copilot debería tener una buena colección de archivos de instrucciones. Al explorar los archivos de este proyecto, encontrarás instrucciones para [actualizaciones de interfaz][ui-instructions] y [Astro][astro-instructions].

## Explora los archivos de instrucciones del proyecto

Tómate un momento para leer los archivos de instrucciones que incluye este repositorio. Hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md` para distintas tareas. Ábrelos en la interfaz web de GitHub o en el codespace.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la breve descripción del proyecto, las secciones **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la orientación anidada de **GitHub Actions Workflows**.
3. Abre la carpeta `.github/instructions` y observa las instrucciones para archivos de Astro, la capa de datos Drizzle, pruebas y otras tareas.
4. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` de la parte superior, que determina qué archivos coinciden con las instrucciones.
5. Lee las instrucciones específicas para crear pruebas unitarias.
6. Abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones y a archivos existentes del proyecto.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de código del proyecto, pero todavía no exige documentación dentro del código. En los pasos siguientes, añadirás reglas para comentarios de documentación TSDoc y encabezados de archivo.

## Añade un nuevo estándar del repositorio

El siguiente paso es la única edición que realizarás aquí: añade una regla de proyecto que exija documentación en el código mediante comentarios TSDoc y un encabezado de archivo.

Antes de editar, crea una rama para trabajar:

1. Desde el terminal del codespace, crea y activa una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` está diseñado para proporcionar información del proyecto a Copilot. Añadiremos estándares de código para mejorar las sugerencias generadas.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Localiza la sección **Code formatting requirements**, que debería estar cerca de la línea 27.
3. Añade las siguientes líneas justo debajo de los estándares existentes:

   ```markdown
   - Cada función exportada debe tener un comentario TSDoc que describa su finalidad, parámetros y valor de retorno.
   - Antes de las importaciones o de cualquier código, añade al archivo un bloque de comentarios que explique su finalidad.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Las instrucciones a nivel de repositorio son el lugar adecuado para estándares generales del proyecto, como la regla de comentarios de documentación que acabas de añadir.

## Confirma, envía y combina la actualización

El agente en la nube lee los archivos de instrucciones desde la rama a la que apunta una incidencia. Cuando asignes una incidencia a Copilot en el siguiente ejercicio, Copilot se ramificará desde `main`, por lo que los cambios deben llegar a `main`.

1. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` en github.com y combínala.

El agente en la nube leerá estas instrucciones cuando trabaje en las incidencias asignadas en el siguiente ejercicio.

## Resumen y próximos pasos

Has explorado cómo Copilot obtiene el contexto de los archivos de instrucciones y has añadido un nuevo estándar a `.github/copilot-instructions.md`. Verás ese estándar aplicado en las solicitudes de incorporación de cambios que el agente en la nube genere durante el resto del recorrido.

A continuación, [asignarás tu primera incidencia al agente de GitHub Copilot en la nube][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Prácticas recomendadas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas para Copilot][copilot-instructions-five-tips]
- [Awesome Copilot: colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
