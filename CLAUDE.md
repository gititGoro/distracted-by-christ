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

0. Get `T` with `date -u +%F`, and the three target dates T−1, T, T+1. Read the `date:` of each
   existing day file.
1. **Normal run** (the previous run landed on T−1, so the files hold T−2, T−1, T):
   - Pre-shuffle check: `tomorrow.md`'s `date` must equal T. If it does not, do not shuffle; go to
     *Self-heal* below.
   - `today.md` → `yesterday.md`, then `tomorrow.md` → `today.md` (`git mv`, or copy and overwrite).
   - Write a new `tomorrow.md` for T+1 (see *Writing one day file*).
   - Post-shuffle check: the three `date:` values are exactly T−1, T, T+1.
2. **Self-heal** (a missed run, a double run, a late merge, or a bootstrap): for each slot
   (yesterday = T−1, today = T, tomorrow = T+1), if any existing file already holds that slot's
   date, move it into that slot; otherwise write that slot fresh. A file whose date is not one of
   the three is discarded. Fresh slots are written as in *Writing one day file*. **Never shuffle blindly**: a second blind shuffle on the same day would
   put T+1's texts in `today.md` and lose yesterday. A second run on the same UTC day finds every
   slot correct and is a **no-op**: it writes and commits nothing.
3. **Bootstrap** (no day files yet, or all stale) is just self-heal with nothing to reuse: write
   all three for T−1, T, T+1.
4. **Add 5 saint quotes** to `saints.md` (see the next section). This runs even when the day
   files needed no change.
5. `python3 build.py`, then stage by name the day files you changed, `saints.md` if you added to
   it, and `index.html`, and commit as `Update for YYYY-MM-DD`, where the date is `tomorrow.md`'s
   date (T+1). Push. A run that changed nothing commits nothing.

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
     `colour` (green | violet | white | red | rose | black), `psalter`.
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
     go on `! ` lines. Use a public-domain or freely usable translation (RSV/Douay style).

## Rules

- **Never invent a quotation.** Quote real text with an exact source. A paraphrase is marked
  `(adapted)`. If unsure of a passage, choose one you are sure of.
- Edit `src/template.html`, never `index.html` directly; always rebuild.
- If the layout or format has changed, follow the current day files and `src/template.html`
  rather than this file, and update this file to match.
- `library.md` changes only when asked (new chaplet, new series, playlist URLs).
- `saints.md` only grows: the daily step appends to it; existing quotations are never edited or
  removed unless asked. `saint-roster.txt` changes only when asked.
- Stage files by name; never `git add -A`.
