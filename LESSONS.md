# What went wrong, and what it cost

We traced Jewish families from Ukraine and Lithuania with Claude in December 2026. This page lists our mistakes, so that you and your agent can skip them. They are not tied to a country.

We did not measure tokens. We counted pages instead. Every scanned page an agent looks at is an image, and it costs tokens whether or not it holds your family's name.

## The expensive mistakes

| What we did | What it cost | Do this instead |
| --- | --- | --- |
| Trusted the birthplace in the family notes | 68 registry books of the wrong town, 18,707 pages. Then one free surname search found the birth record in another city | Treat a remembered birthplace as a lead. Search the surname alone first, with no town |
| Read scans before looking for an index | 1,702 census pages, nobody found. A volunteer list on a forum names the two files that do have the family | Ask "has someone already indexed this?" before opening any book |
| Avoided free accounts | Two days without the two best indexes for our case. The first new relatives appeared minutes after signing in | Find out on the first day which free accounts matter for your region. The person signs up, not the agent |
| Searched one spelling | A marriage record showed an older form of the surname, so earlier searches had to be repeated | List every spelling first, in every alphabet the records use |
| Believed empty results | Two sites returned nothing even for Ivanov, one of the commonest Russian surnames, so their zeros meant nothing | Test each site with a name that must be there |
| Believed the agent when it said that only archive requests were left | It said so more than once, and each time there was more to find online | Ask which indexes and catalogues it has not tried yet |

## The mistakes that put the wrong person in a tree

- **Namesakes.** In one small-town list, two men shared a surname, a first name and a household number. One was the ancestor and the other was his nephew. Wait for a second detail, such as a father's name, an exact date or a spouse.
- **One source counted as two.** A grave database gave a year of death that was twenty years off, and we misread the worn stone on its photo the same way. The family had the right year all along, and a clear photo proved it. Ask for one before you call the family wrong.
- **Dates that mean something else.** We read a date on a school photo as the end of studies. It was the day the school certified the photo, years later. We had even made up a story about an adult student to explain it. The year of graduation stood in the same sentence.
- **Misread handwriting.** An agent can misread an old hand without saying so. Check key names on the scan yourself, or have a second reader look at the image without telling them the name you expect.
- **Ages nobody added up.** A simple check of the ages in the finished tree took seconds. It found three mistakes that we had missed while reading: compare each parent's age at every birth, and every stated age with the birth year.
- **A column read wrongly.** We entered the town in an evacuation list as a birthplace. It was the last home before the evacuation. Find out what a column means before you copy from it.
- **Dead people in lists.** A draft list gave a current age for a child who had died seven years earlier, because it was copied from an older register.

## The gaps that look like answers

- An index of marriages was sorted by groom, so a search for the bride's surname found nothing.
- We logged a list as read after finding our own household in it. A married sister stood on the lines directly above.
- Grave databases list women under their married names, so a search for a maiden name found no sisters.
- A search of passenger lists under the American spelling found nothing. The person had travelled under the old spelling, and the petition for citizenship gave the wrong year.
- A list of a district left out the district's main town.
- An index covered only 178 of a list's 219 sheets. The suburbs, the part we needed, were on the other 41.
- A file title promised years that were not in the file.
- Some sites find only whole surnames, so a part of a name returns nothing.
- After about 20 pages, one site stopped answering. That is a pause, not a "not found".

## What worked

1. **Family papers first.** A date on a gravestone led straight to one birth record. A photographer's stamp named the right city.
2. **Name indexes**, with the surname alone. Looking up a few names from the scan showed that one index was complete, which saved reading a list of 260 pages.
3. **Finding aids**, to see which books survive.
4. **Machine-read text**, such as old city directories.
5. **Pages by eye, last**, with the same strip of many pages drawn on one sheet. This shows about 50 records at a glance. See [scanned-books.md](skills/family-history-research/references/scanned-books.md).
6. **A log of every search.** Most searches find nothing, and that is normal. On 28 December our log for one side of the family had 231 entries, and 38 of them had turned up a record of the family.
7. **Brothers and sisters.** When a line was stuck, a brother's record had the missing link.

## How to spend fewer tokens

- Give the agent everything the family has before it searches.
- Let it read one regional file, not all of them.
- Have it say the number of pages before a long search, and wait for your OK.
- Have it read a page's text where there is text, not a screenshot.
- Have it save long machine-read text to a file and search the file with a command.
- Keep the log and notes in files. A new conversation can then go on from them and does not repeat the work.
- Tell it to stop after a site has failed twice.
- Be careful with tools that promise to work for hours or start many agents at once. We skipped those parts of the projects we tried.

## Ready to start?

Go back to the [README](README.md) for three ways to use this.
