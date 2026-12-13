---
title: "Lección 12 - Implementa el sitio con GitHub Pages"
description: "Utiliza la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de incorporación de cambios y comprobar el cuestionario espacial publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Da al cuestionario espacial una presencia pública mediante GitHub Pages. Copilot puede preparar el flujo de trabajo y orientar el despliegue, pero tú eres responsable de revisar los cambios y confirmar que el sitio está activo.

En esta lección podrás:

- pedir a Copilot que configure un despliegue con GitHub Pages.
- revisar el flujo de trabajo y la solicitud de incorporación de cambios antes de combinarla.
- seguir el despliegue y comprobar el sitio publicado.

## Escenario

El cuestionario espacial ya está en un repositorio de GitHub, pero las personas necesitan una forma sencilla de probarlo. Publicar el sitio de un solo archivo con GitHub Pages hace que esté disponible desde una URL pública sin añadir un servidor ni una dependencia de ejecución.

## Pide a Copilot que prepare el despliegue

> [!WARNING]
> Crear una solicitud de incorporación de cambios puede confirmar y enviar código. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta indicación. Con **Aprobar todo**, no debes esperar una petición de confirmación independiente.

En la sesión de la aplicación Copilot para `space-quiz`, envía esta indicación:

```plaintext
Prepara un despliegue de GitHub Pages para este repositorio. Crea un flujo de trabajo de GitHub Actions que compile el sitio si es necesario y lo despliegue en GitHub Pages después de que los cambios lleguen a la rama predeterminada. Añade un README que describa la aplicación y cómo ejecutarla localmente si aún no existe. Crea una solicitud de incorporación de cambios con estos cambios e informa de su enlace y de cualquier configuración o permiso de Pages necesario. No combines, habilites la combinación automática, cambies la configuración de Pages ni despliegues. Detente y espera a mi revisión.
```

## Revisa el flujo de trabajo y la solicitud de incorporación de cambios

1. Confirma que el README se añade solamente si el repositorio aún no tiene uno.
2. Revisa los cambios de la solicitud de incorporación de cambios, incluidos los pasos de compilación y despliegue del flujo de trabajo, sus activadores y sus permisos.
3. Confirma que el flujo de trabajo se despliega desde la rama predeterminada y no desde una solicitud de incorporación de cambios sin combinar.
4. Solicita las correcciones necesarias y revisa el diff actualizado. Espera a que superen las comprobaciones necesarias de la solicitud de incorporación de cambios antes de autorizar la combinación.

## Autoriza la combinación y el despliegue

> [!WARNING]
> La siguiente indicación autoriza al agente a combinar la solicitud de incorporación de cambios revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solamente después de completar la revisión y confirmar el repositorio y la solicitud de incorporación de cambios. La configuración de aprobaciones puede permitir estas acciones sin otra petición de confirmación.

Reemplaza `<PR_NUMBER>` por el número de la solicitud de incorporación de cambios que has revisado y, después, envía esta indicación independiente:

```plaintext
He revisado la solicitud de incorporación de cambios <PR_NUMBER> de este repositorio y autorizo su combinación y despliegue. Habilita GitHub Pages mediante GitHub Actions, combina esa solicitud de incorporación de cambios únicamente después de que superen las comprobaciones necesarias y supervisa el despliegue hasta que termine correctamente. Informa de la URL final del sitio web publicado. Si no tienes permiso para habilitar Pages o combinar, indícame exactamente qué debo aprobar o hacer; no informes de que ha terminado correctamente hasta que el sitio esté activo.
```

![Diagrama de tres etapas: una solicitud de incorporación de cambios de space-quiz combinada; una ejecución correcta de GitHub Actions «Deploy website» con los pasos Build website, Upload artifact y Deploy to Pages; y el cuestionario espacial activo en tuusuario.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Verifica el despliegue

1. Sigue la ejecución de despliegue de GitHub Actions hasta que termine correctamente.
2. Abre la URL indicada y confirma que el cuestionario espacial se carga.

Si el agente no puede habilitar Pages ni combinar la solicitud de incorporación de cambios, sigue las instrucciones específicas que te proporcione. No consideres completa la tarea hasta que termine el despliegue y el sitio activo se cargue.

## Resumen y próximos pasos

Tu cuestionario espacial ya está disponible como sitio activo y has comprobado el despliegue en lugar de confiar en el informe del agente. Continúa con [la Lección 13: Repaso y próximos pasos][next-lesson].

[next-lesson]: ../13-review/
