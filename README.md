# Distracted by Christ

A single scrolling page to keep open in a browser tab instead of a social feed: a short prayer
when you open the tab, gospel homilies from the Church Fathers, saint quotes, pray-along chaplets,
the Liturgy of the Hours, a litany for the day, "in a year" series and an endless feed.
Your browser remembers your place in all of it.

Below the saint quotes is a scratchpad for thoughts while reading. It keeps one note per local
calendar day (a new day starts blank, and the arrows step back through earlier days that have a
note), saved as you type. Notes live only in this browser's `localStorage` (key `dbc:notes:v1`):
nothing is sent or collected, they are not available on other devices, and clearing the browser's
data erases them. A note still open when midnight passes stays on its own day: the next time you
click or type in the pad, it clears for the new day and a short message says which day kept your
note and that ‹ steps back to it.

On the "From the saints" card, the bookmark at the top right saves the quote you are reading as a
favourite (filled when bookmarked; press again to remove it). Bookmarking never moves a quote: the
card keeps the collection order, newest first. Your bookmarks form a separate saved list, reached
through the "n saved" pill beside the ‹ n of N › control. In saved mode the arrows step through your
saved quotes in the order you bookmarked them, the card is tinted, and the pill reads "Back to all N";
each list remembers its own place for the day. Bookmarks live only in this browser's `localStorage`
(key `dbc:favs:v1`), like the notes.

The homily, "From the saints", Liturgy of the Hours and litany sections each have a small save icon
(a downward arrow) in their heading that saves that prayer as a PDF: the homily slide you are on with all
its commentary, the quote you are reading with its source, the part of the hour you are on (the icon is
hidden when the hour is finished or missing) or the whole litany with its closing prayer. It opens the
browser's print dialog showing only that prayer, dark on white with the day at the top, where you
choose **Save as PDF**; the suggested file name is the prayer's title and the date. No library is
loaded and nothing is sent anywhere. The Rosary and other step-by-step chaplets have no save icon.

In the pray-along chaplet, **Auto** steps through the prayers by itself, silently turning each word red as
it is "read" at the speed you pick (1 slowest, 10 fastest, remembered in this browser) and pausing
briefly before the next prayer; it is off whenever the page loads and switches itself off at the end
of the chaplet or when the day changes.

## Files

| File | What it is |
|---|---|
| `yesterday.md`, `today.md`, `tomorrow.md` | The day's texts for three UTC dates (T−1, T, T+1). Rolled forward every day at 00:10 UTC. The page shows the one dated for the reader's local date. |
| `library.md` | Fixed texts: prayers, chaplets, rosary mysteries, aspirations, "in a year" series. An "in a year" series with a `list:` playlist id (and `offset:`) plays its day in an in-page player; without one, it links to `url:`. The format is described at the top of the file. |
| `saints.md` | The "From the saints" collection. Five new quotations are added every day and none are removed; the page shows the newest first. |
| `saint-roster.txt` | The saints the daily run draws five from at random: the Doctors and Fathers of the Church and many more, one per line. |
| `src/template.html` | The page itself (HTML, CSS, JS), including the scratchpad card and the save-as-PDF print layout (`savePDF`, `@media print`). Edit this, never `index.html`. |
| `prompts/day-file.md` | A standalone prompt for writing a single day file by hand. Not shown on the page. |
| `build.py` | Inlines `library.md`, `saints.md` and the three day files into `index.html`. |
| `index.html` | Built output. Committed so it can be opened or hosted as-is. |
| `fonts/` | Self-hosted web fonts: Google Fonts' latin and latin-ext woff2 files for Cormorant Garamond (600, 700) and EB Garamond (400, 400 italic, 600), with their SIL Open Font License texts (`OFL-*.txt`). Static; publish it alongside `index.html`. |

## Use

```bash
python3 build.py        # after any edit to a day file, library.md, saints.md or the template
xdg-open index.html     # or open it in any browser; works from disk
```

When served over http(s) (S3, GitHub Pages, `python3 -m http.server`) the page fetches the day
files, `library.md` and `saints.md` live and uses them instead of its inlined copies, so a host can update
the day files on their own. Opened from disk it uses the inlined copies.

The fonts are self-hosted from `fonts/`, so loading the page sends nothing to Google or any
other third party. Videos in the "in a year" section load from YouTube only when you press play.
Markdown files are fetched with `cache:'no-cache'`: the browser revalidates them on every load, so
an unchanged file costs a `304` with no body while a rotated day file always arrives fresh.
Opened from disk, some browsers (Firefox, with its strict `file://` origin policy) may refuse the
fonts in `fonts/` and fall back to Georgia/serif; the page still works fully.

## Daily update

Every date is a UTC calendar date. A scheduled Claude task runs daily at **00:10 UTC** and rolls
the buffer forward: `today.md` is copied over `yesterday.md`, `tomorrow.md` over `today.md`, and a
new `tomorrow.md` is written for the UTC date 24 hours ahead. Files are copied, never moved, so all
three always exist and every interim build succeeds. Before and after the shuffle it checks the
dates, so a missed or doubled run heals itself instead of corrupting the buffer. Each day file is
drafted section by section outside the served files and moved into its slot only when finished,
then committed and pushed on its own, so a run that is cut off loses only the file it was writing
and never publishes a half-written one. All Scripture is quoted from the public-domain
Douay-Rheims (Challoner), with the Douay or Coverdale psalter for the psalms. The same run
draws five saints at random from `saint-roster.txt` and adds one genuine quotation from each to
`saints.md`, once per UTC day. `CLAUDE.md` holds the procedure.

Every commit of the run stamps all three day files with an `updated:` time, and the header shows
it under the site name ("Updated 4 Dec 2026, 03:40 UTC"). If that time is not from shortly after
00:10 UTC today, the run did not finish.

Why three files cover everyone: local time runs from UTC−12 to UTC+14, so a reader's local date is
always within a day of the UTC date. Between runs the buffer holds T−1, T and T+1. In the ten
minutes before a run (T−2, T−1, T) every reader's date is still T−1 or T. Readers stay covered through the run and the Pages deploy, as long as
the run lands within about ten hours.

Scheduled task (cloud `/schedule`):

- Cron: `10 0 * * *` (UTC)
- Prompt:

  ```
  In the distracted-by-christ repo, update it for the day: follow the daily rotation in CLAUDE.md
  ("Update it for the day") exactly. Use UTC dates only (date -u +%F). Check the three day files'
  dates before and after the shuffle and self-heal rather than shuffling blindly; if every slot
  already holds the right date, leave them alone. Write each day file section by section in a
  draft and quote only the public-domain translations CLAUDE.md names. Add today's 5 saint quotes
  to saints.md as CLAUDE.md describes (skip if today's batch is already there). Rebuild with
  python3 build.py, then commit and push to main as CLAUDE.md describes: one commit per finished day file,
  staged by name, every message starting "Update for <tomorrow.md's date>". If nothing changed,
  commit nothing.
  ```

You can also ask Claude to "update it for the day" by hand. A shorter prompt for writing a single
day file is in `prompts/day-file.md`.

## Hosting

Served by GitHub Pages from `main` (repo root) at https://distractedbychrist.com/ (the `CNAME`
file names the domain; DNS is on Cloudflare, "DNS only"). The old
https://gititgoro.github.io/distracted-by-christ/ address redirects there.
Every push redeploys. `.nojekyll` stops Pages turning the markdown files into HTML, so the page
can fetch them as-is.
