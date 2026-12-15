# harec-cz — design

A static, offline-capable study app for the Czech amateur radio exam (ČTÚ), class A (HAREC), built
on the official question pool. Theory decks with Dyad simulations sit beside the quiz.

## Why another tool

[HamOtazky.cz](https://hamotazky.cz) and [HAREC do kapsy](https://github.com/rudi1984/HAREC_do_kapsy)
already serve the pool; the second is the class A slice of the first's data. Both are on the
08/2025 pool. For class A that costs one wrong answer (Grónsko "OX, XP", now "OX"); for class N
HamOtazky is materially wrong (about 26 questions missing, about 10 showing the class A answer).
What this app adds for class A:

- formulas typeset as text (10⁶, I², R₁, ∞), not `10^6` and `I^2`;
- every question mapped to ČTÚ's own class / subject / section / number;
- progress that survives a new pool release;
- tutor's notes, theory decks and simulations for the technical section.

## The source

- Pool: "Otázky včetně správných odpovědí pro písemné testy radioamatérů", Vložka č. 1 k čj.
  26 273/2025-613, version 05/2026, edited 25. 5. 2026.
  <https://ctu.gov.cz/sites/default/files/obsah/Prukazy/amaterske_zkousky_faq_05-2026.pdf>,
  linked from <https://ctu.gov.cz/druhy-prukazu>.
- ČTÚ publishes **only the correct answer** to each question. The exam offers three options, but
  the wrong ones are never published (zkušební řád, Art. 11(4)).
- One PDF holds both classes: 905 questions, class A 532, class N 373. Numbering restarts in
  every section; there are no global IDs. No images.
- Class A sections (questions in pool / drawn into the test):

  | Subject | Sections |
  |---|---|
  | Předpisy (20 in test) | a ITU 16/6, b CEPT 16/2, c ČR 48/12 |
  | Provoz (40) | a band plan 41/6, b spelling alphabet table/3, c operating skills 30/4, d Q codes 21/4, e abbreviations 140/15, f prefixes 85/8 |
  | Elektrotechnika a radiotechnika (20) | a theory 22/4, b components 11/2, c circuits 15/4, d receivers 15/2, e transmitters 11/2, f antennas 15/1, g propagation 17/1, h measurement 8/1, i interference 9/2, j safety 12/1 |

- Class A passes each subject separately at 16/20, 32/40, 16/20; 60 minutes for the written test.
- Known PDF quirks the parser handles: Symbol-font characters extracted as Private Use Area
  codepoints (U+F057 Ω, U+F06C λ, U+F0B0 °, U+F0A5 ∞, U+F06D μ, U+F025 %); superscripts and
  subscripts as separate 8 pt spans; seven answers without the `- ` marker; one answer split over
  two `- ` lines; A provoz's Q-code section labeled "c)" (it is d); two questions numbered "1." in
  A elektro c); undotted numbers in N elektro d); stems that wrap onto a line starting with a
  number; identical stems with different answers (`/p` and `/m`).

## Decisions

### Scope

- **Class A only for now.** Every record carries its class, so class N is a switch later. When it
  comes, A and N stay separate records: about 20 identical stems have a different N answer.
- **First build: parser, data, Study Mode with tutor's notes, progress, offline.** Then, in order:
  mock exam, notes for the technical section, the callsign game, unofficial English translations
  of questions, theory decks with simulations.

### Data

- **Verbatim text, errata beside it.** The parser keeps ČTÚ's wording exactly. A hand-maintained
  errata file adds a corrected reading and a note, shown as a marker on the card (e.g. N elektro
  a-8 prints "10 W" for 10 Ω). The correct answer is never changed, even where it is doubtful.
- **Permanent IDs from a committed ID map.** Each question gets an ID such as `A-0417`, assigned
  once. On a new PDF the parser matches records to the previous version by normalized text; a
  match keeps its ID, a new question gets a new one, and changed questions are listed for review.
  ČTÚ's reference (`A / provoz / e / 17`) is metadata, shown on the card. Progress, notes and
  overrides key on the permanent ID only.
- **Wrong options are borrowed, not published.** At display time, two options are drawn from
  correct answers of other questions in the same section: never equal to the correct answer,
  preferring the same shape (a number with the same unit, similar length, same kind of item).
  Drawn fresh each time, shuffled with the correct one. An override file holds two hand-written
  wrong options for any question where borrowing reads badly; it is also where a section moves to
  hand-written options later.
- **Spelling alphabet.** Section b) is a table; the test still draws 3 questions from it. It
  becomes 52 generated cards (letter → Czech word, letter → international word), marked as not
  official, with wrong options from other rows.

Record shape, as a sketch:

```json
{
  "id": "A-0417",
  "class": "A",
  "subject": "provoz",
  "section": "e",
  "number": 17,
  "question": "…",
  "answer": "…",
  "generated": false,
  "source": { "pool": "05/2026", "page": 12 }
}
```

### App

- **One npm workspace, on the pattern of
  [16ESPD](https://github.com/dr14-make/16ESPD):** a VitePress site with the quiz as a Vue app,
  and Slidev theory decks per technical section. Simulations are Vue components shared by decks
  and tutor's notes. One Pages workflow builds both into one `dist/`.
- **Not Slidev for the quiz.** Slidev scales a fixed 16:9 canvas (unreadable on a phone held
  upright), its slide order is fixed at build time (no shuffle, no "mistakes only"), and speaker
  notes are visible only in presenter mode. The quiz card plays the slide, and the tutor's note
  that opens after answering plays the speaker note.
- **Study Mode.** Pick a section; questions come unseen first, then wrong ones, then the rest,
  shuffled within each group. Filters: only mistakes, ČTÚ order. Tap an option, see right or wrong
  at once, then the tutor's note.
- **Progress is an answer log** in the browser: append-only entries of
  `{id, pool, chosen, correct, at}`. Seen, mastered (3 correct in a row) and weak are derived from
  it, as are per-section progress bars and later spaced repetition. Export and import as a JSON
  file.
- **Offline from the start**: a PWA caching the site and `questions.json`, with a "new version,
  reload" prompt when the data changes.
- **Language.** Interface and notes switch between Czech and English; interface strings live in
  one file per language. Questions always show the official Czech; an unofficial English
  translation may show beneath them later.
- **Notes.** One Markdown file per question, keyed by permanent ID, in both languages, each marked
  reviewed or draft. Empty in the first build; the 135 technical questions get drafts first.
  Regulations and operating get short per-section notes (band plan, prefixes) rather than one per
  question.

### Later features, settled in outline

- **Mock exam** to ČTÚ's rules: per-section draw counts above, 20/40/20 questions, 60 minutes,
  pass at 16/32/16 per subject. Reuses the Study Mode card.
- **Callsign game**: spell a generated callsign (`OK1ABC`, `DL5XY/p`) word by word against a
  timer, tapping options or typing, Czech or international. Streaks and best time stored locally;
  every spelled letter counts toward that letter's card.
- **Simulations.** About 33 technical questions gain from a Dyad circuit model (DC circuits,
  diodes and Zener, reactance and phase, LC resonance, rectifier, π filter, oscillator, meters,
  matching); about 25 more from a plain JS visual (modulation, aliasing, superhet arithmetic, SWR,
  antenna patterns). Per model, choose live WASM or results precomputed into JSON: the one Dyad
  WASM module built so far is 14.4 MB, heavy for a phone.

## Licensing

- Code: MIT.
- Notes, decks, errata, overrides and generated content: CC BY 4.0.
- ČTÚ question text: credited to ČTÚ with its reference number; no licence claimed. It is plausibly
  an official work excluded from copyright (zákon 121/2000 Sb., § 3), not confirmed.
