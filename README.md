# PenKit

> A design showcase for learning web pentesting — see each tool work, read what it runs, and follow the chains real pentesters follow.

**This is a teaching artifact, not an installable tool.** Nothing on this page executes. Every button, flag, and visualisation is a design interaction built to explain how real pentesting tools work before you pick up the CLI.

## Live demo

- [Published artifact (Claude)](https://claude.ai/artifact/HqqvouZrR6vTUJKUuxFCrf)
- Or open [`penkit.html`](penkit.html) directly in any modern browser.

## What's in it

Eight real tools are catalogued with full schema-driven panels — every flag rendered as the right widget, with a one-line explanation and a live command preview:

| Tool | Category | Purpose |
| --- | --- | --- |
| **ffuf** | Recon | Brute-force hidden URLs and parameters |
| **nmap** | Recon | Scan ports and fingerprint services |
| **subfinder** | Recon | Passive subdomain discovery |
| **whois** | Recon | Domain registration lookup |
| **sqlmap** | Exploit | Detect and exploit SQL injection |
| **hydra** | Exploit | Brute-force login credentials |
| **nuclei** | Scan | Template-based vulnerability scanning |
| **katana** | Crawl | Fast web crawler and endpoint mapper |

Each tool page shows:

- **Mode presets** (Beginner / Stealth / Fast, etc.) that reshape every flag at once
- **Flag widgets** — text, file, multi-select chips, single-select pills, number inputs, number ranges, boolean toggles, repeatable key-value rows, masked secrets, and regex patterns
- **An animated wire diagram** that draws requests between your machine and the target, colour-coded by HTTP status
- **A live command preview** that updates as you tune the flags
- **A workflow "next step"** strip that suggests which tool to run next
- **A terminal panel** with authentic-looking output

Plus:

- **Guided scenarios** that chain three to four tools into a real workflow (Map an unknown web app, Hunt for SQL injection, …)
- **A ⌘K command palette** for keyboard-first navigation
- **A `?` help overlay** with every shortcut and button explained
- **Deep-linkable URLs** — `?tool=sqlmap` opens straight to sqlmap
- **Dark and light themes** with persistence
- **Accessibility fundamentals** — ARIA labels, focus rings, keyboard flow, reduced motion

## Why

Beginners coming to Kali Linux face thousands of tools and no map of how they fit together. PenKit's thesis: the CLI isn't hard because the syntax is bad — it's hard because nothing is visible. Make each request a dot flying across a wire, each flag a labelled widget, each tool a step in a scenario, and the mental model clicks before the first real command.

## Running locally

```bash
git clone https://github.com/marklouisALTER/penkit.git
cd penkit
open penkit.html
```

No build step, no dependencies, no server. Just open the HTML file.

## Architecture

Single HTML file, vanilla JS, no framework. The whole app is driven by a `TOOLS` schema object — one entry per tool, declaring:

- `binary`, `name`, `desc`, `modes`
- `flags` — an array of flag definitions (`type`, `required`, `help`, options…)
- `viz` — source/destination icons, animated request dots, stat tiles
- `terminal` — output lines
- `chain` — suggested next tools

Adding a new tool is an entry in that object. The renderer handles everything.

## Legal and ethical note

The tools PenKit teaches about are legal to use **on targets you own or have written permission to test**. Using them against random websites — government, commercial, or personal — is a crime in most jurisdictions (US CFAA, UK CMA, PH RA 10175, EU Directive 2013/40, and equivalents elsewhere).

PenKit is designed to make security concepts easier to learn, not to make unauthorised testing easier to do. If you run these tools, use safe practice environments:

- [`testphp.vulnweb.com`](http://testphp.vulnweb.com) — Acunetix's public test site
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) — a deliberately broken shop app
- [HackTheBox](https://hackthebox.com) / [TryHackMe](https://tryhackme.com) — real-looking targets, legal to attack
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — guided labs

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

Branch protection is on: PRs can't be merged by their author — the maintainer reviews and merges. Force pushes and branch deletions are blocked.

## License

[MIT](LICENSE) — free to learn from, remix, build on. See the file for the full text.

## Credits

Built in Rizal, Philippines. Not affiliated with any of the tools PenKit visualises; all tool names and behaviours belong to their respective projects.
