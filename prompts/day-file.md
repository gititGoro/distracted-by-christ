# Prompt for writing one day file

Replace `{DATE}` with the UTC date (YYYY-MM-DD) of the file to write.

```
Write the day file for "Distracted by Christ" for {DATE}. The site keeps three of them, yesterday.md, today.md and tomorrow.md, one per UTC date; put this one in whichever slot is dated {DATE} (or follow the rotation in the repo's CLAUDE.md). Keep the exact format of the current files.

- Front matter: date (YYYY-MM-DD), day (the liturgical day's name), memorial (or blank), season, colour (green | violet | white | red | rose | black), psalter week.
- # Aspirations: 2 to 4 short aspirations that suit the day or feast.
- # Homilies: 5 or 6 entries. First the day's Gospel, then the coming Sunday's, then passages that fit the season. Each entry: "## Reference | label", the passage as "> " lines, then "### Father | Work, section" and two short paragraphs of commentary from a Father or Doctor (the Office of Readings is a good source). Quote real text. Mark any paraphrase "(adapted)".
- # Litany | Name: the full litany as "- invocation | response" lines (a line without "|" repeats the last response), then the closing prayer. Choose by feast; otherwise by weekday: Sunday Holy Name, Monday Holy Spirit, Tuesday the Holy Angels or the Precious Blood, Wednesday St Joseph, Thursday the Blessed Sacrament, Friday the Sacred Heart, Saturday Loreto. Put the reason on a "! " line.
- No saints section: saint quotations no longer go in the day files. They live in saints.md, where the daily run adds 5 new ones, each from a saint drawn at random from saint-roster.txt, with an exact source and never invented (see "Add 5 saint quotes" in CLAUDE.md).
- # Hours: "## Lauds", "## Terce", "## Sext", "## None", "## Vespers", "## Compline", each split into "### Step | note" parts (opening, hymn, each psalm with its antiphon as a "! " line, reading, responsory, Gospel canticle, intercessions, Our Father, prayer, dismissal), following the psalter week, with psalm headings as "Psalm 50 (51)" (Vulgate number, then Hebrew).
- Translations: quote all Scripture from the Douay-Rheims (Challoner); for psalms the Douay or the Coverdale psalter (Book of Common Prayer 1662) may be used. Both are public domain. Never use the RSV, NRSV, NABRE, ESV, Jerusalem Bible, Grail psalms or any ICEL text (antiphons, collects, intercessions), which are copyrighted. Antiphons are verses from the same public-domain translation; prayers are old public-domain translations or your own translation from the Latin.
Return only the file.
```
