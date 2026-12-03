# hngr-storming

**[English](#english) · [Español](#español) · [Українська](#українська)**

---

## English

A [Claude Code](https://claude.com/claude-code) skill that runs a feature brainstorm as **HTML review pages** instead of a thread of chat questions.

Each round is one published page with cards, diagrams, radio options and a comment field under every point. The page builds a reply prompt from your choices and comments. You press **Send** and the reply goes straight back to the Claude Code session, or you copy it and paste it into the chat.

It was built for the HNGR projects (`hngr-mobile`, `hngr-backend`, `hngr-landing`), but the approach works for any project. Replace the project names in `SKILL.md` and it is yours.

### Why

Reviewing a whole picture is faster than answering one question at a time. On a page you see the mechanism, comment exactly where you disagree, and stay silent where you agree.

### How it works

1. You invoke `/hngr-storming` and describe the feature.
2. Claude reads the relevant code and documents, then publishes a page as a private claude.ai Artifact:
   - **open questions** with 2–4 options, the recommended one first;
   - **points**: a play-back of what Claude understood, with every decision Claude made on its own tagged "my call", so a default you never chose is visible;
   - **"what is missing"**: a free-form card for everything else.
3. You answer on the page. The reply prompt at the bottom updates as you type.
4. You press **Send** (or **Copy** and paste it into the chat).
5. Claude updates the design and publishes the next round to the same URL, or moves on once everything is approved.

The substance of the process is [`superpowers:brainstorming`](https://github.com/obra/superpowers): nothing is built before the design is approved, and the handoff goes to `superpowers:writing-plans`. This skill changes only the medium.

### The Send button

The button uses the Artifact `comments` capability (`sendToClaude`). It posts the generated prompt as a comment on the reply block, and the platform delivers that comment to the Claude Code session that published the page. Claude answers in the chat and in the comment thread.

- The button appears only when a session can receive it: Claude Code is running and watching the artifact, and you can edit the artifact.
- The first press asks for comment permission once.
- Text over 4 KiB is not sent. The page tells you, and you copy it instead.
- **Copy** always stays as the fallback.

### Install

```bash
git clone https://github.com/appsprintllc/hngr-storming.git ~/.claude/skills/hngr-storming
```

Requirements:
- Claude Code with Artifacts (claude.ai account);
- the [superpowers](https://github.com/obra/superpowers) plugin (`superpowers:brainstorming`, `superpowers:writing-plans`).

### Files

| File | What it is |
|---|---|
| `SKILL.md` | the skill: when it triggers, how a round is built, how a reply is taken |
| `assets/page-template.html` | the page template: styles, card kinds, and the script that builds the reply prompt and sends it |

The page text is Ukrainian by default. To use another language, translate the static strings in the template and the `CFG.t` wording in its script.

### License

[MIT](LICENSE)

---

## Español

Una skill de [Claude Code](https://claude.com/claude-code) que lleva una lluvia de ideas sobre una funcionalidad como **páginas HTML de revisión**, en lugar de una cadena de preguntas en el chat.

Cada ronda es una página publicada con tarjetas, diagramas, opciones de radio y un campo de comentario bajo cada punto. La página arma un prompt de respuesta a partir de tus elecciones y comentarios. Pulsas **Enviar** y la respuesta vuelve directamente a la sesión de Claude Code, o la copias y la pegas en el chat.

Se creó para los proyectos HNGR (`hngr-mobile`, `hngr-backend`, `hngr-landing`), pero el enfoque sirve para cualquier proyecto. Cambia los nombres de los proyectos en `SKILL.md` y es tuya.

### Por qué

Revisar el panorama completo es más rápido que responder una pregunta tras otra. En una página ves el mecanismo, comentas justo donde no estás de acuerdo y no dices nada donde sí lo estás.

### Cómo funciona

1. Invocas `/hngr-storming` y describes la funcionalidad.
2. Claude lee el código y los documentos relevantes y publica una página como Artifact privado de claude.ai:
   - **preguntas abiertas** con 2–4 opciones, la recomendada primero;
   - **puntos**: lo que Claude entendió, con cada decisión que tomó por su cuenta marcada como «mi elección», para que veas cualquier valor por defecto que no elegiste;
   - **«qué falta»**: una tarjeta libre para todo lo demás.
3. Respondes en la página. El prompt de respuesta de abajo se actualiza mientras escribes.
4. Pulsas **Enviar** (o **Copiar** y lo pegas en el chat).
5. Claude actualiza el diseño y publica la siguiente ronda en la misma URL, o continúa cuando todo está aprobado.

El fondo del proceso es [`superpowers:brainstorming`](https://github.com/obra/superpowers): no se construye nada antes de aprobar el diseño, y el traspaso va a `superpowers:writing-plans`. Esta skill solo cambia el medio.

### El botón Enviar

El botón usa la capacidad `comments` de los Artifacts (`sendToClaude`). Publica el prompt generado como comentario en el bloque de respuesta, y la plataforma entrega ese comentario a la sesión de Claude Code que publicó la página. Claude responde en el chat y en el hilo del comentario.

- El botón aparece solo cuando una sesión puede recibirlo: Claude Code está en marcha y vigila el artifact, y tú puedes editar el artifact.
- La primera pulsación pide permiso para comentar una sola vez.
- Un texto de más de 4 KiB no se envía. La página te lo indica y lo copias en su lugar.
- **Copiar** siempre queda como alternativa.

### Instalación

```bash
git clone https://github.com/appsprintllc/hngr-storming.git ~/.claude/skills/hngr-storming
```

Requisitos:
- Claude Code con Artifacts (cuenta de claude.ai);
- el plugin [superpowers](https://github.com/obra/superpowers) (`superpowers:brainstorming`, `superpowers:writing-plans`).

### Archivos

| Archivo | Qué es |
|---|---|
| `SKILL.md` | la skill: cuándo se activa, cómo se arma una ronda, cómo se recibe una respuesta |
| `assets/page-template.html` | la plantilla de página: estilos, tipos de tarjeta y el script que arma el prompt de respuesta y lo envía |

El texto de la página está en ucraniano por defecto. Para usar otro idioma, traduce los textos fijos de la plantilla y los textos de `CFG.t` en su script.

### Licencia

[MIT](LICENSE)

---

## Українська

Скіл для [Claude Code](https://claude.com/claude-code), який проводить брейншторм фічі через **HTML-сторінки для рецензії** замість ланцюжка питань у чаті.

Кожен раунд — це одна опублікована сторінка з картками, діаграмами, варіантами відповіді й полем коментаря під кожним пунктом. Сторінка складає текст відповіді з ваших виборів і коментарів. Ви натискаєте **Надіслати**, і відповідь одразу повертається в сесію Claude Code. Або копіюєте її і вставляєте в чат.

Скіл створено для проєктів HNGR (`hngr-mobile`, `hngr-backend`, `hngr-landing`), але підхід працює для будь-якого проєкту. Замініть назви проєктів у `SKILL.md`, і він ваш.

### Навіщо

Переглянути всю картину швидше, ніж відповідати на питання по одному. На сторінці видно механізм, можна прокоментувати саме там, де ви не згодні, і промовчати там, де згодні.

### Як це працює

1. Ви викликаєте `/hngr-storming` і описуєте фічу.
2. Claude читає потрібний код і документи, потім публікує сторінку як приватний Artifact на claude.ai:
   - **відкриті питання** з 2–4 варіантами, рекомендований — першим;
   - **пункти**: як Claude зрозумів задачу, де кожне рішення, яке Claude ухвалив сам, позначене «мій вибір», щоб ви бачили кожне значення за замовчуванням, якого не обирали;
   - **«чого бракує»**: вільна картка для всього іншого.
3. Ви відповідаєте на сторінці. Текст відповіді внизу оновлюється, поки ви пишете.
4. Ви натискаєте **Надіслати** (або **Скопіювати** і вставляєте в чат).
5. Claude оновлює опис і публікує наступний раунд за тим самим посиланням або йде далі, коли все затверджено.

Суть процесу — [`superpowers:brainstorming`](https://github.com/obra/superpowers): нічого не будується до затвердження опису, а далі робота переходить до `superpowers:writing-plans`. Цей скіл змінює лише форму.

### Кнопка «Надіслати»

Кнопка використовує можливість Artifact `comments` (`sendToClaude`). Вона публікує згенерований текст як коментар до блоку відповіді, а платформа доставляє цей коментар у сесію Claude Code, яка опублікувала сторінку. Claude відповідає в чаті та в треді коментаря.

- Кнопка з'являється, лише коли сесія може її прийняти: Claude Code запущено, він стежить за артефактом, а у вас є право редагувати артефакт.
- Перше натискання один раз просить дозвіл на коментування.
- Текст понад 4 КБ не надсилається. Сторінка про це скаже, і ви скопіюєте його.
- **Скопіювати** завжди лишається запасним варіантом.

### Встановлення

```bash
git clone https://github.com/appsprintllc/hngr-storming.git ~/.claude/skills/hngr-storming
```

Потрібно:
- Claude Code з Artifacts (акаунт claude.ai);
- плагін [superpowers](https://github.com/obra/superpowers) (`superpowers:brainstorming`, `superpowers:writing-plans`).

### Файли

| Файл | Що це |
|---|---|
| `SKILL.md` | сам скіл: коли спрацьовує, як будується раунд, як приймається відповідь |
| `assets/page-template.html` | шаблон сторінки: стилі, типи карток і скрипт, який складає текст відповіді та надсилає його |

Текст сторінки за замовчуванням український. Для іншої мови перекладіть статичні рядки шаблону та тексти `CFG.t` у його скрипті.

### Ліцензія

[MIT](LICENSE)
