# 🌱 hngr-storming

**Haz una lluvia de ideas sobre una funcionalidad con Claude Code en una página de revisión, no en un largo hilo de chat.**

[![License: MIT](https://img.shields.io/badge/license-MIT-B4DC7F)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-1F261B)](https://claude.com/claude-code)
[![Live demo](https://img.shields.io/badge/demo-live-FFA0AC)](https://appsprintllc.github.io/hngr-storming/demo/)

[English](README.md) · **Español** · [Українська](README.uk.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/round-dark.png">
  <img alt="Una página de ronda: el título, la leyenda de etiquetas y una pregunta abierta con tres opciones, la recomendada seleccionada" src="docs/images/round-light.png">
</picture>

## 💡 Por qué

Responder una pregunta por mensaje es lento y oculta el panorama completo. Con esta skill, Claude pone todas las preguntas y suposiciones de una ronda en **una sola página**. Ves el plan entero, comentas solo donde no estás de acuerdo y envías tu respuesta con un clic.

Creada por [AppSprint](https://appsprintllc.com) mientras trabajamos en [HNGR](https://apphngr.com).

## ▶️ Pruébala

**[Abrir la demo en vivo →](https://appsprintllc.github.io/hngr-storming/demo/)**

Es una ronda ya rellenada para una app inventada de cuidado de plantas. Elige opciones, escribe un comentario y mira cómo se rehace la respuesta de abajo. No se envía nada: la demo no tiene una sesión de Claude detrás, así que solo ofrece **Copy**.

La demo está en inglés; las páginas reales usan el idioma de la conversación.

## 🔄 Cómo funciona

```mermaid
flowchart LR
  A["💬 Describes una funcionalidad"] --> B["🔎 Claude lee el código"]
  B --> C["📄 Página de ronda"]
  C --> D["✍️ Eliges y comentas"]
  D -->|"📨 Enviar"| E["🤖 Claude Code"]
  E -->|"siguiente ronda, mismo enlace"| C
  E -->|"todo aprobado"| F["📝 Diseño → plan → construcción"]
```

Cada página de ronda tiene:

- ❓ **Preguntas abiertas** con 2–4 opciones, la recomendada primero
- 🏷️ **Etiquetas «mi elección»** en cada decisión que Claude tomó por su cuenta, para que veas cualquier valor por defecto que no elegiste
- 🆕 **Etiquetas «nuevo»** en lo que todavía no existe
- 📊 **Diagramas** donde un flujo se entiende mejor viéndolo que leyéndolo
- 💬 **Un campo de comentario** bajo cada punto. Vacío significa «de acuerdo»
- 🧾 **Una respuesta generada** que reúne tus respuestas y comentarios

No se construye nada hasta que apruebas el diseño. El proceso de fondo es [`superpowers:brainstorming`](https://github.com/obra/superpowers); esta skill solo cambia cómo te llegan las preguntas.

## 🧪 Ejemplo de respuesta

Este es el texto que arma la demo a partir de una opción elegida, una respuesta libre y un comentario:

```text
My reply on the watering reminders plan.

Open question “Reminder timing”: Send one morning digest at 8:00 listing every plant due today.
Open question “Snooze”: not decided yet, remind me about it.
Open question “Travel mode”: Pause reminders and let me share today’s list with whoever is watering.

Changes and comments:
1. [Reminder flow] Skip the digest on days with only one plant due. Send that one plant as a normal push.

Everything I did not mention is approved. Update the design with these comments and answers, briefly show what changed, and do not move on until I confirm.
```

## 📨 El botón Enviar

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/reply-dark.png">
  <img alt="El bloque de respuesta: el texto generado con los botones Send, Copy y Clear comments" src="docs/images/reply-light.png">
</picture>

**Enviar** publica la respuesta como comentario en la página mediante la capacidad `comments` de los Artifacts (`sendToClaude`). El comentario llega a la sesión de Claude Code que publicó la página, y Claude responde en el chat y en el hilo del comentario.

El botón solo aparece cuando una sesión puede recibirlo: Claude Code está en marcha y vigila la página, y tú puedes editarla. La primera pulsación pide permiso para comentar.

> [!TIP]
> Una respuesta de más de 4 KB no se puede enviar así. La página te lo indica, y usas **Copiar** y la pegas en el chat. **Copiar** siempre funciona.

## 🚀 Instalación

```bash
git clone https://github.com/appsprintllc/hngr-storming.git ~/.claude/skills/hngr-storming
```

Luego ejecuta `/hngr-storming` en Claude Code y describe tu funcionalidad.

Necesitas:
- Claude Code con Artifacts (una cuenta de claude.ai)
- el plugin [superpowers](https://github.com/obra/superpowers) (`superpowers:brainstorming`, `superpowers:writing-plans`)

> [!NOTE]
> La skill se escribió para HNGR y sus páginas están en ucraniano por defecto. Para usarla en otro producto, cambia las menciones de HNGR en `SKILL.md`. Para cambiar el idioma, traduce los textos fijos de la plantilla y los textos de `CFG.t` en su script. La [demo](docs/demo/index.html) es una versión en inglés que puedes copiar.

## 📁 Archivos

| Archivo | Qué es |
|---|---|
| `SKILL.md` | La skill: cuándo se activa, cómo se arma una ronda, cómo se recibe una respuesta |
| `assets/page-template.html` | La plantilla de página: estilos, tipos de tarjeta y el script que arma y envía la respuesta |
| `docs/demo/index.html` | La demo en vivo, una ronda en inglés para una app inventada |

## 📄 Licencia

[MIT](LICENSE) © AppSprint LLC
