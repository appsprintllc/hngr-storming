# 🌱 hngr-storming

**Брейншторм фічі з Claude Code на сторінці для рецензії, а не в довгому ланцюжку повідомлень.**

[![License: MIT](https://img.shields.io/badge/license-MIT-B4DC7F)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-1F261B)](https://claude.com/claude-code)
[![Live demo](https://img.shields.io/badge/demo-live-FFA0AC)](https://appsprintllc.github.io/hngr-storming/demo/)

[English](README.md) · [Español](README.es.md) · **Українська**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/round-dark.png">
  <img alt="Сторінка раунду: заголовок, легенда позначок і відкрите питання з трьома варіантами, рекомендований обрано" src="docs/images/round-light.png">
</picture>

## 💡 Навіщо

Відповідати на одне питання за повідомлення довго, і за цим губиться загальна картина. З цим скілом Claude збирає всі питання й припущення раунду на **одній сторінці**. Ви бачите весь план, коментуєте лише там, де не згодні, і надсилаєте відповідь одним кліком.

Зроблено в [AppSprint](https://appsprintllc.com) під час роботи над [HNGR](https://apphngr.com).

## ▶️ Спробуйте

**[Відкрити живе демо →](https://appsprintllc.github.io/hngr-storming/demo/)**

Це заповнений раунд для вигаданого застосунку догляду за рослинами. Обирайте варіанти, пишіть коментар і дивіться, як унизу перескладається відповідь. Нікуди нічого не надсилається: за демо не стоїть сесія Claude, тож там є лише **Copy**.

Демо англійською; справжні сторінки говорять мовою розмови.

## 🔄 Як це працює

```mermaid
flowchart LR
  A["💬 Ви описуєте фічу"] --> B["🔎 Claude читає код"]
  B --> C["📄 Сторінка раунду"]
  C --> D["✍️ Ви обираєте й коментуєте"]
  D -->|"📨 Надіслати"| E["🤖 Claude Code"]
  E -->|"наступний раунд, те саме посилання"| C
  E -->|"усе затверджено"| F["📝 Опис → план → реалізація"]
```

На кожній сторінці раунду є:

- ❓ **Відкриті питання** з 2–4 варіантами, рекомендований — першим
- 🏷️ **Позначка «мій вибір»** на кожному рішенні, яке Claude ухвалив сам, щоб ви помітили значення за замовчуванням, якого не обирали
- 🆕 **Позначка «нове»** на тому, чого ще немає
- 📊 **Діаграми** там, де процес легше побачити, ніж прочитати
- 💬 **Поле коментаря** під кожним пунктом. Порожнє означає «згоден»
- 🧾 **Згенерована відповідь**, яка збирає ваші відповіді й коментарі

Нічого не будується, доки ви не затвердите опис. В основі процесу — [`superpowers:brainstorming`](https://github.com/obra/superpowers); цей скіл змінює лише те, як питання доходять до вас.

## 🧪 Приклад відповіді

Цей текст демо складає з одного обраного варіанта, однієї відповіді своїми словами й одного коментаря:

```text
My reply on the watering reminders plan.

Open question “Reminder timing”: Send one morning digest at 8:00 listing every plant due today.
Open question “Snooze”: not decided yet, remind me about it.
Open question “Travel mode”: Pause reminders and let me share today’s list with whoever is watering.

Changes and comments:
1. [Reminder flow] Skip the digest on days with only one plant due. Send that one plant as a normal push.

Everything I did not mention is approved. Update the design with these comments and answers, briefly show what changed, and do not move on until I confirm.
```

## 📨 Кнопка «Надіслати»

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/reply-dark.png">
  <img alt="Блок відповіді: згенерований текст і кнопки Send, Copy та Clear comments" src="docs/images/reply-light.png">
</picture>

**«Надіслати»** публікує відповідь як коментар на сторінці через можливість Artifact `comments` (`sendToClaude`). Коментар приходить у сесію Claude Code, яка опублікувала сторінку, і Claude відповідає в чаті та в треді коментаря.

Кнопка з'являється, лише коли сесія може її прийняти: Claude Code запущено, він стежить за сторінкою, а у вас є право її редагувати. Перше натискання просить дозвіл на коментування.

> [!TIP]
> Відповідь понад 4 КБ так не надіслати. Сторінка про це скаже, і ви натиснете **«Скопіювати»** та вставите текст у чат. **«Скопіювати»** працює завжди.

## 🚀 Встановлення

```bash
git clone https://github.com/appsprintllc/hngr-storming.git ~/.claude/skills/hngr-storming
```

Потім запустіть `/hngr-storming` у Claude Code і опишіть фічу.

Потрібно:
- Claude Code з Artifacts (акаунт claude.ai)
- плагін [superpowers](https://github.com/obra/superpowers) (`superpowers:brainstorming`, `superpowers:writing-plans`)

> [!NOTE]
> Скіл написано для HNGR, і його сторінки за замовчуванням українською. Для іншого продукту замініть згадки HNGR у `SKILL.md`. Для іншої мови перекладіть статичні рядки шаблону й тексти `CFG.t` у його скрипті. [Демо](docs/demo/index.html) — готова англійська версія, з якої можна взяти переклад.

## 📁 Файли

| Файл | Що це |
|---|---|
| `SKILL.md` | Сам скіл: коли спрацьовує, як будується раунд, як приймається відповідь |
| `assets/page-template.html` | Шаблон сторінки: стилі, типи карток і скрипт, який складає й надсилає відповідь |
| `docs/demo/index.html` | Живе демо, англійський раунд для вигаданого застосунку |

## 📄 Ліцензія

[MIT](LICENSE) © AppSprint LLC
