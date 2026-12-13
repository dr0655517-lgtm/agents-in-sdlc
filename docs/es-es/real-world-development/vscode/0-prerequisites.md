---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar los ejercicios de VS Code, debes preparar todo. Crearás tu propia copia del repositorio de Tailspin Toys, levantarás un [codespace][codespaces] y confirmarás que GitHub Copilot Chat funciona en el editor.

## Configura el repositorio del laboratorio

Para crear una copia del repositorio con el código que crearás, utilizarás una instancia de la [plantilla][template-repository]. La nueva instancia contendrá todos los archivos necesarios y la utilizarás a lo largo de los ejercicios.

1. En una ventana nueva del navegador, navega hasta la [plantilla de Tailspin Toys][tailspin-template].
2. Crea tu propia copia del repositorio seleccionando el botón **Use this template** de la página del laboratorio y, después, **Create a new repository**.

    ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si realizas el taller como parte de un evento dirigido por GitHub o Microsoft, sigue las instrucciones facilitadas por las personas responsables. En otro caso, crea el nuevo repositorio en una organización en la que tengas acceso a GitHub Copilot.

    ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio creado (**nombre-de-organizacion-o-usuario/nombre-del-repositorio**), ya que la necesitarás más adelante.

> [!NOTE]
> **Tu backlog está preparado**
>
> Cuando crees el repositorio desde la plantilla, se crea automáticamente un backlog de incidencias de GitHub. Trabajarás con estas incidencias a lo largo del taller: no tendrás que crear ninguna.

## Crea un codespace

A continuación, utilizarás un codespace para completar los ejercicios.

[GitHub Codespaces][codespaces] es un entorno de desarrollo basado en la nube que te permite escribir, ejecutar y depurar código directamente desde el navegador. Ofrece un IDE completo con compatibilidad con varios lenguajes de programación, extensiones y herramientas.

1. Navega hasta el repositorio recién creado.
2. Selecciona el botón verde **Code**.

    ![Selecciona el botón Code](../../../_images/ex0-code-button.png)

3. Selecciona la pestaña **Codespaces** y el botón **+** para crear un codespace.

    ![Crea un codespace nuevo](../../../_images/ex0-create-codespace.png)

La creación tardará varios minutos, aunque sigue siendo mucho más rápida que instalar manualmente todos los servicios. Puedes aprovechar este tiempo para explorar otras funciones de GitHub Copilot.

> [!CAUTION]
> Volverás al codespace en un ejercicio futuro. Por ahora, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller está diseñado para ejecutarse dentro de un codespace o de un [contenedor de desarrollo][dev-containers] local. Ambos garantizan que el entorno tenga instalados todos los requisitos previos necesarios. Si prefieres ejecutarlo localmente, abre el repositorio clonado en VS Code y selecciona **Reopen in Container** cuando se te indique.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Utiliza GitHub Copilot Chat y el modo agente

Para acceder al modo agente de GitHub Copilot Chat necesitas tener instalada la extensión GitHub Copilot Chat en el IDE, lo que ya debería ocurrir si utilizas un codespace de GitHub.

> [!TIP]
> Si no tienes instalada la extensión GitHub Copilot Chat, puedes [instalarla desde Visual Studio Code Marketplace][copilot-chat-extension]. También puedes abrir la vista de Extensiones, buscar **GitHub Copilot Chat** y seleccionar **Install**.

Después de instalarla, es posible que tengas que autenticarte con tu cuenta de GitHub.

1. Vuelve a tu codespace.
2. Si todavía no ves Copilot Chat a la derecha del editor, selecciona el icono de **Copilot Chat** de la parte superior del codespace.
3. Escribe un mensaje como "Hello world" en la ventana de Copilot Chat y presiona Enter. Esto debería activar Copilot Chat.
4. Si no estás autenticado, se te pedirá iniciar sesión en tu cuenta de GitHub.
5. Después de autenticarte, debería aparecer la ventana de Copilot Chat.

## Resumen

¡Enhorabuena, has creado una copia del repositorio del laboratorio! También has iniciado la creación de tu codespace, que utilizarás cuando empieces a escribir código.

## Siguiente paso

Comencemos a poner a trabajar a Copilot. Continúa con [el Ejercicio 1 - Instrucciones personalizadas][next-lesson], donde enseñarás a Copilot las convenciones del proyecto.

## Recursos

- [Resumen de GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
