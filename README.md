# Family history research with an AI agent

Point your AI agent at this project, tell it what you know about your family, and it will search free archives and build a tree in which every fact has a source.

It came out of a real search. Our agent read 18,707 pages of registry books from the wrong town before one free surname search found the birth record in another city. This project is here so that yours doesn't.

## Made for one case, open to others

We built this while tracing **Jewish families from Ukraine and Lithuania**, in the former Russian Empire and USSR. The sources, the spelling tips and the mistakes come from that search.

- **Your family is from there too:** you can use all of it.
- **Your family is from somewhere else:** the method and the [lessons](LESSONS.md) still apply. The sources for other countries are only starting points, and we have not traced a family with them.

## Use it now, with nothing to install

Paste this into any agent that can open web pages, and change the last two sentences:

```text
Read https://github.com/ald8/family-history-research and follow its AGENTS.md.
Help me find out about my great-grandfather. He was born around 1890, and we have his marriage certificate.
```

If your assistant can't open this page, paste the [starter prompt](STARTER-PROMPT.md) instead. It is a short version of the same method.

## Or install it, to keep it at hand

**Claude Code**

```
/plugin marketplace add ald8/family-history-research
/plugin install family-history-research@family-history-research
```

**Codex, Cursor, Gemini CLI and other agents** that support skills, with the [skills tool](https://github.com/vercel-labs/skills) and Node.js:

```
npx skills add ald8/family-history-research
```

**Claude app or claude.ai.** Open Customize > Plugins > Add > Add marketplace > Add from a repository, enter `ald8/family-history-research`, and install the plugin from there. Turn on "Sync automatically" to get our updates. [Claude's help page](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) has the current steps.

## What it makes your agent do

- **Ask first.** It wants to know what the family already has before it searches.
- **Search in a sensible order**: name indexes, then catalogues, then machine-read text, and scanned pages by eye last.
- **Check the cost.** Before a long search it says how many pages there are and what a find would prove, and waits for your OK.
- **Guard against namesakes.** It adds a parent only when a record names them or two independent details match.
- **Doubt empty results.** It tests each one with a name that must be there, and logs it.
- **Protect privacy.** It does not search for living people, and never gives your name or email to a site.

## What you get, by region

| Where the family lived | What you get |
| --- | --- |
| Former Russian Empire and USSR, above all Jewish families from Ukraine and Lithuania | [Sources we used ourselves](skills/family-history-research/references/former-russian-empire.md), with notes on what goes wrong |
| About twenty other countries in Europe, North America, Australia, New Zealand and South Africa | The same method and [starting points](skills/family-history-research/references/other-countries.md). We read the sites' own pages but have not traced a family there |
| Anywhere else | The same method, and steps for the agent to build its own list of sources |

Even if none of the sources fit, [what went wrong for us](LESSONS.md) can save you days and a lot of tokens.

## What you need

- An agent that can open websites. Reading scanned books quickly needs a browser it can control, such as Claude in Chrome.
- A free account at [FamilySearch](https://www.familysearch.org), and at [JewishGen](https://www.jewishgen.org) for Jewish families, helps a lot. Sign up and sign in yourself, and never give an AI your password.
- A private folder for your family's files, outside this project.

## Limits

- AI misreads old handwriting, sometimes without saying so. Check key names on the scan yourself.
- Some sites allow only a person to search. The agent then prepares the search, and you run it.
- Websites and their terms change. These notes are from December 2026, and we add to them as our own research goes on.

## What is in here

| File | For |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Your agent: where to start and what to read |
| [SKILL.md](skills/family-history-research/SKILL.md) | The method |
| [references](skills/family-history-research/references) | Sources by region, and a fast way to read scanned books |
| [LESSONS.md](LESSONS.md) | You: our mistakes and what they cost |
| [STARTER-PROMPT.md](STARTER-PROMPT.md) | Assistants that can't open this repository |

## Contributing

Corrections and new sources are welcome, above all from countries we have not tried. Please say what you searched, when, and what went wrong as well as what worked. Leave out names and details of your own family, and of anyone who may be living. Don't commit family files, even to a fork. The `.gitignore` blocks the usual ones.

## Credits

Ideas and leads came from these projects:

- [ex-ussr-kinship-research](https://github.com/DenisSergeevitch/ex-ussr-kinship-research) (MIT)
- [autoresearch-genealogy](https://github.com/mattprusak/autoresearch-genealogy) (MIT)
- [genealogy-guide-ru](https://github.com/shefelchana/genealogy-guide-ru) (texts CC BY 4.0, code MIT)
- [genealogy-agent-skills](https://github.com/ItIsCuthNotCup/genealogy-agent-skills) (Apache 2.0)
- [paper-trail](https://github.com/nachoiacovino/skills/tree/main/skills/paper-trail) (MIT)

Written with Claude. Not affiliated with Anthropic or with any site it mentions.

## Licence

[MIT](LICENSE)
