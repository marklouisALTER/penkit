# Contributing to PenKit

Thanks for your interest in improving PenKit.

## Development setup

PenKit is a single HTML file (`index.html`) with inline CSS and JavaScript. There is no build step and no dependency to install.

1. Fork the repo and clone your fork.
2. Edit [`index.html`](index.html) in any editor.
3. Open `index.html` in your browser to preview.

That is the whole loop.

## Pull-request workflow

Direct pushes to `main` are blocked. Every change lands through a reviewed pull request.

1. Create a feature branch: `git checkout -b feat/short-name` or `fix/short-name`.
2. Make your change. Keep each PR focused — one feature or one fix at a time.
3. Commit with a clear message: `feat: add new flag widget type X`.
4. Push to your fork and open a PR against `main` with:
   - **What** changed
   - **Why** it changed
   - Screenshots for anything visual
5. The maintainer reviews, requests changes if needed, and merges. **Pull requests cannot be merged by their author** — branch protection requires one approving review from someone other than the author.

Please be patient; this is a side project.

## What we welcome

- New pentesting tools added to the `TOOLS` schema (see the pattern in `penkit.html`)
- New flag widget types (text, file, chip set, …) — see `renderFlag` for the pattern
- New scenarios in the `#scenarios` section
- Accessibility fixes (focus, keyboard, screen-reader labels)
- Dark / light theme polish
- Translations (see i18n notes below)
- Documentation and README improvements

## What is out of scope

- **Making the Run button actually run commands.** PenKit is a learning showcase, not an executable tool. If you want a real runner, fork and build one — the schema is designed to drop into a real backend.
- **Removing the "learning only" disclaimers.** The pill, help text, and footer are deliberate.
- **Branding or trademark changes** for the referenced tools (ffuf, nmap, sqlmap, …). They belong to their respective projects.
- **Adding exploit payloads or automated-attack features.** This project teaches discovery and understanding, not weaponisation.

## Code style

- Pure vanilla JS, no framework.
- CSS variables for every colour. Light and dark themes must both render cleanly.
- Keep the file single for now; splitting into modules is a v2 concern.
- No runtime dependencies. One-off build-time tools are okay if they do not change the shipped file.
- Favour event delegation on `document` over per-element listeners.
- Follow the schema-driven pattern: new tool features belong in the `TOOLS` object, not in bespoke render paths.

## Internationalisation

Copy currently lives inline in English. If you want to translate, open an issue first so we can agree on a structure — probably a `STRINGS` object keyed by locale, read by the renderer.

## Security and ethics

PenKit teaches security concepts for authorised testing only. Please do not open issues or PRs that would:

- Add convenience features for scanning without consent (one-click attack chains against arbitrary URLs, for example)
- Hide the "learning only" disclaimers
- Add features that help evade detection on unauthorised targets

The Run button disclaimer in the help overlay is the canonical source of truth on this.

## Reporting bugs

- UI bugs: open an issue with a screenshot and the browser/OS.
- Accessibility issues: open an issue with the specific element and expected behaviour.
- Content errors: if a flag explanation or tool description is wrong, PRs are the fastest fix.

Thanks for reading this far. Enjoy exploring the code.
