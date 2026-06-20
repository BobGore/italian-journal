# Italian Journal - TiddlyWiki Development Log

## Completed

| Date | Area | Description |
|------|------|-------------|
| 2026-06-19 | Infrastructure | TiddlyWiki 5.4.0 built via npm `tiddlywiki` package, empty edition (not server edition — server edition causes 404 sync errors on TiddlyHost), hosted at italian-journal.tiddlyhost.com |
| 2026-06-19 | Vocab | Core vocab schema — one tiddler per Italian word (title = Italian word itself, e.g. `famiglia` not `vocab_famiglia`), fields: `italian`, `english`, `category`, `notes`, `leitner-box` (0–5), `leitner-cycle` (0+), Tag: Vocab |
| 2026-06-19 | Vocab | Leitner logic — pass at box 5 → box 0 cycle+1, auto-cycling, words never retired |
| 2026-06-19 | Vocab | `AddVocab` form — create new vocab tiddlers |
| 2026-06-19 | Vocab | `VocabList` table — browse all vocab tiddlers |
| 2026-06-19 | Vocab | `VocabFlashcards` — Leitner-based review: show Italian word, reveal English, pass/fail |
| 2026-06-19 | Journal | Daily journal tiddlers titled `YYYY-MM-DD DayName` (e.g. `2026-06-18 Thursday`), Tag: Journal, format: ✓/✗ prefix per sentence, correction after pipe: `✗ original \| correction` |
| 2026-06-19 | Journal | `ItalianJournalStats` — days written, total sentences, correct, errors, accuracy %, per-day breakdown table |
| 2026-06-19 | Journal | Roberto il robot workflow — write sentences in TW → paste to Claude → Claude corrects as Roberto il robot persona → paste back; corrections shown as `correzioni:` in italics, Roberto replies in character in Italian |
| 2026-06-19 | Tools | `CheckVocab` tool — paste Italian text → tokenise → compare against Vocab tiddlers → show unmatched words with WordReference (`wordreference.com/iten/{word}`) and Google Translate links |

## To Do

| Date | Area | Description | Priority |
|------|------|-------------|----------|
| 2026-06-19 | Phrases | Phrases schema — one tiddler per phrase, fields: `italian`, `english`, `category`, `notes`, `multiple-answers`, `reference-link`, `leitner-box`, `leitner-cycle`, Tag: Phrase, same Leitner 0–5 auto-cycling as vocab | High |
| 2026-06-19 | Phrases | `PhraseFlashcards` — show Italian phrase, reveal English, pass/fail | High |
| 2026-06-19 | Phrases | Enter ~64 phrases from Google Sheets (Phrases tab); categories seen: Questions, Response, Course | High |
| 2026-06-19 | Verbs | Verb schema — one tiddler per verb (title = infinitive), Tag: Verb, fields: `english`, `auxiliary` (avere/essere), `past-participle`, `gerundio`, `group` (-are/-ere/-ire), `irregular`, `reflexive` | High |
| 2026-06-19 | Verbs | Conjugation fields per person per tense — e.g. `presente-io`, `presente-tu`, `presente-lui`; Phase 1: indicativo-presente, indicativo-passato-prossimo, condizionale-presente, imperativo | High |
| 2026-06-19 | Verbs | Reflexive verb display — auxiliary always essere, prepend mi/ti/si/ci/vi/si automatically | High |
| 2026-06-19 | Verbs | Tense entry dashboard — all tenses shown green (entered) or grey (not yet), click tense to open entry form | High |
| 2026-06-19 | Verbs | Verb flashcard — card = verb+tense combination tracked independently in Leitner; front: infinitive + tense name; back: full conjugation table, say aloud, self-mark pass/fail; whole-tense pass/fail (one wrong person = fail); target: 100 verbs × 2 tenses = 200 cards | High |
| 2026-06-19 | Verbs | Phase 2 tenses (add later): indicativo-imperfetto, indicativo-futuro, indicativo-trapassato, indicativo-passato-remoto, condizionale-passato, all congiuntivo tenses | Low |
| 2026-06-19 | Handouts | Handout schema — one tiddler per handout, Tag: Handout, fields: `date`, `source` (Cinzia/Italianissimo/etc), `topic`, `subtopic`, `type` (compiti/esercizi/reference/grammar), `status` (new/reviewed), `drive-link`, `notes`; files in Google Drive: `drive.google.com/drive/folders/193Q7LRJP5ZkpMSgNfijD7qdSs10IlJOX` | Medium |
| 2026-06-19 | Handouts | Handouts index tiddler with filtering by type/topic/status | Medium |
| 2026-06-19 | Grammar | Grammar notes — Tag: Grammar, fields: `topic`, `level` (beginner/intermediate), `source`; linked from relevant vocab/verb/phrase tiddlers | Low |
| 2026-06-19 | Roberto | Roberto il robot as built tool — if implemented, use srcdoc iframe + `window.parent.$tw.wiki` pattern; Bob types in Italian → `correzioni:` in italics if error → Roberto replies in Italian → session saved to dated tiddler → child tiddler for vocab/learning summary; options: (A) local 1B model via WebLLM, (B) Claude API, (C) current chat workflow — option C working well in practice, decision pending | Low |
| 2026-06-19 | Stats | Journal stats enhancements — word count, streak tracking | Low |
| 2026-06-19 | Stats | Vocab stats — words by category, words by Leitner box | Low |
| 2026-06-19 | Stats | Verb stats — tenses entered per verb, coverage percentage | Low |

## Technical Notes — Hard-Won Filter Syntax

| Discovery | Detail |
|-----------|--------|
| Lowercase operator | `lowercase[]` not `lower[]` |
| search-replace syntax | `search-replace:g:regexp[pattern],[replacement]` — two separate bracket params, NOT comma inside one bracket |
| Character classes in regexp | `[.,]` inside regexp breaks TW's bracket parser — use chained single-char replacements instead: `search-replace:g:regexp[\.],[ ]search-replace:g:regexp[\,],[ ]` |
| Newline split | `splitregexp[\n]` works; `split[\n]` does not |
| Counting combined filter results | `+[count[]]` syntax needed: `[filter1] [filter2] +[count[]]` |
| `$vars` with count | `{{{ filter1 filter2 +[count[]] }}}` — needs `+[count[]]` suffix, not just `count[]` at the end |
| Trailing newline in .tid file | Trailing newline in text field causes `$reveal type="match"` to silently fail — always write tid files without trailing newline after content |
| `$list` with non-tiddler items | `$list variable="w"` works correctly with non-tiddler string items |
| Vocab lookup pattern | `[tag[Vocab]get[italian]match<w>count[]]` is the reliable pattern for vocab lookup |
| Variable URL construction | In `<a href={{{ ... }}}>` use `addsuffix<w>` for variable URL construction |
| Double-escaped ampersands | Static tiddler template test renders double-escaped ampersands — test harness artifact, not a real bug in the full single-file build |
