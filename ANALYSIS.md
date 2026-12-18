# ANALYSIS — clawrecord

Static deep-dive of `luka2chat/clawrecord`, a gamified OpenClaw usage tracker (XP, ranks, achievements, GitHub-based leaderboard). Authorization level: **static-only** (no install, no build, no execution).

## 1. Repos cloned

| Field | Value |
|---|---|
| URL | https://github.com/luka2chat/clawrecord |
| Commit | `150f3335bb8a33ef911d7670e280990a52051649` ("fix: responsive layout overflow causing content clipping on mobile", 2026-03-12) |
| License | Declared MIT in `package.json` (`"license": "MIT"`) and README — **but no `LICENSE` file exists in the repo** (verified: `ls LICENSE` fails). README's "See LICENSE" link is broken. |
| Size | 668 KB on disk (shallow clone, `--depth 1`) |

## 2. Architecture map

Hybrid Python-pipeline + static-site + Electron-shell app. Pipeline: `OpenClaw runtime → hook/session JSONL → collect.py → score.py → generate_pages.py → docs/ static dashboard → GitHub Pages`.

```
clawrecord/
├── hooks/clawrecord-hook/
│   ├── handler.js           # OpenClaw event hook: appends message/command events as JSONL
│   │                        #   to ~/.openclaw/logs/clawrecord.jsonl (54 lines, fail-silent)
│   └── HOOK.md
├── scripts/
│   ├── collect.py           # 431 lines: parses ALL OpenClaw session JSONL + sessions.json +
│   │                        #   hook log + commands.log → data/raw/metrics.json
│   │                        #   (per-day aggregates: messages, tool_calls, tokens, cost,
│   │                        #    models, providers, channels, hours_active, max_turns)
│   ├── score.py             # 727 lines: THE GAMIFICATION ENGINE (see below)
│   ├── generate_pages.py    # 57 lines: bundles data/*.json into docs/data.js as
│   │                        #   `const D={...}` (no HTML generation; client-side rendering)
│   └── utils.py             # 125 lines: TOOL_XP_WEIGHTS, SKILL_TOOL_MAP, classify_tool(),
│                            #   tool_xp(), JSON helpers, OpenClaw path resolution
├── data/
│   ├── config.json          # ALL game rules: xp_weights, 8 levels, 10 leagues, 6 skills,
│   │                        #   streak_multiplier, hp, daily_quests, 21 badges w/ tiers,
│   │                        #   i18n ui_text — the engine is fully data-driven
│   ├── raw/metrics.json     # Collector output (committed sample present)
│   └── user_stats.json, tasks.json, check_ins.json, daily_quests.json,
│       usage_analytics.json, public_profile.json   # Engine outputs (committed)
├── docs/                    # Static dashboard (GitHub Pages target)
│   ├── index.html, styles.css
│   ├── app.js               # 706 lines: vanilla-JS client-side renderer consuming data.js
│   ├── data.js              # Generated bundle
│   └── setup.js             # First-run setup screen logic
├── electron/
│   ├── main.js              # 518 lines: Electron shell wrapping the dashboard; spawns
│   │                        #   python3 collect/score/generate via child_process
│   └── preload.js           # 32-line contextBridge
├── leaderboard/             # EMPTY directory (placeholder only)
├── .github/workflows/deploy.yml   # Daily cron (0 0 * * *): score.py → generate_pages.py
│                                  #   → GitHub Pages; skips collect if metrics.json committed
├── deploy.yml.bak           # Stale backup of the workflow (repo clutter)
├── tests/unit/              # pytest: test_score.py, test_utils.py
├── tests/e2e/               # Playwright: app-launch, dashboard, ipc-handlers, setup-screen
└── DAY3-CLAWRECORD-README.md      # Hackathon-style day-3 dev log (left in repo)
```

### Gamification engine (`scripts/score.py` + `data/config.json` + `scripts/utils.py`)

All rules live in `config.json`; `score.py` is a pure recompute-from-raw batch job (idempotent, no incremental state except preserved badge dates / record highs). Components:

- **XP** (`calc_daily_xp`, `score.py:41-53`): `user_msgs×3 + assistant_msgs×2 + Σ tool_xp(tool)×count + multi-turn bonus (2 XP/turn past 3) + skill_diversity×10`. Tool XP is substring-matched (`utils.py:tool_xp`, e.g. "bash"→8, "browser"→10, default 3).
- **Streak multiplier** (`get_streak_multiplier`, `score.py:56-61` + `main`, `score.py:597-607`): config table of `min_streak → multiplier`; **applied only to the current day** (`day_streak = streak if date_str == today else 1`) — historical XP is recomputed at 1× each run, so total XP changes retroactively as streak changes.
- **Streak + HP** (`calc_streak`, `score.py:66-107`): Duolingo-style. Iterates day-by-day from first activity; gaps > `decay_after_days` drain HP; gaps > 1 day consume a streak freeze if available else reset streak; freezes earned every `streak_freeze_earn_days` consecutive days, capped; HP=0 ⇒ streak=0.
- **Levels** (`calc_level`, `score.py:112-124`): linear scan over 8 config levels (0 → 200,000 XP, "Novice Tamer" → "AI Overlord").
- **Skills** (`calc_skills`, `score.py:129-158`): 6 skill cards; tool-call XP routed via `classify_tool()` substring map; message XP split evenly across skills used that day; `level = min(xp // xp_per_level, max_level)`; each level adds `power_per_level`.
- **Leagues** (`calc_league`, `score.py:163-178`): weekly XP (since Monday, UTC) thresholded against 10 league tiers (Bronze→Diamond).
- **Achievements** (`check_achievements`, `score.py:315-419`): **data-driven condition evaluator**. `get_metric()` is a switch over ~16 condition types (`total_sessions`, `streak`, `unique_tools`, `specific_skill`, `all_skills_level`, `hour_messages`, `comeback`, `channel_used`, …); each badge defines `condition` + `tiers[]` in config; highest satisfied tier unlocks (21 badge types × up to 5 tiers = "47 achievements" marketing count).
- **Daily quests** (`generate_daily_quests`, `score.py:424-504`): **deterministic** — `random.Random(md5(today)[:8])` seeds challenge pick + 3-skill combo sample, so every user worldwide gets the same quests on the same day. Progress computed from today's metrics (combo/challenge/streak triple).
- **Claw Power** (`calc_claw_power`, `score.py:183-194`): composite = `xp×1 + streak×50 + badge_tier_count×100 + avg_skill_level×200` (weights configurable).
- **Public profile** (`build_public_profile`, `score.py:555-579`): exports level/XP/power/streak/badges/top-skills + `"signature": "sha256:" + sha256(json)` — a **keyless hash**, i.e. tamper-evidence only against people who can't recompute SHA-256 (everyone can). Not a real signature.

### Decentralized GitHub leaderboard

**Not implemented in this repo.** The mechanism is: `score.py` emits `data/public_profile.json` → user manually opens a **pull request to a separate repo** (`luka2chat/clawrecord-leaderboard`, linked from `docs/app.js:595` and README:74) → that repo's registry aggregates profiles. Claimed anti-cheat (README "Anti-Cheat" section): raw data is machine-generated, SHA-256 "signature", and "the global registry checks XP growth rate anomalies" — all enforcement lives in the external leaderboard repo, which is not part of this codebase. The local `leaderboard/` directory is empty.

## 3. Core flows

**Flow A — Usage capture [static]**: OpenClaw runtime fires events → `hooks/clawrecord-hook/handler.js` appends `{ts, session, event, data}` JSONL to `~/.openclaw/logs/clawrecord.jsonl` (errors swallowed to never disrupt OpenClaw) → `collect.py` separately parses session JSONL archives + `sessions.json` + hook log + `commands.log` → per-day aggregates → `data/raw/metrics.json`.

**Flow B — Score recompute [static]**: `score.py main()` → load config + metrics + existing stats → `calc_streak` → per-day `calc_daily_xp` × streak multiplier (today only) → `calc_level` → `calc_skills` → `calc_league` → `check_achievements` (preserving original unlock dates from existing stats) → `calc_claw_power` → records (max with historical) → `generate_daily_quests` → write 5 JSON outputs + `public_profile.json`.

**Flow C — Dashboard publish [static]**: `generate_pages.py` inlines all JSON into `docs/data.js` (`const D=...`) → `docs/app.js` renders client-side (no framework) → GitHub Actions `deploy.yml` (push or daily midnight-UTC cron) reruns score+generate and deploys to Pages. If `metrics.json` is committed, CI skips collection — the committed sample data drives the live demo site.

**Flow D — Desktop app [static]**: `electron/main.js` opens a `BrowserWindow` loading the dashboard, exposes IPC via `preload.js`, and shells out to `python3 scripts/collect.py && score.py && generate_pages.py` (`spawn`/`execSync`) to refresh data in-app.

**Flow E — Leaderboard submission [static]**: user clicks "Join leaderboard" in dashboard → link to `github.com/luka2chat/clawrecord-leaderboard` → manual PR containing their `public_profile.json`. Zero infrastructure; zero in-repo automation.

## 4. Run evidence

**Not run: static-only.** The authorizing request prohibits executing third-party code. `collect.py`/`score.py` (Python) and the Electron shell were read but not executed. All findings are from source at commit `150f333`.

## 5. Risks & notable findings

- **License uncertainty**: `package.json` declares MIT and README links to `LICENSE`, but **no LICENSE file exists**. Reuse rights rest solely on the package.json declaration — flag for any derivative use.
- **"Anti-cheat" is security theater**: the `public_profile.json` signature is a keyless SHA-256 of the payload (`score.py:573-574`) — anyone can regenerate a profile with forged XP and a valid "signature". Real validation, if any, is in the separate leaderboard repo (not inspectable here). Self-reported XP leaderboards are trivially gameable; treat as fun-only.
- **Streak multiplier retroactivity**: total XP is recomputed from raw daily data each run with the multiplier applied only to "today" (`score.py:600-604`) — your all-time XP total depends on *when* you last ran the scorer, not just what you did. Two users with identical histories but different run schedules get different totals.
- **Substring-based classification is naive**: `tool_xp()` / `classify_tool()` match substrings (`utils.py`), so a tool named "shellfish" earns exec-tier XP and "webinar" counts as a browser tool. Fine for a toy; wrong for anything serious.
- **No install-time execution**: no `postinstall` hooks in `package.json`. The Electron app does `spawn`/`execSync` of `python3` at runtime (`electron/main.js`), and the OpenClaw hook must be manually copied into `~/.openclaw/hooks/` — expected for the product, but means the app depends on a system Python 3.
- **Repo clutter / immaturity signals**: `deploy.yml.bak` committed, `DAY3-CLAWRECORD-README.md` dev log committed, empty `leaderboard/` dir, sample user data committed to `data/`. Consistent with a hackathon-speed project ("DAY3").
- **Deprecated APIs**: `datetime.utcnow()` throughout `score.py` (deprecated in Python 3.12+).
- **Hardcoded endpoints**: GitHub repo URLs and the external leaderboard repo URL in `docs/app.js:595`; OpenClaw state dir `~/.openclaw` overridable via `OPENCLAW_STATE_DIR` env (`utils.py`, `handler.js`, `electron/main.js`) — decent.
- **Tests exist**: pytest unit tests for `score.py`/`utils.py` and 4 Playwright e2e specs — better coverage discipline than the repo's size suggests (not run).
- **Timezone handling**: streak/quest logic uses naive UTC dates; users near midnight get split days.

## 6. Confidence & gaps

- **High confidence**: XP/level/achievement/streak/quest/league mechanics — `score.py`, `utils.py`, and `config.json` were read in full; the engine is small and fully traceable.
- **High confidence**: leaderboard is PR-to-external-repo with no in-repo code — `leaderboard/` is empty and the only references are README + one link in `docs/app.js`.
- **Medium confidence**: `collect.py` session-parsing correctness against real OpenClaw output formats (read partially; format assumptions not validated against a live OpenClaw install).
- **Not deeply read**: `docs/app.js` rendering details (706 lines, sampled), `electron/main.js` IPC surface (sampled), CSS/i18n completeness.
- **Not verified at runtime**: whether the pipeline actually runs end-to-end, whether the demo site's committed `metrics.json` matches what `score.py` would produce.

## 7. Borrow-worthy for CommandDeck

1. **Fully data-driven game rules** — `data/config.json` + `scripts/score.py`. Every XP weight, level threshold, league cutoff, badge condition, and quest pool is config, and the engine is one pure recompute function `raw_metrics → user_stats`. For CommandDeck this means game balance can be tuned without touching code, and the whole engine is trivially testable (as their `tests/unit/test_score.py` shows). This is the right architecture for a gamification layer — steal the *shape*.
2. **Generic achievement condition evaluator** — `score.py:356-419`. A `get_metric()` switch over ~16 condition types driven by declarative badge definitions with multi-tier thresholds. Adding an achievement = adding config, not code. Directly adaptable to agent-centric metrics (tasks completed, PRs merged, tokens burned).
3. **Deterministic daily quests via seeded RNG** — `score.py:431-439`. `random.Random(md5(date))` gives everyone the same daily quests with zero server state. Cute, free, and worth copying for "daily directives" in CommandDeck.
4. **Duolingo streak+HP+freeze model** — `score.py:66-107`. Day-cursor simulation with decay-after-N-days, freeze earning/consumption, and HP-gated streak death. More engaging than a bare streak counter and fully self-contained in ~40 lines.
5. **Composite "power" score** — `score.py:183-194`. One number combining XP + streak + badges + skill levels with config weights — exactly what an RTS-style command center wants for a unit's "veterancy" rating.
6. **Zero-infra static dashboard pipeline** — `generate_pages.py`'s `const D={...}` bundle + client-side renderer + a daily-cron GitHub Actions republish. Cheapest possible "live dashboard" pattern.
7. **Anti-patterns to avoid**: keyless SHA-256 "signatures" presented as anti-cheat; substring-based tool/skill classification; retroactive XP recomputation dependent on run timing; declaring a license without shipping the LICENSE file; committing sample user data and `.bak` files.
