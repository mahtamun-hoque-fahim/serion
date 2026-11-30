# Credits

Serion is designed, built and owned by **Mahtamun Hoque Fahim**.

## Co-authors

Every AI model that worked on Serion is credited here. On 2026-11-30 the
owner had Claude's `Co-Authored-By` trailers removed from the git history, so
this file is the only record. The commit hashes below are the rewritten ones.

### Claude Opus 5.5 `<noreply@anthropic.com>` (Claude Code)

Co-authored these 24 commits, from the first scaffold to the 1.1.0 release:

| Commit | What it did |
|---|---|
| `95d1cbe` | Project setup: Tauri v2 + React + TS scaffold and window probe |
| `d4d4372` | Tracker core and pill UI |
| `b023a05` | Smaller pill, Google Sans, idle and hold icons |
| `43d6ab6` | Show an eye icon while counting |
| `0e13a41` | Animate state changes: circle pop, then line draw-on |
| `b5fd8ab` | App icon from the Serion mark |
| `e17bf17` | Settings menu with theme colors; smaller state circle |
| `b0af82a` | Never count Serion's own window as app time |
| `3365c7a` | Launch intro, magnetic drag, start at login |
| `7f5409a` | App icon: white mark on a blue circle |
| `71f4ecb` | Dashboard, per-app history, timers, alerts, light/dark mode |
| `519d1f4` | Breaks, settings in the dashboard, edge magnet, notch size, battery quit |
| `1742c0e` | Offered breaks, screen-scan counting rules, recording privacy |
| `00091eb` | Encrypted data, movable data folder, export and import |
| `85f38b5` | PROJECT.md handoff, plus agent instructions to keep it current |
| `579e271` | Release 1.0.0: installer config |
| `0ebae6d` | Fix installed-app issues: dashboard CSS, centered panels |
| `ed22a97` | Run a single instance: second launch opens the dashboard |
| `1d7ef8b` | Keep the pill window one size; panels change only its click region |
| `7e634a5` | Cursor-based click-through; stop the state icon's 1px jump |
| `9f67a35` | Notification chimes and a countdown hourglass |
| `b74d4d3` | Expand and settings buttons placed by free screen space |
| `b511ce4` | Buttons and panel on opposite sides of the pill |
| `776ee22` | Release 1.1.0: user-facing README, MIT license |

It also rebuilt the landing page to the owner's comp on 2026-11-27 (`5bf5a7a`
onward) and pointed the site and the repo at the live URL (`54fd1dc`). Those
commits carry no trailer.

### DeepSeek V4.1 Flash (OpenCode)

Worked from 2026-11-23 to 2026-11-26: committed the display modes and tray,
built, installed and verified 1.2.0 and 1.2.1, repaired the corrupt Local
Storage profile, seeded the repo's About, changelog and Dependabot, wrote the
Google Stitch prompt pack, and built the first landing site. No trailer.

| Commit | What it did |
|---|---|
| `d5ccdcb` | Pill display modes (Hidden / Icon / Full) and a tray icon |
| `38019fc` | Keep startup alive without a tray, and one pill height in CSS |
| `5ff2261` | Fix the Breaks row clipping at the dashboard's minimum width (1.2.1) |
| `ab3317e` | Seed the repo's About, changelog, badges and Dependabot |
| `0b1ece8` | Landing site: one page, real screenshots, scroll-driven display modes |

### Also run on the landing page (OpenCode, 2026-11-27)

These models were run one after another in the same OpenCode session on the
afternoon of 2026-11-27, while the landing page was being rebuilt:

- beam (OpenCode)
- Nemotron 3.5 Super VL (NVIDIA)
- Gemma 4 26B A4B (Google)
- Nemotron 3 Nano Omni 30B A3B Reasoning (NVIDIA)
- DeepSeek R1 Distill Qwen 32B

### Tools

- **Google Stitch** — the landing page prompt pack in
  `docs/landing-page-prompt.md` was written for it.

## Session log: how this list was found (2026-11-27)

The owner asked for every agent to be credited. Only Claude had left a
signature (the 24 trailers), so the other models were traced from where they
did leave a record:

- Git history, every branch, tag and unreachable object, and every past
  version of each `.md` file: only Claude's trailers.
- GitHub releases, issues, pull requests and comments: nothing.
- Claude Code's saved sessions for this folder: Claude Opus 5.5 only.
- OpenCode's local session database: two sessions in `E:\codes\serion`, which
  name DeepSeek V4.1 Flash and the five models above. DeepSeek's commits were
  matched by the `git commit` calls in those sessions and their times.

Claude was the only model in GitHub's Contributors sidebar, because only its
trailer email belongs to a GitHub account. Those trailers were removed from the
history on 2026-11-30, so this file is where every model is credited.

## Tools and dependencies

Serion stands on the work of the Tauri, Rust, React, Vite and Tailwind
communities, and on the Lucide icon set and Google Sans typeface. The full
dependency list is in `package.json` and `src-tauri/Cargo.toml`; each package
keeps its own licence.
