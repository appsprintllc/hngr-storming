# 🌱 hngr-storming

**Brainstorm a feature with Claude Code on a review page, not in a long chat thread.**

[![License: MIT](https://img.shields.io/badge/license-MIT-B4DC7F)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-1F261B)](https://claude.com/claude-code)
[![Live demo](https://img.shields.io/badge/demo-live-FFA0AC)](https://appsprintllc.github.io/hngr-storming/demo/)

**English** · [Español](README.es.md) · [Українська](README.uk.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/round-dark.png">
  <img alt="A round page: the title, a legend of tags, and an open question with three options, the recommended one selected" src="docs/images/round-light.png">
</picture>

## 💡 Why

Answering one question per message is slow, and it hides the big picture. With this skill, Claude puts every question and every assumption for a round on **one page**. You see the whole plan, comment only where you disagree, and send your answer back in one click.

Built by [AppSprint](https://appsprintllc.com) while working on [HNGR](https://apphngr.com).

## ▶️ Try it

**[Open the live demo →](https://appsprintllc.github.io/hngr-storming/demo/)**

It's a filled-in round for a made-up plant-care app. Pick options, type a comment, and watch the reply at the bottom rebuild itself. Nothing is sent anywhere: the demo has no Claude session behind it, so it only offers **Copy**.

## 🔄 How it works

```mermaid
flowchart LR
  A["💬 You describe a feature"] --> B["🔎 Claude reads the code"]
  B --> C["📄 Round page"]
  C --> D["✍️ You pick and comment"]
  D -->|"📨 Send"| E["🤖 Claude Code"]
  E -->|"next round, same link"| C
  E -->|"all approved"| F["📝 Design → plan → build"]
```

Every round page has:

- ❓ **Open questions** with 2–4 options, the recommended one first
- 🏷️ **"my call" tags** on every decision Claude made on its own, so a default you never chose is easy to spot
- 🆕 **"new" tags** on things that don't exist yet
- 📊 **Diagrams** where a flow is easier to see than read
- 💬 **A comment field** under every point. Empty means "agree"
- 🧾 **A generated reply** that collects your answers and comments

Nothing gets built until you approve the design. The process underneath is [`superpowers:brainstorming`](https://github.com/obra/superpowers); this skill changes only how the questions reach you.

## 🧪 Example reply

This is the text the demo builds from one picked option, one free-text answer and one comment:

```text
My reply on the watering reminders plan.

Open question “Reminder timing”: Send one morning digest at 8:00 listing every plant due today.
Open question “Snooze”: not decided yet, remind me about it.
Open question “Travel mode”: Pause reminders and let me share today’s list with whoever is watering.

Changes and comments:
1. [Reminder flow] Skip the digest on days with only one plant due. Send that one plant as a normal push.

Everything I did not mention is approved. Update the design with these comments and answers, briefly show what changed, and do not move on until I confirm.
```

## 📨 The Send button

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/reply-dark.png">
  <img alt="The reply block: the generated text with Send, Copy and Clear comments buttons" src="docs/images/reply-light.png">
</picture>

**Send** posts the reply as a comment on the page through the Artifact `comments` capability (`sendToClaude`). The comment goes to the Claude Code session that published the page, and Claude answers in the chat and in the comment thread.

The button only appears when a session can receive it: Claude Code is running and watching the page, and you can edit the page. The first press asks for permission to comment.

> [!TIP]
> A reply over 4 KB can't be sent this way. The page tells you, and you use **Copy** and paste it into the chat instead. **Copy** always works.

## 🚀 Install

```bash
git clone https://github.com/appsprintllc/hngr-storming.git ~/.claude/skills/hngr-storming
```

Then run `/hngr-storming` in Claude Code and describe your feature.

You'll need:
- Claude Code with Artifacts (a claude.ai account)
- the [superpowers](https://github.com/obra/superpowers) plugin (`superpowers:brainstorming`, `superpowers:writing-plans`)

> [!NOTE]
> The skill was written for HNGR and its pages are in Ukrainian by default. To use it for another product, replace the HNGR mentions in `SKILL.md`. To change the language, translate the static strings in the template and the `CFG.t` texts in its script. The [demo](docs/demo/index.html) is an English version you can copy from.

## 📁 Files

| File | What it is |
|---|---|
| `SKILL.md` | The skill: when it triggers, how a round is built, how a reply is taken |
| `assets/page-template.html` | The page template: styles, card kinds, and the script that builds and sends the reply |
| `docs/demo/index.html` | The live demo, an English round for a made-up app |

## 📄 License

[MIT](LICENSE) © AppSprint LLC
