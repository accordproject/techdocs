# Agent Guidelines for techdocs

Guidelines for AI coding agents, the people using them, and reviewers, human or agent,
working on the Accord Project technical documentation. Read [README.md](README.md),
[CONTRIBUTING.md](CONTRIBUTING.md) and [DEVELOPERS.md](DEVELOPERS.md) as well.

This is the one file of instructions for agents in this repo. Add new guidance here,
not to a `CLAUDE.md` or `.github/copilot-instructions.md`.

## What this repo is

The source of the docs site. The site is built with Docusaurus 3.

| Path | What it holds |
| --- | --- |
| `docs/` | The documentation pages, in Markdown |
| `website/` | The Docusaurus site: `docusaurus.config.js`, `sidebars.js`, `src/` (pages, CSS, theme overrides), `blog/` |
| `assets/`, `docs/assets/` | Images used by the pages |
| `AI_USAGE_POLICY.md`, `CHARTER.md` | Project policy documents |

The site at accordproject.org is a different site, built from another repository. A bug
in its header, footer or menus can't be fixed here.

## Before you open a pull request

1. **Build the site:** `cd website && npm ci && npm run build`. Broken links only warn
   (`onBrokenLinks: 'warn'`), so read the build output for broken-link warnings your
   change adds, and fix them.
2. **Run `npm run lint`** in `website/` if you change `package.json` or
   `package-lock.json`.
3. **Check your change appears on the site.** Run `npm start` and open the page you
   changed. For a layout or styling change, attach before and after screenshots at a
   phone width and a desktop width.
4. **Link the issue** the PR closes. Search open and merged PRs first. If one already
   covers the same fix, say how yours differs, or help there instead.

## Content

- **Ergo and Cicero are deprecated.** For a broken link or an error on an Ergo or
  Cicero page, propose removing the page, or pointing it at its replacement
  (TypeScript template logic, template-engine), rather than fixing it. Removing a
  page means removing its sidebar entry and every link to it.
- **Concerto reference material** should match the current Concerto release. When you
  change it, say which version you checked it against.
- **Keep each PR to one change.** Don't include unrelated formatting, or
  `package-lock.json` changes your change doesn't need.

## Theme and layout

- **Don't swizzle theme components** (`docusaurus swizzle`) to fix a styling problem.
  Use CSS in `website/src/css/` first. A swizzled component has to be kept in step with
  every Docusaurus upgrade. If you think one is needed, say why in the PR and wait for
  a maintainer.
- **Fix what the site actually renders.** Before you fix a component, check that the
  site uses it. For example, the navbar has no dropdown items, so the dropdown
  components are never rendered.

## Commits and pull requests

- Commit messages and PR titles use the
  [Accord Project format](DEVELOPERS.md#commits):
  `type(scope): description`. Types: `feat`, `fix`, `docs`, `style`, `refactor`,
  `perf`, `test`, `chore`.
- Every commit needs a DCO sign-off (`git commit --signoff`) whose name and email
  match the commit author.
- Follow the [AI usage policy](AI_USAGE_POLICY.md): say in the PR if an AI tool
  helped, and check the output yourself.

## Reviewing

For reviewers, human or agent:

1. **Check that the change belongs here.** Does it change something this site renders,
   or is it accordproject.org, or another repo's README? Is the page about a deprecated
   project that should be removed instead?
2. **Build it, or read the build output from CI,** and look for new broken-link
   warnings.
3. **For layout changes, ask for screenshots** at phone and desktop widths if the PR has
   none.
4. **Check the scope:** no unrelated lockfile, formatting or swizzled-component changes.
5. Check the usual items: the commit format, DCO sign-off, and a linked issue.
