# CLAUDE.md

Static devotional page. No dependencies, no framework. See README.md for the file layout.

Besides the three day files and `library.md`, two files feed the "From the saints" card:

- `saints.md`: the cumulative collection of saint quotations, one `# Saints` heading, items in
  `## Saint | Work, section` form, each daily batch appended at the end under
  `<!-- added YYYY-MM-DD -->`. It only grows; never remove or rewrite an existing quotation.
  The page shows it newest first.
- `saint-roster.txt`: the saints the daily step draws from, one per line, `#` lines are group
  headers. Every entry is a saint who left recorded words. The name in a `saints.md` heading is
  spelled exactly as in the roster. Extend the roster by hand, or in a run only when asked.

Page layout: the homily leaves on the left; on the right the Aspiration card, the "From the
saints" card and, below it, the Scratchpad card (`#notes`); then chaplet, hours, litany, "in a
year" and the endless feed. The scratchpad is reader-side only: per-day notes in the browser's
`localStorage` under `dbc:notes:v1`. No repo file feeds it, and the daily run never touches it. The
saints card's bookmarks are reader-side too: an array of `name|title` heading keys in the
browser's `localStorage` under `dbc:favs:v1`, shown as a separate saved list (in bookmark order)
reached from the card; the card's own list keeps the collection order. They rely on each
`saints.md` heading staying unique and unchanged, which the never-edit rule already guarantees.

The header shows "Updated <date>, <HH:MM> UTC" under the site name: the newest `updated:` front
matter value among the three day files. Every commit of a run stamps all three files with the same
time (see *Committing*), so the stamp says when the site as a whole last changed, whichever day a
reader is shown. A missing stamp just hides the line.

`fonts/` holds the self-hosted woff2 fonts and their OFL licences. It is static: the daily run
never touches it, and `build.py` does not inline it (the page references it by relative URL).

## The three-day buffer

The site keeps three day files, `yesterday.md`, `today.md` and `tomorrow.md`. Each holds the texts
for one absolute calendar date, named by the `date:` in its front matter. **Every date is a UTC
calendar date.** The page picks whichever file is dated for the reader's own local date, so a
reader in any timezone (UTC−12 to UTC+14 is always within ±1 day of UTC) sees their own day
without the server knowing where they are. If none matches, it shows the nearest one with a
"texts are for <date>" banner.

The scheduled run fires daily at **00:10 UTC** (cron `10 0 * * *`, UTC).

### Date rule (the single source of truth)

A run at UTC instant `t` produces this target state, nothing else:

```
T = date -u +%F                       # UTC date of the run. Never TZ=..., never plain `date`.
yesterday.md   date: T-1              # date -u -d "$T -1 day" +%F
today.md       date: T
tomorrow.md    date: T+1              # the UTC date of t + 24h
```

## "Update it for the day" (the daily rotation)

Commit as you go: every finished day file is committed and pushed on its own (see *Committing*
below), so a run that is cut off part-way loses only the file it was writing. A day file is never
committed half-written.

**Slots are never emptied.** `build.py` reads all three slot files every time, so all three must
exist at every `python3 build.py` and every commit. Between slots, files are **copied** (`cp`),
never moved (`git mv`, `mv`): a slot keeps its old file until its replacement is copied over it,
or a finished draft is `mv`ed over it. No slot file is ever deleted; a file that is not wanted is
simply overwritten. `git add` by name records a copy just as it records a move.

**Interim commits may publish a stale or duplicate slot.** Between the commits of one run, a slot
can still hold its old date, or two slots can hold the same date (e.g. `28, 29, 28`). That is
acceptable: the page picks the file dated for the reader's day and otherwise the nearest one with a
"texts are for" banner, so a stale or duplicate slot never shows a reader wrong-day texts as
current. It is never a partial file, and the run's last commit leaves exactly T−1, T, T+1.

0. Get `T` with `date -u +%F`, and the three target dates T−1, T, T+1. Read the `date:` of each
   existing day file.
1. **Normal run** (the previous run landed on T−1, so the files hold T−2, T−1, T):
   - Pre-shuffle check: `tomorrow.md`'s `date` must equal T. If it does not, do not shuffle; go to
     *Self-heal* below.
   - `cp today.md yesterday.md`, then `cp tomorrow.md today.md` (copies, in that order; never
     `git mv`). `tomorrow.md` still holds T until it is overwritten. Do not commit yet: the shuffle
     is committed together with the new `tomorrow.md`, never on its own. A shuffle-only commit
     would leave the buffer at T−1, T, T with no T+1.
   - Write a new `tomorrow.md` for T+1 (see *Writing one day file*: it is drafted in
     `.draft-<T+1>.md` and `mv`ed over `tomorrow.md` only when finished).
   - Post-shuffle check: the three `date:` values are exactly T−1, T, T+1.
   - Commit and push: `yesterday.md`, `today.md`, `tomorrow.md` and `index.html`, as
     `Update for <T+1>: tomorrow (<T+1>)`.
2. **Self-heal** (a missed run, a double run, a late merge, or a bootstrap): for each slot
   (yesterday = T−1, today = T, tomorrow = T+1), if any existing file already holds that slot's
   date, reuse it in that slot; otherwise write that slot fresh. A file whose date is not one of
   the three is overwritten. Fresh slots are written as in *Writing one day file*. **Never shuffle
   blindly**: a second blind shuffle on the same day would put T+1's texts in `today.md` and lose
   yesterday. A second run on the same UTC day finds every slot correct and is a **no-op**: it
   writes and commits nothing. Steps, in this order:
   1. **Keep**: for every slot to be reused, copy its source file first to `.draft-keep-<date>.md`
      (`cp`; gitignored). Every source is saved before any slot is overwritten, so no reuse can be
      lost to an earlier copy, whatever order the old files are in.
   2. **Reuse**: `cp .draft-keep-<date>.md <slot>.md` for each reused slot. Do not commit yet.
   3. **Write the fresh slots** one at a time, in the order today (T), tomorrow (T+1), yesterday
      (T−1): draft `.draft-<date>.md`, `mv` it over the slot, then commit and push as
      `Update for <T+1>: <slot> (<that file's date>)`. The first of these commits also carries the
      reused slots. Each commit stages all three slot files and `index.html`. Slots not yet
      written still hold their old (stale) files, so the build always finds all three.
   4. If there are reused slots but no fresh slot, commit the three slot files and `index.html`
      once, as `Update for <T+1>: <slots> (moved)`.
   5. Delete the `.draft-keep-*.md` files (never staged in any case).

   Example, the run at T = 2026-11-29 with the files at 26, 27, 28 (the previous run failed): keep
   `tomorrow.md` (28) as `.draft-keep-2026-11-28.md`; reuse it with `cp` over `yesterday.md`
   (files now 28, 27, 28); write today (29) and commit (28, 29, 28); write tomorrow (30) and commit
   (28, 29, 30). `build.py` finds all three files at both commits.
3. **Bootstrap** (no day files yet, or all stale) is self-heal with nothing to reuse: write all
   three for T−1, T, T+1 in the order above, committing after each. If a slot file **does not
   exist at all** (a fresh checkout without day files), first `cp` the first finished file into
   every missing slot as a stand-in before its commit, so `build.py` can read all three; each
   stand-in is overwritten later by its own fresh file. Stand-ins are duplicate slots, as
   described above.
4. **Add 5 saint quotes** to `saints.md` (see the next section). This runs even when the day
   files needed no change.
5. If `saints.md` changed, commit `saints.md`, the three slot files (for the stamp) and
   `index.html` as `Update for <T+1>` and push. A run that changed nothing commits nothing.

### Committing

Each commit in the steps above is made the same way:

1. Stamp all three slot files with the current UTC time, replacing any older `updated:` line
   (it goes straight after `psalter:`):

   ```
   U=$(date -u +%FT%H:%MZ)
   for f in yesterday today tomorrow; do
     sed -i '/^updated:/d' $f.md
     sed -i "0,/^psalter:.*/s//&\nupdated: $U/" $f.md
   done
   ```
2. `python3 build.py`.
3. Stage by name only the files that commit lists, plus the three slot files and `index.html`. Never `git add -A`, and
   never stage a draft (`.draft-*.md` is gitignored).
4. `git commit -m "<message>"`, then `git push`. If the push is rejected because `main` moved,
   `git pull --rebase`. If `index.html` conflicts, never hand-merge it: `python3 build.py`,
   `git add index.html`, `git rebase --continue`. Then push.

`<T+1>` in every message is `tomorrow.md`'s target date, so `git log --grep "Update for <T+1>"`
finds all of one run's commits.

## Add 5 saint quotes (once per UTC day)

1. `T=$(date -u +%F)`. If `grep -qF "<!-- added $T -->" saints.md`, skip this step: today's batch
   is already in. A second run on the same day adds nothing.
2. Draw 5 saints:
   `grep -v '^#' saint-roster.txt | grep -v '^[[:space:]]*$' | shuf -n 5`
   (if `shuf` is unavailable: `… | sort -R | head -n 5`).
3. For each drawn saint, first list what `saints.md` already has from them:
   `grep -F "## <Saint> |" saints.md`. Then choose one quotation you are certain is genuine and
   that is not already there, with an exact source (work plus book, chapter, section, letter or
   number). **Never invent a quotation.** A paraphrase is marked `(adapted)` in the source.
4. If you cannot give a quotation for a drawn saint with confidence, or every one you are sure of
   is already in `saints.md`, draw a replacement for that slot (`… | shuf -n 1`, skipping saints
   already in this batch) and repeat. Never fill a slot with an invented or doubtful quotation,
   and never add one that is already present.
5. Append the 5 at the end of `saints.md`, after a blank line, as:

   ```
   <!-- added T -->
   ## St Name As In Roster | Work, section
   The quotation.
   ```

   with a blank line between items. Use the roster spelling of the name exactly.
6. Missed days are not backfilled: one batch per run, dated the run's own UTC day.

## Writing one day file (for date X)

1. Work out that date's liturgical day for the Roman Rite (General Roman Calendar): weekday name,
   feast or memorial, season, liturgical colour, psalter week (week of Ordinary Time mod 4;
   Advent/Lent/Easter weeks start at week I), and the Mass readings.
2. Write the day file in the exact format of the current ones:
   - Front matter: `date` (YYYY-MM-DD, the UTC date the file is for), `day`, `memorial` (blank if none), `season`,
     `colour` (green | violet | white | red | rose | black), `psalter`, `updated` (UTC time of
     the last commit, `YYYY-MM-DDTHH:MMZ`; set by the stamp in *Committing*, not by hand).
   - `# Aspirations`: 2 to 4 that suit the day or feast. Generic ones live in `library.md`.
     A line of Scripture is quoted word for word, with its reference: never change the speaker's
     person ("my words" stays "my words"). To pray a verse back to God, say so plainly
     ("Lord, your words will not pass away") or choose another aspiration.
   - `# Homilies`: 5 or 6. The day's Gospel first, then the coming Sunday's, then passages that
     fit the season. Each: `## Reference | label`, the passage as `> ` lines, then
     `### Father | Work, section` and two short paragraphs. Prefer the Office of Readings.
   - `# Litany | Name`: the whole litany as `- invocation | response` lines (a line without `|`
     repeats the last response), then the closing prayer. Choose by feast; otherwise by weekday:
     Sunday Holy Name, Monday Holy Spirit, Tuesday Holy Angels or Precious Blood, Wednesday
     St Joseph, Thursday Blessed Sacrament, Friday Sacred Heart, Saturday Loreto. Give the
     reason on a `! ` line.
   - No saints section: day files no longer carry saint quotations. Those go in `saints.md`
     (see *Add 5 saint quotes*). Older day files may still have one; the page ignores it while
     `saints.md` loads.
   - `# Hours`: `## Lauds`, `## Terce`, `## Sext`, `## None`, `## Vespers`, `## Compline`, each
     split into `### Step | note` parts following the psalter week. Antiphons and instructions
     go on `! ` lines.
3. Follow *Translations* and *Drafting section by section* below.

### Translations (public domain only)

Day files are published, so every text in them is either public domain or written fresh.

- **All Scripture** (Homilies passages, Scripture aspirations, readings, responsories, the
  Benedictus, Magnificat and Nunc Dimittis) is quoted from the **Douay-Rheims Bible, Challoner
  revision**. Psalms and Old Testament canticles come from the Douay-Rheims (Challoner) or, if
  you prefer it for a psalm, the **Coverdale psalter of the Book of Common Prayer (1662)**. Both
  are public domain. Keep the translation's own wording ("thee", "thou", "hath").
- **Never use** the RSV, NRSV, RSV-CE, NABRE, NAB, ESV, NIV, Jerusalem or New Jerusalem Bible,
  the Grail psalms, or any ICEL text (the Liturgy of the Hours and Missal translations: antiphons,
  intercessions, collects, responsories, the modern Confiteor). They are all under copyright.
- **Antiphons** are a verse or half-verse from the same public-domain translation, or an old
  public-domain antiphon translation. Never ICEL wording.
- **Prayers** (collects, intercessions, the closing prayer of a litany): an old public-domain
  translation, or your own plain translation from the Latin marked `(from the Latin)` in the step
  note, or, for intercessions, your own words. **Hymns**: a public-domain translation (J. M. Neale,
  Edward Caswall, John Chandler and the like).
- **Psalm numbering**: the Douay follows the Vulgate (Greek) numbering, one behind the Hebrew for
  most of the psalter. Headings give the Vulgate number first and the Hebrew in parentheses,
  whichever psalter the text comes from: `### Psalm 50 (51)`, `### Psalm 91 (92) | vv. 2-5`. Verse
  numbers follow the Douay. Where the two numbers agree (Psalms 1-8 and 148-150), give one:
  `### Psalm 8`.
- **Fathers and Doctors** in Homilies keep their rule: quote real text with an exact source, or
  mark it `(adapted)`.

### Drafting section by section

Never write a whole day file in one output. Build it in a draft and move it into its slot only
when it is finished, so no slot (and no commit) ever holds a partial file.

1. Draft path: `.draft-X.md` in the repo root (gitignored, never staged, never served).
2. Write it in this order, each as a separate write (create, then append with `cat >> … <<'EOF'`
   or an edit). **Keep every write well under 100 lines**; split anything longer.
   1. Front matter, the header comment and `# Aspirations`.
   2. `# Homilies`: two or three homilies per write.
   3. `# Litany | Name`, with its `! ` reason line and closing prayer.
   4. `# Hours`, then each hour as its own write (`## Lauds`, `## Sext`, `## Compline` …). Split
      a long hour in two: opening to the last psalm, then reading to the dismissal.
3. **Avoid content-filter blocks.** Long verbatim runs of fixed text (a whole litany, a long
   psalm or hymn) are what get blocked (`Output blocked by content filtering policy`). Write them in
   parts of about 12 lines. Text a current day file already carries word for word (the hymns,
   Benedictus, Nunc Dimittis, the Compline responsory and Marian antiphon) is copied from it with
   `sed -n 'A,Bp' <slot>.md >> .draft-X.md` rather than retyped.
4. **Delegate section writes to subagents.** A content-filter block ends the session that
   produced the blocked text, so in a scheduled run the main session never writes a section's
   text itself. It writes the front matter and `# Aspirations`, then hands each later section
   (each group of homilies, the litany, each hour) to a fresh subagent (the `Agent` tool), one at a
   time, in the order of step 2. Give the subagent only a specification, never the text:
   - the draft path and the section's place in it (it appends with `cat >> … <<'EOF'`);
   - what to write: the passages, Father and work, litany name, or hour, psalms and antiphon
     choices, and the format rules and *Translations* rules from this file that apply to it;
   - to write in parts of about 12 lines, to copy text a current day file already carries
     (`sed -n 'A,Bp'`), and to reply with only the line count it added, never the text.

   Then check the draft with `tail`/`grep` (not by printing whole sections), and note its line
   count before each subagent starts. A local, interactive session may write sections itself.
5. **If a subagent fails**, it gets up to **two retries**, so the section has three attempts in
   all. A blocked subagent ends without reporting back, so the main session sees an error or a
   missing reply. Before each retry, it works out what went wrong and changes the plan, so the
   retry is never the same request again:
   - **Find where it stopped.** Compare the draft with its line count from before the subagent
     started, and `grep` the headings it added. Each `cat >>` part is written whole, so the
     finished parts can stay. The retry continues from the first missing part, and its
     specification says which lines are already there.
   - **Guess the cause from what is missing.** A part that stopped partway through a long fixed
     text (a litany, a psalm, a hymn) suggests length, so the retry writes in parts of about 6
     lines. A part that stopped on one particular passage or quotation suggests that passage, so
     the retry uses a different passage, Father or psalm, a shorter quotation, or an `(adapted)`
     paraphrase where the rules allow one. A subagent that added nothing at all may have failed
     for a reason unrelated to the text. Retry it once unchanged before changing the content.
   - **Narrow the job.** Split what is left into smaller subagents, for example one homily or
     one psalm each, so another failure costs less.
   - **Clean up only what is broken.** If the draft ends with an incomplete line or a heading with
     nothing under it, cut back to the last whole part (`head -n <count>` into a temporary file,
     then `mv`).

   After the second retry fails, stop trying that section. Keep its heading, write the `! `
   omission line (see below), and go on to the next section. Count retries per section, not
   per run, so one hard section does not use up the retries for the rest.
6. **If a write is blocked in the main session**, how often to retry depends on where the run is:
   - **Scheduled run** (started by the cloud scheduled task "Distracted by Christ — daily update":
     its prompt says it was fired by that routine). Section text is written by subagents (step 5).
     A block in the main session itself usually ends the run, so the main session keeps its own
     output to specifications and checks.
   - **Local, interactive session** (a person asked for it in their own terminal). Retry as often
     as is useful, each time in smaller parts or with a different passage or a shorter quotation.

   If a section still cannot be written, keep its heading and write under it a `! ` line saying
   the section is omitted today (`! The second homily is omitted today.`), and carry on with the
   next section. Do not abandon the file.
7. Check the draft before moving it: front matter `date: X`, and the headings `# Aspirations`,
   `# Homilies`, `# Litany |`, `# Hours` and every hour the current day files carry, are all
   present, e.g. `grep -c '^# \(Aspirations\|Homilies\|Litany\|Hours\)' .draft-X.md` gives 4.
8. Only then `mv .draft-X.md <slot>.md` and commit it as *Committing* describes.

## Rules

- **Never invent a quotation.** Quote real text with an exact source. A paraphrase is marked
  `(adapted)`. If unsure of a passage, choose one you are sure of.
- Edit `src/template.html`, never `index.html` directly; always rebuild.
- If the layout or format has changed, follow the current day files and `src/template.html`
  rather than this file, and update this file to match. **Exception: translations.** *Translations*
  above always wins over the wording of the current day files. Older files may still quote the RSV
  or ICEL texts; never copy from them. They are not rewritten: they roll off the buffer within
  three days.
- Write each day file section by section in a draft, and commit each finished file on its own
  (see *Drafting section by section* and *Committing*).
- Never empty a slot: copy between slots (`cp`), never `git mv`/`mv`, and never delete a slot
  file, so `python3 build.py` finds all three at every commit.
- `library.md` changes only when asked (new chaplet, new series, playlist URLs).
  "In a year" series take `start:`, `days:`, `url:` (the link, `{day}` replaced) and optionally
  `list:` (a YouTube playlist id, played in-page) with `offset:` (playlist position minus day, or
  `day:offset` pairs where intros break it). The format is described at the top of `library.md`.
- `saints.md` only grows: the daily step appends to it; existing quotations are never edited or
  removed unless asked. `saint-roster.txt` changes only when asked.
- Stage files by name; never `git add -A`.
