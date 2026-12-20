# Contribution guidelines

Thank you for helping to improve this list. Please read these guidelines before opening a pull request.

## What belongs on the list

An entry must meet all of the following:

1. **Open.** It is open source software under an OSI-approved licence, an open protocol or specification, or freely readable documentation. Source-available licences that are not open source (for example the Business Source License or Functional Source License) are not accepted.
2. **Relevant to build caching.** It caches, shares or remotely executes build or CI work: compiler caches, distributed compilation, remote cache and execution servers, build systems and task runners with caching, change detection that avoids rebuilding, and the CI integrations and documentation for these. General build tools without a caching or remote execution feature are out of scope.
3. **Active or historically important.** It has been updated in roughly the last two years, or it is a protocol or project that others build on. Archived repositories are included only for historical importance, and the entry should say they are archived.
4. **Substantive.** It is not a marketing page, product landing page or marketplace listing. Commercial projects are welcome when the linked page is open source code, an open protocol or documentation, not a pricing or sign-up page.

## Entry format

```markdown
- [Name](https://link) - One factual sentence ending with a period.
```

- Use the project's own name and link to its canonical home (repository, specification or official page).
- Keep the description to one sentence. Say what it is and what it does in plain language.
- Use neutral, factual wording. Avoid superlatives, marketing terms and pricing or business language.
- Do not add badges, emoji or star counts.

## Ordering

Entries are ordered alphabetically by name within each section, ignoring case. Place your entry in the right position; do not append it to the end of a section.

## Pull requests

- **One entry per pull request.** This keeps review and discussion focused. Fixes to several existing entries (for example several broken links) may be grouped.
- Use a title of the form `Add <Name> to <Section>`.
- In the description, say why the item meets the criteria above, and link to evidence of recent activity or importance.
- If a section does not fit your entry, explain in the pull request; new sections need at least three entries.

## Disclose affiliation

If you maintain, work for, or are otherwise affiliated with the project you are adding, say so in the pull request. Affiliated entries are welcome and are judged by the same criteria. The list maintainers mark their own projects with "(maintained by the list authors)".

## AI-assisted contributions

Pull requests written with the help of AI tools are fine. The human opening the pull request is responsible for it and must have opened every link and checked that each description is accurate.

## Link check

Every pull request runs an automated link check (`.github/workflows/links.yml`). It must pass before a pull request can be merged. The same check also runs weekly, and dead links found there are fixed or removed.

## License

By contributing, you agree that your contribution is released under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/).
