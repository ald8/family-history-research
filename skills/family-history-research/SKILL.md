---
name: "family-history-research"
description: "Research a family's history and build a sourced family tree from free archive records, scans and name indexes. Built while tracing Jewish families from Ukraine and Lithuania, so it is strongest for the former Russian Empire and USSR. The method works for other countries too, with untested starting points for sources. Use it whenever someone wants to find ancestors, relatives, a maiden name or a birth, marriage or death record, read an old register, check a kinship claim, or continue an existing tree, even if they only say \"find out about my great-grandfather\"."
license: MIT
---

# Family history research

Build a tree in which every fact can be checked by someone else. This method comes from one real search, for Jewish families from Ukraine and Lithuania, mistakes included. The method fits other families too, but the sources for other countries are untested starting points. If the family is from elsewhere, tell the person so at the start.

Two things ruin family trees: a namesake taken for a relative, and an empty search taken for proof. A third thing ruins the budget: reading scans page by page before anyone has looked for a name index. Most of what follows guards against those three.

**Extra files, read only when you need them:**

| File | Read it when |
| --- | --- |
| [references/former-russian-empire.md](references/former-russian-empire.md) | The family lived in Russia, Ukraine, Belarus, Lithuania or another part of the former Russian Empire or USSR |
| [references/other-countries.md](references/other-countries.md) | The family lived anywhere else. It has starting points for about twenty countries, and a way to build a list for the rest |
| [references/scanned-books.md](references/scanned-books.md) | You are about to go through a scanned book page by page |

## 1. Before searching

Ask the person, in one message:

1. Who to start from: full name, maiden name, dates, places, religion or community if it is known.
2. What the family has: certificates, letters, gravestones, photos with their backs and studio stamps, an older tree, notes from an earlier search.
3. Which genealogy sites they have accounts on.
4. Whether they will pay for anything.

Read all of it first, above all any earlier search log. Repeating a finished search wastes hours, and family papers often hold the detail that later identifies the right record.

Use these defaults if the person has not said otherwise, and tell them which ones you chose.

| Point | Default |
| --- | --- |
| Cost | Free sources only |
| Public user-made trees | Not used, even as a hint, unless the person allows it |
| Accounts, forms that ask for contacts | Ask first, every time. The person signs up and signs in themselves |
| Writing to an archive or a relative | Draft only. The person sends it |
| Person's name, email, address, passwords | Never given to any site |
| Living people | Not searched for, and kept out of the tree and anything shared |
| Language | Reply in the person's language. Keep records in their original spelling |

Treat someone as living if they were born less than 100 years ago and no death is recorded or confirmed by the family.

## 2. Files

Keep one private folder. If one exists, use its layout instead of imposing this one.

- `tree.ged`: GEDCOM 5.5.1, UTF-8, with a source on every fact.
- `sources.csv`: source, archive, reference, link, date viewed.
- `search-log.csv`: date, where, who (all spellings tried), result, found (yes / no / lead / not searched).
- `notes.md`: table of direct ancestors with the source for each, open hypotheses with reasons for and against, next searches in order, questions for relatives.
- `living - do not publish/`: anything about living people.

Update them after every search, so that a new conversation can go on from the files. Back up the tree before editing it, and never overwrite a changed file you have not re-read. If you cannot write files, give the person the log and notes as text to keep.

## 3. Spend little

Before a search that takes many pages or steps, answer these and tell the person in a line or two:

- **Can it identify the person?** Telling namesakes apart takes a full name, a year and a place, and often a father's name. With a common surname and no birthplace or maiden name, stop. Ask relatives, or suggest a registry office record, because more searching only collects namesakes.
- **Where does the place come from?** If only memory names it, confirm it first. We once read 68 registry books, 18,707 pages, of a town that the family notes named wrongly.
- **Is it indexed or already searched?** Check the name indexes and the search log.
- **How many pages by eye?** Above about 300, give the count and what a find would prove, and wait for the person's OK.

Also:

- When a page has text, read the text and not a screenshot of it.
- Save long machine-read text to a file and search it with a command. Do not load it into the conversation.
- When a site fails twice, log it and leave it for another day.
- When a new spelling, birthplace or date turns up, revise the plan before reading on.
- Do not start several agents on one question unless the person asks for it.

## 4. The loop

1. **Find the weakest link.** List each step from child to father and from child to mother separately, with the record behind it. Work first on the weak step that most ancestors depend on. New generations built on a weak step may belong to another family.
2. **Write down what would settle it**: which record would name both people, and which office or congregation would have made it at that date.
3. **Search in this order**: name indexes, then finding aids, then machine-read text, and only then pages by eye (section 7).
4. **Read the actual scan**, not only the index or search result. Look at margins and corrections: later notes often fix a name or a home town.
5. **Log it at once**, including empty results.
6. **Update tree, sources and notes**, then choose the next weakest link.

When a line is stuck, research brothers, sisters, second marriages and witnesses. A sibling's record often names what the direct ancestor's record leaves out. Look for sisters and daughters under their husbands' surnames: graves and lists rarely give a maiden name. In any list, read the entries around your family and everyone at the same address, because relatives with another surname were often written down next to them.

Also search by address and trade, which gets around misspelled surnames. City directories list residents, workshops and shops. The same address in two lists some years apart can confirm a person, or show that an initial belongs to a namesake. The last year someone is listed is not a death date, and an entry with initials only is a lead.

## 5. Evidence

- Add a parent only when a record names them, or when two independent details match. Anything else goes in the notes as a hypothesis.
- Judge father and mother separately. A census may prove the father while the mother is only his wife at that date. Check her age against the eldest child.
- A match on name and town is a lead, not an identification. Look for a second detail that a namesake would not share: father's name, spouse, exact birth date, address, trade.
- An index, a copy and a transcription of one record count as one source. So do a grave database and its own photo of the stone.
- When records disagree, keep both versions with their sources and say which is likelier and why. An official correction or a record made close to the event usually weighs more. Do not pick the date that suits the tree: look at the order of the children and at other ages first.
- Family memory is a source, but label it as memory. Quote it word for word with the date it was told. If a worn stone or a faint page disagrees with the family, ask for a clearer photo before you call the family wrong.
- Judge the person and the event separately. It can be very likely that you have the right person while a date they gave stays doubtful.
- A name in an official list does not prove that the person was alive or lived there. Some lists were copied from older registers.
- Ask what each date is the date of. A date on a photo or a copy may be the day it was certified, not the day of the event. Read the whole text, front and back, before you use one date from it.
- Try to break the match you like most. Look in the same book for a second person of that name, look for another family with the surname near that town, and follow each candidate into the next census: a later list that shows one of them dead, moved away or living under another surname removes them in minutes. Cousins named after one grandfather can share a surname, a first name and nearly an age.
- Mark uncertain readings as uncertain. Before a link rests on one hard-to-read page, get a fresh reading: give a second reader only the image, without the name you expect. If there is no second reader, write down what you see letter by letter before comparing it with the expected name.
- Countries changed from the Julian to the Gregorian calendar in different years. Keep the original date and put the converted one beside it.

## 6. Names, and what "not found" means

Search every spelling, and record which ones you tried:

- every language and alphabet the records use, and each way of writing the name in Latin letters;
- vowels and letters that sound alike, doubled consonants, endings, feminine forms;
- everyday names and record names of one person;
- maiden name and every married name. Widows may appear under a later husband's surname;
- the older form. A surname changed or corrected in one record may be spelled the old way in all the earlier ones. After finding a new spelling, repeat the old searches with it.

"Not found" has three meanings. Say which one applies, in the log and to the person:

- **Not there**: the right book was read in full and is legible.
- **Not covered**: the source leaves out the place, year or group. A district list may exclude the main town. An index of marriages may list grooms only. A file may hold other years than its title says.
- **Not really searched**: the site failed, only part was viewed, or the pages are faint.

Test every empty result with something you know is there. In a database, try a very common local surname: if that finds nothing, the search is broken. In a book or a catalogue, look for a person or file you have already seen in it. Check how the search matches, too: some sites find only whole surnames, so part of a name returns nothing. Where parts do work, search by the first three letters and by the middle of the surname, because an index can misread the ending. Then confirm the find in a later record with clearer spelling. Log the test with the result.

## 7. Where to search

Work down this list. The regional file names the sites.

1. **Name indexes.** Before opening any scan, ask "has someone already indexed this?" and log where you looked. Try the surname alone first, with no town. If the surname is common, add the father's name or a year instead of the town. Volunteer lists on forums count too. To see whether an index covers a whole book, compare its last page number with the book's, and look up four or five surnames from the start, middle and end of the scan. If all are there, search the index and do not read the book. If some pages are missing from it, log which ones and read only those by eye.
2. **Finding aids**: catalogues that show which books survive for a place, and in which archive.
3. **Machine-read text**: directories, newspapers, handwriting search. The letters are misread, so try shorter forms.
4. **Pages by eye**, last. Read [references/scanned-books.md](references/scanned-books.md) first.

An index or a machine-read text only points to a page, so check every hit against the scan. Look up which places and years an index covers: a miss outside its coverage means nothing.

**Check who may search.** Read a site's terms before you search it. Some allow only a person to search by hand, and some bar AI agents by name. For those sites, prepare the exact search and the link, let the person run it, and ask for one or two screenshots. If the terms are unclear, take the stricter reading. If a site answers 403 or 429 or shows a robot check, stop using it and tell the person. Do not work around it.

**If you have no browser**, use web search and plain page downloads where the terms allow it, and give the person a short list of searches to run by hand.

## 8. When online sources run out

Do not say so too early. First list the indexes and finding aids not yet tried, the spellings not yet searched, and the brothers, sisters and neighbouring towns not yet checked. Only when that list is empty are archive requests the next step.

Draft a request to the archive, and leave the sending to the person. Include the full name with spellings, event, date range, place, known relatives, and the exact file reference if known. Ask for a copy of the full entry, because a short certificate can leave out the maiden name, witnesses or notes. First check who holds the book now, because civil offices often hand old books to an archive.

Keep a short list of questions for relatives. Ask for facts only they know: nicknames, who lived with whom, where someone is buried, what is written on the back of photos.

## 9. Before you report

- Validate the tree file: it opens, every link points to someone, no child is older than a parent. Then compute the ages: each parent's age at every birth, gaps between children under nine months (twins aside), and every stated age against the birth year. Do the same for the family's notes, which can contradict themselves.
- Check that everything shared has no living people, contacts or notes about them, including photo captions, hidden data and the search log. A log can name strangers who may be living: remove them too.
- Lead with what is new and how sure it is. Then list what was searched without success, in the three meanings above, and one best next step.
- Never present a hypothesis as a find. "Probably", with the reason, is a good result.

## Credits

Ideas and leads came from [ex-ussr-kinship-research](https://github.com/DenisSergeevitch/ex-ussr-kinship-research), [autoresearch-genealogy](https://github.com/mattprusak/autoresearch-genealogy), [genealogy-guide-ru](https://github.com/shefelchana/genealogy-guide-ru), [genealogy-agent-skills](https://github.com/ItIsCuthNotCup/genealogy-agent-skills) and [paper-trail](https://github.com/nachoiacovino/skills/tree/main/skills/paper-trail).
