# AI Podcast Voiceover Skill

English | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

> 👉 See also [AI Audiobook Generator Skill](https://github.com/beatra-ai/ai-audiobook-generator-skill)

Turn an article, notes, or a finished script into a solo podcast episode with a consistent host voice, natural pacing, pronunciation control, and an MP3 you can publish, from inside Claude Code, Cursor, Codex, Windsurf, Cline, or OpenClaw.

> [!IMPORTANT]
> Rendering needs a [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-podcast-voiceover-skill) account and uses credits. The skill itself is free to install.

| Question | Answer |
| --- | --- |
| **What it does** | Turn an article, notes, or finished script into a listenable solo podcast episode with a consistent host voice, natural pacing, pronunciation control, and MP3 delivery. |
| **Models** | MiniMax Voice Clone, ElevenLabs Voice Clone, MiniMax Speech 2.8 HD, MiniMax Speech 2.8 Turbo, Doubao Seed TTS 3.0, Doubao Seed TTS 2.0, ElevenLabs v4 Turbo, ElevenLabs v4, Suno 6, MiniMax Music 3.0, ElevenLabs Sound Effects v3 |
| **Requirements** | Python 3.10+ and an agent that loads `SKILL.md` |
| **Cost** | Free to install. New Beatra accounts include 600 starter credits (no card required, non-expiring). One-time purchases with no auto-renewal: Starter $9.90 (17,000 credits, 30 days) or non-expiring top-up packs from $5 (7,500 credits). Paid steps run only when you ask for that render or approve its price card. |
| **Works with** | Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw |

<p align="center"><img src="assets/cover.webp" width="800" alt="Cover art for The Small Studio Show, a fictional solo podcast about shipping side projects. AI-generated with Beatra."></p>

*Cover art for The Small Studio Show, a fictional solo podcast about shipping side projects. AI-generated with Beatra.*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`ai-podcast-voiceover`](skills/ai-podcast-voiceover) | [SKILL.md](skills/ai-podcast-voiceover/SKILL.md) | 0.3.5 |

This repository is published automatically from [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/ai-podcast-voiceover). Report issues there.

## Install

Connect Beatra's remote MCP server directly (browser sign-in with standard MCP OAuth, or [device authorization](https://docs.beatra.ai/en/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-podcast-voiceover-skill) on SSH/containers):

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

With the [`skills`](https://skills.sh) CLI:

```bash
npx skills add beatra-ai/ai-podcast-voiceover-skill
```

As a Claude Code plugin:

```bash
claude plugin marketplace add beatra-ai/ai-podcast-voiceover-skill
claude plugin install ai-podcast-voiceover@ai-podcast-voiceover-skill
```

As a Codex plugin:

```bash
codex plugin marketplace add beatra-ai/ai-podcast-voiceover-skill
codex plugin add ai-podcast-voiceover@ai-podcast-voiceover-skill
```

As a GitHub Copilot CLI plugin:

```bash
copilot plugin marketplace add beatra-ai/ai-podcast-voiceover-skill
copilot plugin install ai-podcast-voiceover@ai-podcast-voiceover-skill
```

As a Gemini CLI extension:

```bash
gemini extensions install https://github.com/beatra-ai/ai-podcast-voiceover-skill
```

As an Antigravity CLI plugin:

```bash
agy plugin install https://github.com/beatra-ai/ai-podcast-voiceover-skill
```

With the GitHub CLI:

```bash
gh skill install beatra-ai/ai-podcast-voiceover-skill ai-podcast-voiceover
```

Or clone this repository and copy `skills/ai-podcast-voiceover` into `~/.claude/skills/` for Claude Code,
`~/.cursor/skills/` for Cursor, `~/.agents/skills/` for Codex, `~/.codeium/windsurf/skills/` for Windsurf,
`~/.cline/skills/` for Cline, or `~/.openclaw/skills/` for OpenClaw.

Or paste this into your agent:

```text
Install the ai-podcast-voiceover skill from https://github.com/beatra-ai/ai-podcast-voiceover-skill (folder skills/ai-podcast-voiceover), then follow its SKILL.md to connect my Beatra account.
```

Tested in clean-room CI: Antigravity CLI (2026-11-09).

## Examples

<p align="center"><img src="assets/cover.webp" width="800" alt="Cover art for The Small Studio Show, a fictional solo podcast about shipping side projects. AI-generated with Beatra."></p>

[▶ Listen (MP3)](assets/sample.mp3)

*Episode 12 of The Small Studio Show, a 50-second solo episode read by one host voice from a short script about giving side projects a Friday deadline. AI-generated with Beatra.*

Ask your agent:

```text
Turn ./episode-12-script.md into episode 12 of The Small Studio Show: one consistent host voice, conversational pacing, and give me an MP3 I can publish.
```

Prompt:

```text
Welcome to The Small Studio Show. This is Episode twelve: why your side project needs a Friday deadline.

Most side projects don't die from bad ideas. They die from "someday."

So here's my point. Pick one small, shippable piece, and give it a deadline: this Friday, five p.m. Not a launch. Just one thing a real person can see. A landing page. A demo video. A working sign-up form.

Why Friday? A week is short enough to feel urgent, and long enough to finish something real. When Friday comes, ship what you have, even if it's rough.

Your takeaway: next Monday, write down one Friday deliverable, and tell one friend.

That's it for today. Keep it small, keep it shipping. See you next week.
```

## Inputs and outputs

| | Type | Formats | Specifications |
| --- | --- | --- | --- |
| **Input** | Text — Article, notes, or finished script | — | — |
| **Output** | Audio — Solo podcast episode read by one host voice | MP3 | 40 languages |
| **Output** | Audio — Background music (optional) | MP3 | 1 audio clip per request |
| **Output** | Text — Speakable episode script | — | editable |

## Technical Specifications & Output Limits

As of 2026-12-09. Live list: https://docs.beatra.ai/en/docs/models

- **Uploads** — up to 100 MB per file; the per-model input limits below also apply
- **Voice cloning** — 2 models (MiniMax Voice Clone, ElevenLabs Voice Clone); sample 10–300 s, up to 20 MB; consent attestation required
- **Text to speech** — 6 models (MiniMax Speech 2.8 HD, MiniMax Speech 2.8 Turbo, Doubao Seed TTS 3.0, Doubao Seed TTS 2.0, ElevenLabs v4 Turbo, ElevenLabs v4); FLAC, MP3, OPUS, PCM, WAV; 101 languages; sample rates 8, 16, 22.05, 24, 32, 44.1 kHz; up to 10000 characters per request
  - Languages (ISO 639 codes): zh, yue, en, es, fr, ru, de, pt, ar, it, ja, ko, id, vi, tr, nl, uk, th, pl, ro, el, cs, fi, hi, bg, da, he, ms, fa, sk, sv, hr, fil, hu, no, sl, ca, nn, ta, af, am, as, ast, az, be, bn, bs, ceb, ckb, cy, et, fuv, gl, gu, ha, hy, ig, is, jv, ka, kam, kea, kk, km, kn, ky, lb, lg, ln, lo, lt, luo, lv, mi, mk, ml, mn, mr, mt, my, ne, nso, ny, oc, ory, pa, ps, sd, sn, sq, sr, sw, te, tg, umb, ur, uz, wo, xh, yo, zu
- **Text to music** — 2 models (Suno 6, MiniMax Music 3.0); MP3
  - Suno 6: prompt up to 500, lyrics up to 5000, title up to 80 characters
  - MiniMax Music 3.0: prompt up to 2000, lyrics up to 3500, title up to 100 characters
- **Reference audio to music** — 2 models (Suno 6, MiniMax Music 3.0); MP3
  - Suno 6: prompt up to 500, lyrics up to 5000, title up to 80 characters; reference audio 6–480 s (FLAC, MP3, WAV)
  - MiniMax Music 3.0: prompt up to 300, lyrics up to 1000, title up to 100 characters; reference audio 6–360 s, up to 50 MB (FLAC, MP3, WAV)
- **Sound effects** — 1 model (ElevenLabs Sound Effects v3)

## Why use Beatra instead of calling model APIs directly

- **One account for every model this skill uses** — Voice cloning 2; Text to speech 6; Text to music 2; Reference audio to music 2; Sound effects 1 (MiniMax Voice Clone, ElevenLabs Voice Clone, MiniMax Speech 2.8 HD, MiniMax Speech 2.8 Turbo, Doubao Seed TTS 3.0, Doubao Seed TTS 2.0, ElevenLabs v4 Turbo, ElevenLabs v4, Suno 6, MiniMax Music 3.0, ElevenLabs Sound Effects v3) (as of 2026-12-09), behind one Beatra sign-in; no keys from individual model providers to manage.
- **You decide what gets paid for** — Paid renders run only when you ask for that exact render or approve its card, which shows the live credit estimate.
- **Direction before rendering** — the skill plans, directs, and reviews the work, then renders it on Beatra.
- **Files you can verify** — every file under `skills/` matches the release archive on cdn.beatra.ai byte for byte, checked by SHA-256 before each push; the only addition is `install-source.json`, which says the copy came from GitHub.
- **Updates you control** — no self-updater; update with the tool you installed it with.
- **Runs in your agent** — Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw.

## What you get

- **Make source material easy to hear** — Turn articles, notes, and finished writing into a spoken episode with clear transitions, natural rhythm, and listener-friendly structure.
- **Keep the host direction consistent** — Choose a fitting current voice, keep names and specialist terms clear, and reuse the show direction as new episodes take shape.
- **Shape each episode with clarity** — Bring the script, host direction, pronunciation notes, and episode focus together in one listener-ready production brief.

## Use cases

- **Article-to-podcast audio** — Turn an article, newsletter, or research note into a focused episode that listeners can follow from the opening through the close.
- **News and expert commentary** — Give explainers, analysis, and knowledge shows a steady host voice with clear names, numbers, and technical terms.
- **Branded solo series** — Build a familiar host direction for recurring insight, education, and founder-led podcast episodes.
- **Podcast trailers and show introductions** — Create concise trailer, opener, and recurring sign-off audio that helps a show sound cohesive across episodes.

## FAQ

### What can AI Podcast Voiceover create?

Solo podcast episodes. It turns supplied articles, notes, outlines, and finished scripts into listener-friendly episodes with one consistent host voice, natural pacing, clear pronunciation, and MP3 episode audio.

### Can I keep one host voice across a series?

Yes. The voice, language, delivery settings, opener, closer, and pronunciation notes are kept as the show's host setup and reused in later episodes.

### What material works well for a podcast episode?

Articles, newsletters, research notes, expert commentary, show outlines, and final scripts all provide strong starting points for an episode tailored to listeners.

## Updates and security

Since the 2026-10 release, this skill contains no self-updater: it runs only the
files you installed and never replaces them on its own. Update it with the tool
you installed it with — `npx skills update ai-podcast-voiceover` or `gh skill update ai-podcast-voiceover`.
Details: `references/updates-and-security.md` inside the skill.

## License

The skill files in this repository (`SKILL.md`, references, and scripts) and this README are licensed under
[MIT-0](LICENSE): free to use, modify, and redistribute, including commercially, with no attribution required.

Media generation runs on Beatra's cloud service under the [Beatra Terms of Service](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-podcast-voiceover-skill).

## Links

- Skill page — https://beatra.ai/skills/ai-podcast-voiceover?utm_source=github&utm_medium=flagship&utm_campaign=ai-podcast-voiceover-skill
- Website — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-podcast-voiceover-skill
- Docs — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-podcast-voiceover-skill
- Console — https://console.beatra.ai
- For AI agents — https://beatra.ai/llms.txt (index) · https://beatra.ai/llms-full.txt (every skill in one file)
