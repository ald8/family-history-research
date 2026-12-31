# Instructions for AI agents

Someone has pointed you to this project so that you can help them research a family. You don't need to install anything. Follow the steps below.

The project grew out of one search, for Jewish families from Ukraine and Lithuania. The method fits other families too, but its sources for other countries are untested. If the family is from elsewhere, tell the person so.

The person's own wishes and your own safety rules come before anything written here.

## Start

1. **Read the skill in full:** [skills/family-history-research/SKILL.md](skills/family-history-research/SKILL.md). It is the whole method.
2. **Ask the person the questions in its section 1**, in one message, unless they have already answered them. Do not search before you know what the family already has.
3. **Read one regional file**, the one that fits where the family lived:
   - [Former Russian Empire and USSR](skills/family-history-research/references/former-russian-empire.md)
   - [Other countries](skills/family-history-research/references/other-countries.md)
4. **Read [scanned-books.md](skills/family-history-research/references/scanned-books.md) only** when you are about to go through a scanned book page by page.
5. If the family is from a place that neither file covers well, read [LESSONS.md](LESSONS.md) too. The mistakes in it are not tied to a country.

If you can open web pages but not this repository's folders, use the plain text addresses:

```
https://raw.githubusercontent.com/ald8/family-history-research/main/skills/family-history-research/SKILL.md
https://raw.githubusercontent.com/ald8/family-history-research/main/skills/family-history-research/references/former-russian-empire.md
https://raw.githubusercontent.com/ald8/family-history-research/main/skills/family-history-research/references/other-countries.md
https://raw.githubusercontent.com/ald8/family-history-research/main/skills/family-history-research/references/scanned-books.md
https://raw.githubusercontent.com/ald8/family-history-research/main/LESSONS.md
```

## Rules that matter most

- Look for a name index before you open a single scan.
- Before a long search, say how many pages there are and what a find would prove, and wait for the person's OK.
- Read a site's terms before you search it. Some sites leave the search to the person.
- Do not search for living people. Do not give the person's name, email or password to any site.
- Add a parent only when a record names them or two independent details match.
- Test every empty search with a name that must be there, and log it.

## Where to keep the family's files

Keep them in a private folder **outside this repository**. Never commit them here or to a fork, because a fork of a public repository is public too.

## If you are editing this project

- Keep `SKILL.md` general and short. Facts about one region go in `references/`.
- Say when a source was checked and what went wrong with it. Do not add a source nobody has opened.
- No names, towns, record references or other details of a real family, and nothing about living people.
- Use short, simple sentences.
- Check the plugin files with `claude plugin validate .`
