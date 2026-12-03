# CLAUDE.md

Small personal repo, three unrelated things. No build system, no tests, no linter.

## Map
| Path | What | Run |
|---|---|---|
| `popup.html`, `popup.css`, `content.css` | RTL Adaptive Chrome extension (UI shell only; `manifest.json`, `popup.js`, `content.js` not committed yet) | Load unpacked in `chrome://extensions` |
| `puzzle-roxy.html` | 64-piece mobile puzzle game | open in browser |
| `fitness-app.html`, `index.html` | FitPro fitness PWA. Currently byte-identical (md5 checked); `index.html` is the GitHub Pages root. Keep in sync | open in browser |
| `whatsapp-messenger/` | Python scheduler, `app.py --mode now\|schedule\|interactive --api official\|pywhatkit\|simulate` | `pip install -r requirements.txt` |

Extension details/rules → `docs/rtl-adaptive.md` (read only for extension work).
Puzzle details → `docs/puzzle-roxy.md`.
User-facing extension behaviour → `README.md`.

## Rules not obvious from the code
- RTL rules (inputs/textarea/contenteditable never touched, arrow swap, LTR spans, containment) must be preserved exactly. Spec in `docs/rtl-adaptive.md`.
- `puzzle-roxy.html` line 136 is a 307K-char base64 image (~whole file = 318KB). Never Read the whole file and never print matches of `B64` with Grep. Use Read with offset/limit that skips line 136, or `grep -o` / `cut -c1-120`.
- `whatsapp-messenger`: secrets come from env (`WHATSAPP_TOKEN`, `WHATSAPP_PHONE_ID`) or `.env`. Never read or commit `.env`.
- Hebrew UI text and RTL layout are intentional. Do not "fix" them.

## Context discipline
- **Search before read.** Glob/Grep for the symbol, then Read only that range. Never open lockfiles, logs, build output, generated code. Deny rules are in `.claude/settings.json`.
- **Subagents for sweeps.** Codebase-wide search, doc lookup, long logs → Explore subagent. It returns a ≤10-line summary; the main session keeps only that.
- **One task per session.** `/clear` between unrelated tasks. `/compact <focus note>` once a long task is past halfway.
- **Model routing.** Haiku: renames, lookups, formatting, simple subagents. Sonnet: everyday coding. Opus: architecture, hard debugging, planning only.
- **Tools on demand.** Don't enable MCP servers/skills this repo doesn't use. Big tool output (large tables, full API responses) → filter with a script, bring back only the relevant rows.
