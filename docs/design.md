# harec-cz — design

A static, offline-capable study app for the Czech amateur radio exam (ČTÚ), class A (HAREC), built
on the official question pool. Beside the quiz sits a theory book: read it, interact with its
simulations, or listen to it as audio on the go.

## Why another tool

[HamOtazky.cz](https://hamotazky.cz) and [HAREC do kapsy](https://github.com/rudi1984/HAREC_do_kapsy)
already serve the pool; the second is the class A slice of the first's data. Both are on the
08/2025 pool. For class A that costs one wrong answer (Grónsko "OX, XP", now "OX"); for class N
HamOtazky is materially wrong (about 26 questions missing, about 10 showing the class A answer).
What this app adds for class A:

- formulas typeset as text (10⁶, I², R₁, ∞), not `10^6` and `I^2`;
- every question mapped to ČTÚ's own class / subject / section / number;
- progress that survives a new pool release;
- a sourced theory book that explains the questions, with simulations, and audio for listening
  with the screen off.

## The source

- Pool: "Otázky včetně správných odpovědí pro písemné testy radioamatérů", Vložka č. 1 k čj.
  26 273/2025-613, version 05/2026, edited 25. 5. 2026.
  <https://ctu.gov.cz/sites/default/files/obsah/Prukazy/amaterske_zkousky_faq_05-2026.pdf>,
  linked from <https://ctu.gov.cz/druhy-prukazu>.
- ČTÚ publishes **only the correct answer** to each question. The exam offers three options with
  exactly one correct (vyhláška 157/2005 Sb., § 5(3)), but the wrong ones are never published
  (zkušební řád, Art. 11(4)).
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

### Scope and order

Class A only for now. Every record carries its class, so class N is a switch later. When it comes,
A and N stay separate records: about 20 identical stems have a different N answer.

1. **First build:** parser, data, Study Mode, progress, offline, Czech and English interface.
2. **Technical chapters** of the book (10), researched then written, with question notes linking
   into them.
3. **Audio pipeline** and the listening test, on those chapters.
4. **Mock exam.**
5. **Regulations and operating chapters.**
6. **Callsign game.**
7. **English content** of the book and notes.
8. **Simulations** embedded in chapters.
9. **Unofficial English translations** of the questions.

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

- **One VitePress site**, on the pattern of [16ESPD](https://github.com/dr14-make/16ESPD)'s site
  and Pages workflow: the quiz is a Vue app on a page, the book is Markdown chapters, and
  simulations are Vue components embedded in chapters. No Slidev: it scales a fixed 16:9 canvas
  (unreadable on a phone held upright), fixes slide order at build time (no shuffle, no "mistakes
  only") and shows speaker notes only in presenter mode.
- **Study Mode.** Pick a section; questions come unseen first, then wrong ones, then the rest,
  shuffled within each group. Filters: only mistakes, ČTÚ order. Tap an option, see right or wrong
  at once, then the question's note.
- **Progress is an answer log** in the browser: append-only entries of
  `{id, pool, chosen, correct, at}`. Seen, mastered (3 correct in a row) and weak are derived from
  it, as are per-section progress bars, the personal playlist and later spaced repetition. Export
  and import as a JSON file.
- **Offline from the start**: a PWA caching the site and `questions.json`, with a "new version,
  reload" prompt when the data changes. Audio is cached per chapter on request, not precached.
- **Notes.** A question's note is one or two lines plus a link to the heading in the book that
  explains it; one Markdown file per question, keyed by permanent ID, marked reviewed or draft.

### Czech and English

Both languages are designed in from the first build, even where content is written in Czech
first:

- interface strings in one file per language, switched in the app;
- every chapter, note and research-derived text exists as a Czech/English pair of files;
- audio and the podcast feed are built per language;
- questions always show the official Czech; an unofficial English translation may show beneath
  them later.

### Book

- **Two audiences.** The book prepares for the exam and also serves as an introduction to radio
  for anyone interested, with no background assumed. Chapters explain from zero, and a few
  beginner chapters not tied to a ČTÚ section may precede the exam chapters; the book outline
  research decides which.
- **The book is the main theory text.** One chapter per ČTÚ section: an opening chapter "How the
  exam works", then class A's 19 sections, with the large ones (ČR legislation, abbreviations,
  prefixes) split into parts of roughly 5–15 minutes of audio each.
- **Chapters own their section's questions.** Tagging is automatic from the section; a build
  check lists questions whose note links to no heading, as a coverage gauge.
- **Read, interact, listen.** Simulations and tables sit in the chapter for reading. Markers in
  the Markdown set "read only" content (simulations, tables) and "listen only" content (a spoken
  description of a figure, a table read as sentences), so the audio stands on its own.
- **Personal playlist.** The chapters with at least one question not yet mastered, in book order;
  a chapter drops out once all its questions are mastered.

### Research

- **A research note per chapter before any prose**, in `docs/research/`: the facts each question
  needs, with primary-source citations, and any reusable material with its licence. Reviewed
  before the chapter is written.
- Primary sources: ITU Radio Regulations, CEPT T/R 61-01 and T/R 61-02, vyhláška 157/2005 Sb.,
  zákon 127/2005 Sb., ČTÚ's frequency allocation plan, the IARU Region 1 band plan; ČRK material.
- **Chapters are written fresh from the note** and end with a source list.
  [50ohm.de](https://github.com/DARC-e-V/50ohm-contents-dl) content (CC BY 4.0) is adapted with
  credit where it fits Czech rules. Copyrighted textbooks are used to check facts, never copied.

### Audio

- **Generated at build time in CI**, never by the browser's speech API (it stops when the screen
  locks and has no lock-screen controls). Only chapters whose text changed are regenerated,
  cached by text hash; audio is deployed with the Pages artifact, not committed.
- **Pipeline:** Markdown → spoken-form script → engine adapter → one m4a file per chapter. The
  spoken-form step is driven by a versioned lexicon with tests on tricky sentences:
  - units with Czech numeral agreement ("10 kΩ" → "deset kiloohmů");
  - formulas as sentences ("P = I²·R" → "P se rovná I na druhou krát R");
  - bands ("80 m" → "pásmo osmdesát metrů");
  - Q codes and abbreviations spelled out;
  - callsigns in the Czech spelling alphabet ("OK1ABC" → "Otakar Karel jedna Adam Božena Cyril").
- **Engine is a setting, chosen by a listening test** on the first technical chapter: Azure
  (neural and HD Czech voices, 0.5M characters a month free), Google Chirp 3 HD (1M a month free)
  and Piper `cs_CZ-jirka-medium` (CC0, no account). Piper stays the fallback CI can run without
  a key. Cloud keys live in Actions secrets. Each episode states it is an AI voice.
- **Listening:** an in-app player with lock-screen controls (Media Session) that plays the
  personal playlist, with per-chapter offline download; and a public podcast feed per language
  with every chapter in book order (GitHub Pages serves the byte ranges podcast apps need).
  About 175 MB per language at 48 kbps mono.

### Later features, settled in outline

- **Mock exam** to ČTÚ's rules: per-section draw counts above, 20/40/20 questions, 60 minutes,
  pass at 16/32/16 per subject. Reuses the Study Mode card.
- **Callsign game**: spell a generated callsign (`OK1ABC`, `DL5XY/p`) word by word against a
  timer, tapping options or typing, Czech or international. Streaks and best time stored locally;
  every spelled letter counts toward that letter's card.
- **Simulations** in chapters. About 33 technical questions gain from a Dyad circuit model (DC
  circuits, diodes and Zener, reactance and phase, LC resonance, rectifier, π filter, oscillator,
  meters, matching); about 25 more from a plain JS visual (modulation, aliasing, superhet
  arithmetic, SWR, antenna patterns). Per model, choose live WASM or results precomputed into
  JSON: the one Dyad WASM module built so far is 14.4 MB, heavy for a phone.

## Licensing

- Code: MIT.
- Book, notes, research notes, errata, overrides, generated cards and audio: CC BY 4.0, crediting
  adapted CC BY sources such as 50ohm.de.
- ČTÚ question text: credited to ČTÚ with its reference number; no licence claimed. It is plausibly
  an official work excluded from copyright (zákon 121/2000 Sb., § 3), not confirmed.
