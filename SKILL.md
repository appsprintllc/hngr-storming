---
name: hngr-storming
description: Brainstorm a new feature, screen or change for the HNGR projects (hngr-mobile, hngr-backend, hngr-landing) as HTML review pages instead of chat questions - each round is one published page with cards, diagrams, radio options, a comment field under every point and a generated reply prompt the person pastes back. Use when invoked as /hngr-storming, or when the person asks for the brainstorm questions "as a page", "as HTML", "with fields", "with a prompt to paste back", or "like the outfits gallery review". For an ordinary brainstorm with no such request, use superpowers:brainstorming instead.
---

# HNGR storming

A wrapper over `superpowers:brainstorming`. The substance is unchanged: find
out what the person wants and why, play it back, mark guesses as guesses, size
the work, write the design and run the builder check for a project, build
nothing before approval, then `superpowers:writing-plans`. This skill changes
only the medium. Instead of one question per chat message, each round is one
HTML review page, and the person answers by pasting back a prompt the page
generates from their choices and comments.

Why: the HNGR owner reviews a whole picture faster than a thread of single
questions. A page lets them see the mechanism, comment exactly where they
disagree, and stay silent where they agree.

## 1. What changes in brainstorming

Invoke `superpowers:brainstorming` and follow it, with these substitutions:

- "One question per message" becomes "one page per round". A round holds every
  question that is ready to be asked and every part that is ready to be played
  back.
- The visual companion (the local browser server) is not used and not offered.
  The page carries the mockups and diagrams.
- "Offer recon" becomes "do the recon, then report it on the page" (section 2).
- Options are allowed up front, because every card has a comment field where
  the person's own words override them. Where no sensible options exist, ask
  for a description in their own words (card kind 1b).
- Builder-check questions that only the person can answer also go out as a
  page, not as a chat message.

Unchanged: the first-message opt-out line, play-back with guesses marked,
sizing, the written design, the builder check, the HARD-GATE, the handoff to
`superpowers:writing-plans`. A quick, clear task still gets done without any
page.

Language follows the person. The HNGR owner writes Ukrainian, so page text is
Ukrainian unless they write in another language; then translate the static
strings in the template and the `CFG.t` wording as well.

## 2. Before the first page

Read the code and documents the request touches (the project `CLAUDE.md`, the
design spec, `mvp.md`, the screens and repositories involved, the backend when
the API or sync is affected). A question about something already decided in
the repo costs the person a round, so settle those yourself and report what
you found as points on the page.

Keep the first round small: only the few questions whose answers change what
gets built, plus a play-back of what you understood from the request and the
recon. Details wait for later rounds.

## 3. Building a round's page

1. Copy `assets/page-template.html` (next to this file) to the brainstorm's
   page file: `<scratchpad>/<slug>-storming.html`, or a temp path when no
   scratchpad exists. Use the same file for every round of this brainstorm, so
   each publish redeploys to the same URL. Never put it in a git repository.
2. Fill the placeholders (table below) and delete the `TEMPLATE:` comments.
   Keep the CSS and the script below the config as they are: the palette is
   HNGR Meadow, and the script is what makes the reply prompt work.
3. Write the cards in this order:
   - **Open questions first.** Each has 2-4 concrete options, the recommended
     one first and marked "(раджу)", each with a line on its consequence. The
     radio `value` is a full sentence, because it is pasted into the reply
     as is.
   - **Points.** Play-back text as short statements. Tag every decision you
     made yourself with "my call" (`tag own`), so a default the person never
     chose is visible and rejectable. Tag what does not exist yet with "new".
     Include a "not in this version" point once scope is known.
   - **"What is missing"** as the last card, always.
4. Add a diagram only where a mechanism, layout, flow or data shape is easier
   to see than read. Load the `artifact-diagramming` skill and draw inline SVG
   with the template's classes, inside a `.scroll` container.
5. Load the `artifact-design` skill (the Artifact tool requires it), then
   publish the file with the Artifact tool and `capabilities: {comments: {}}`
   on the first publish (later publishes omit `capabilities` and keep it).
   This powers the page's "Надіслати" button. Later rounds publish the same
   path. Check the publish result's subscription line: the button reaches this
   session only while it watches the artifact.
6. End the turn with: the link, two or three lines on what is on the page
   (how many open questions, what was decided for them), and the reminder that
   comments live only in their browser until they press "Надіслати" (or copy
   the generated prompt and paste it back here). The first round's message
   also carries the one-line opt-out.

### The "Надіслати" button

The button posts the generated prompt as a comment on the page's reply block
through the `comments` capability's `sendToClaude`, and the platform delivers
it to the Claude Code session that published the page. The page shows the
button only while `canSendToClaude()` answers `available`: the session is
running and watching, and the viewer can edit the artifact (the owner can).
The first press asks the viewer for comment permission once. Text over 4 KiB
is not sent; the page says so and the person copies it instead. "Скопіювати"
always stays as the fallback.

### Placeholders

| Placeholder | What goes there |
|---|---|
| `{{PAGE_TITLE}}` | `<title>`: a name of two to four words |
| `{{EYEBROW}}` | stage and date, e.g. "Питання, раунд 1 · 22 листопада 2026" |
| `{{HEADING}}`, `{{INTRO}}` | what is being decided, in one heading and two or three sentences |
| `{{Q_ID}}`, `{{Q_TITLE}}`, `{{Q_HEADING}}`, `{{Q_CONTEXT}}` | an open question: latin slug (also the radio `name`), short title quoted in the reply, heading, and the facts needed to choose |
| `{{OPT_A_LABEL}}`, `{{OPT_A_SENTENCE}}`, `{{OPT_A_CONSEQUENCE}}`, `{{OPT_B_LABEL}}`, `{{OPT_B_SENTENCE}}`, `{{OPT_B_CONSEQUENCE}}` | an option: label, the full sentence for the reply, what it costs or implies. Add a third or fourth option by copying a `<label>` |
| `{{ASK_ID}}`, `{{ASK_TITLE}}`, `{{ASK_HEADING}}`, `{{ASK_QUESTION}}` | an open question answered in free text (`data-ask`) |
| `{{P1_ID}}`, `{{P1_TITLE}}`, `{{P1_HEADING}}`, `{{P1_CAPTION}}`, `{{P1_DIAGRAM_ARIA}}` | a point with a diagram: slug, short title, heading, caption, what the picture shows |
| `{{BOX_EXISTING}}`, `{{BOX_EXISTING_NOTE}}`, `{{ARROW_LABEL}}`, `{{BOX_NEW}}`, `{{BOX_NEW_NOTE}}`, `{{BOX_HIGHLIGHT}}`, `{{ALT_PATH_LABEL}}` | labels of the sample diagram; replace the whole SVG with the real one |
| `{{P1_STATEMENT_FROM_THE_PERSON}}`, `{{P1_DECISION_BY_CLAUDE}}`, `{{P1_SOMETHING_NEW}}` | the three kinds of line in a point |
| `{{P2_ID}}`, `{{P2_TITLE}}`, `{{P2_HEADING}}`, `{{P2_STATEMENT}}`, `{{P2_DECISION_BY_CLAUDE}}` | a plain point |
| `{{SLUG}}`, `{{ROUND}}` | `CFG.key`: the brainstorm's slug and the round number. Bump the round on every new page, otherwise last round's drafts reappear in the fields |
| `{{SUBJECT}}` | `CFG.subject`: completes "Моя відповідь на ...", e.g. "опис галереї образів" |
| `{{NEXT_STEP}}` | `CFG.next`: what "the next step" is at this stage, e.g. "письмовий опис" or "план реалізації" |

`CFG.doc` has no placeholder: leave it `''` until the design document exists,
then set it to the document's repo path. Each card kind appears once in the
template as a sample; repeat or drop them as the round needs, keeping every
`data-id` unique.

The generated reply names the subject and the document, lists the answer to
every open question, lists comments as numbered `[point title] comment` lines,
and ends with one of three instructions: update and show what changed without
moving on (there are comments); approved, go to the next step (no comments,
every question answered); or a note that open questions are unanswered.

## 4. Taking the reply

The reply arrives one of two ways: pasted into chat, or as a comment sent to
Claude from the page's "Надіслати" button (a turn headed as an artifact comment
on the reply block). Both are the same text. Treat it as the person's answers,
exactly as if they had typed them in chat; they may have edited it by hand,
and their edits win. For a sent comment, also answer in its thread with
`ArtifactComments` in one or two lines (what changed, or that you move on),
and resolve the thread once the round is handled.

1. Update your understanding, and the design document once it exists.
   Everything the reply does not mention is approved as shown.
2. Say briefly in chat what changed.
3. Follow the closing instruction. With comments: publish the updated page
   (same file, round bumped, changed cards first or marked) and wait for
   confirmation. With approval: take the next step brainstorming prescribes -
   more questions as a new round if any remain, otherwise sizing, the written
   design, the builder check, the document handed over for approval, then
   `superpowers:writing-plans`. With unanswered questions: remind them in one
   line and wait.

Publish another page only when there is something to react to. When no
questions remain and nothing changed, proceed in chat.

## 5. What stays in chat

- the one-line opt-out in the first message;
- short status lines (what you are reading, that a reviewer is checking the
  design, what changed after a reply);
- anything the person asks directly - answer there, do not route it to a page.

## 6. Failure modes

- **Nothing to react to.** A page with no open question and no "my call" tag
  is a document, not a round. Either you hid your decisions or the round is
  not needed.
- **Too much at once.** More than about ten cards gets skimmed, and skimmed
  silence reads as agreement. Split the round.
- **Options without a recommendation.** You did the recon; say which you would
  pick and why.
- **Diagrams as decoration.** A picture that restates the list beside it costs
  attention and shows nothing.
- **A new URL each round.** The person keeps one tab; a changed file path
  breaks that and scatters the history.
- **Silence taken as approval.** An open tab is not an answer. Approval exists
  only when the generated prompt (sent from the page, pasted, or a plain chat
  message) comes back, and the
  HARD-GATE holds until then.
