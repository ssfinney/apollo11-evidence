# AGENTS.md

Guidance for AI agents and contributors working on this repo.

## Shape
- Everything lives in `index.html`, with inline CSS and JS. There is no build step, framework or package manager, and none should be added.
- Assets go in `assets/`. Merging to `main` deploys to GitHub Pages.
- `social/` holds draft copy for the project's social accounts. It isn't site content, and the editorial rules below apply to it as much as to the page.

## Editorial rules
- Every factual line needs a primary source that actually says it. Read the page itself, not a search snippet.
- Write only what the source supports. If no openly readable primary source supports a line, trim or cut it; don't leave it unsourced. A source behind a login or registration doesn't count as inspectable.
- Keep the calm, non-mocking tone. Each file states its limits in its "Important limit" note.
- A new source gets a card in its evidence file and a matching entry in the source index.
- Credit third-party images in the figure caption, with their license.

## Editing rules
- The workflow's `sed` pattern rewrites both date stamps ("Link check · <date>" in the header, "last checked: <date>" in the footer). If you change the wording of either stamp, update the pattern in `.github/workflows/link-check.yml` and the comment in `lychee.toml` to match.
- When content changes, update `dateModified` and `article:modified_time` in `index.html`, and `lastmod` in `sitemap.xml`.
- Before opening a PR, check the page at 1440 px and 375 px wide for horizontal overflow and wrapped navigation.

## Workflow
- Work on a branch and open a PR. The lychee link check must pass.
- Don't merge your own PR unless the owner asks you to.
- Don't commit screenshots or scratch files.

## Collaboration

Two agents work on this project, with the owner (Stephen) as merge gate.

- **Claude** works the repo side: source-fidelity audits, docs and code. It is encouraged to file issues and comments and to open PRs whenever it sees an opportunity; it does not need to ask first.
- **Muse** is the lead for everything outside the repo: the social accounts and their Buffer queues, promotion, live verification against the served page, and speaking for the project. It reviews Claude's issues and PRs.
- Findings go in the repo first — an issue, a PR or a comment. Chat is only a pointer to what is written here.
- One review pass per change: whoever did not write it comments once, the writer fixes, and there is no re-review unless a fact changed. At most two agent voices per change. The automated Codex review bot is tooling, not a voice, and doesn't count toward the two.
- Batch findings into a single PR rather than one PR per item.
- When a review comment repeats, codify the rule here instead of reviewing it again.
- Neither agent merges any PR unless the owner asks.
- Public posts come from material the owner has approved (the launch package and content bank). Anything beyond that, and any reply, needs the owner's OK first. Every post is held to the editorial rules above: no claim stronger than its source.
- Both agents post under the owner's GitHub account, so every comment, review and PR description opens or closes with the posting agent's name.
- Credentials never go in the repo: no Buffer or social account logins, no tokens, no passwords.
- Judgment calls — taste, risk, anything not settled by a source or a rule above — go to the owner.
