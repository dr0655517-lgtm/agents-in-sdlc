---
title: "Lección 8 - Crear y combinar la PR de la funcionalidad"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil QA y las pruebas de forma conjunta y, después, crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Tu implementación del filtrado, las actualizaciones de instrucciones, la actualización de la habilidad, el perfil de aseguramiento de calidad (QA) y las pruebas están guardados en una sola rama. Es el momento de revisarlos juntos y abrir una solicitud de incorporación de cambios. Tú combinaste tú mismo la solicitud de valoraciones por estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente dividiríamos la funcionalidad, las actualizaciones de instrucciones, la actualización de la habilidad y el agente QA en varias PR. Para simplificar el taller, has mantenido el flujo completo de filtrado y calidad en una conversación y una rama, y todo ese trabajo se incluye en esta PR.

En esta lección podrás:

- aprender qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- inspeccionar el cambio completo de la funcionalidad y las pruebas de verificación.
- crear la PR de filtrado.
- habilitar Agent Merge solo después de la revisión y confirmar que se combina la PR.

## Escenario

A lo largo del flujo de filtrado, has utilizado Copilot para planificar, implementar y verificar una funcionalidad. Tailspin Toys ahora quiere automatizar el trabajo restante de la PR, manteniendo la autorización de la combinación bajo el control de la persona desarrolladora.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una solicitud de extracción. Cuando lo habilitas, Copilot trabaja para resolver lo que bloquea la PR: corrige las comprobaciones de integración continua (CI) que fallen, responde a los comentarios de revisión y reorganiza cuando sea necesario; después, habilita la combinación automática de GitHub si el repositorio lo permite.

Hasta ahora has seleccionado tú **Merge pull request**. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de habilitar Agent Merge.

## Utiliza Agent Merge para gestionar la PR

Con todo el código creado, revisémoslo juntos, crea la PR y permite que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el diálogo de agentes introduciendo `/agent`.
3. Selecciona **Default** en la lista de opciones y presiona <kbd>Enter</kbd>.
4. Crea una nueva PR con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo termine correctamente, realizará la combinación.
7. Comprueba que aparece un mensaje de Copilot similar a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite aprobaciones necesarias, protecciones de rama, colas de combinación, configuración del repositorio ni permisos ausentes. Si está bloqueado, lee el motivo indicado y completa manualmente la combinación revisada cuando el repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo, incluida la generación de código, las pruebas y validación del código y, ahora, el proceso de solicitudes de incorporación de cambios. Has:

- aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- inspeccionado el cambio completo de la funcionalidad y las pruebas de verificación.
- creado la PR de filtrado.
- habilitado Agent Merge solo después de la revisión y confirmado que se ha combinado la PR.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para el contexto, los modelos, el uso compartido y la delegación opcional a la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
