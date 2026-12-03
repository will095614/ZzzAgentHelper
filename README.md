<div align="center">

# ZzzAgentHelper

**An offline knowledge base that lets any AI agent answer Zenless Zone Zero Drive Disc
and character graduation ("max-out") questions — no web access required.**

[![Version](https://img.shields.io/badge/Game%20Version-3.4%20The%20Finality%20of%20the%20Day-blue)](zzz_knowledge-base.md#1-version--roster)
[![Agents](https://img.shields.io/badge/Agents-64%20covered-green)](zzz_knowledge-base.md#5-agent-graduation-entries)
[![Drive Discs](https://img.shields.io/badge/Drive%20Disc%20Sets-32-orange)](zzz_knowledge-base.md#35-set-catalog-32-live-s-rank-sets)
[![Languages](https://img.shields.io/badge/Languages-EN%20%2F%20%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-lightgrey)](README.zh-TW.md)
[![Fan Project](https://img.shields.io/badge/Unofficial-Fan%20Project-purple)](#disclaimer)

**English** | [繁體中文](README.zh-TW.md)

<a href="zzz_knowledge-base.md#sunbringer--genesis-flare-armorer-s-roscaelifer-34"><img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/5/5a/Agent_Sunbringer_Icon.png/revision/latest/scale-to-width-down/160?cb=20261202100840" width="128" alt="Sunbringer"></a>
<a href="zzz_knowledge-base.md#robin--ether-defense-s-unknown-realm-34-free"><img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/6/6f/Agent_Robin_Icon.png/revision/latest/scale-to-width-down/160?cb=20261202101314" width="128" alt="Robin"></a>

*Version 3.4's newest Agents — Sunbringer （挽晝） and Robin. Six Drive Discs, one W-Engine, one graduation target — every build in this repo is worked out to numbers, not vibes.*

</div>

**Coverage:** all **64 live Agents** (50 S-Rank / 13 A-Rank / 1 I-Rank) and all **32 S-Rank Drive Disc sets**, current for game version **3.4 "The Finality of the Day"** （長日終盡， live since 2026-12-02).

**Languages:** knowledge base body in English (for AI efficiency) with a bidirectional EN ↔ Traditional Chinese （繁體中文） lookup table. Answer in the language the user writes in.

---

## Files

| File | What it is |
|---|---|
| [`zzz_kb_index.md`](zzz_kb_index.md) | **Start here.** Small index/router (~7 KB): answer workflow, question routing table, and line-number indexes into the full KB (64 Agents, 32 sets). |
| [`zzz_knowledge-base.md`](zzz_knowledge-base.md) | The full knowledge base (~157 KB, 1,525 lines): Drive Disc system, progression costs, stat theory, per-Agent graduation entries, source ledger, and the EN ↔ zh-TW lookup table. |
| [`README.zh-TW.md`](README.zh-TW.md) | Traditional Chinese version of this README （繁體中文版說明）. |

## Featured Agents

Every live Agent has a full graduation entry. Two featured Agents — click an icon to jump straight to that Agent's build:

<div align="center">

<a href="zzz_knowledge-base.md#seed--electric-attack-s-obol-squad-22"><img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/f/fb/Agent_Seed_Icon.png/revision/latest/scale-to-width-down/160?cb=20250904110709" width="96" alt="Seed"></a>
<a href="zzz_knowledge-base.md#astra-yao--ether-support-s-stars-of-lyra-15"><img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/b/b8/Agent_Astra_Yao_Icon.png/revision/latest/scale-to-width-down/160?cb=20251125002054" width="96" alt="Astra Yao"></a>

**Seed （希德）** — Electric Attack, Obol Squad · **Astra Yao （耀嘉音）** — Ether Support, Stars of Lyra

</div>

Entries are organized by specialty — <img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/3/30/Icon_Attack.png/revision/latest/scale-to-width-down/24?cb=20240704113633" width="16" alt="Attack"> Attack 18 · <img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/5/53/Icon_Stun.png/revision/latest/scale-to-width-down/24?cb=20240704113653" width="16" alt="Stun"> Stun 12 · <img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/d/d2/Icon_Anomaly.png/revision/latest/scale-to-width-down/24?cb=20240704113735" width="16" alt="Anomaly"> Anomaly 13 · <img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/2/2f/Icon_Support.png/revision/latest/scale-to-width-down/24?cb=20240704113754" width="16" alt="Support"> Support 8 · <img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/f/fb/Icon_Defense.png/revision/latest/scale-to-width-down/24?cb=20240704113713" width="16" alt="Defense"> Defense 6 · <img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/e/ef/Icon_Rupture.png/revision/latest/scale-to-width-down/24?cb=20250606203454" width="16" alt="Rupture"> Rupture 5 · <img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/b/ba/Icon_Armorer.png/revision/latest/scale-to-width-down/24?cb=20260909073142" width="16" alt="Armorer"> Armorer 2.

## Drive Disc Sets

All 32 S-Rank sets are documented with verbatim 2-piece/4-piece effects and 4+2 combination logic. A sample of the roster:

<div align="center">

<img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/0/03/Drive_Disc_Woodpecker_Electro_S.png/revision/latest/scale-to-width-down/200?cb=20240708082513" width="64" alt="Woodpecker Electro">
<img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/7/7d/Drive_Disc_Puffer_Electro_S.png/revision/latest/scale-to-width-down/200?cb=20240708083953" width="64" alt="Puffer Electro">
<img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/1/1b/Drive_Disc_King_of_the_Summit_S.png/revision/latest/scale-to-width-down/200?cb=20250606143208" width="64" alt="King of the Summit">
<img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/2/2f/Drive_Disc_Branch_%26_Blade_Song_S.png/revision/latest/scale-to-width-down/200?cb=20241218225047" width="64" alt="Branch & Blade Song">
<img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/6/62/Drive_Disc_Fanged_Metal_S.png/revision/latest/scale-to-width-down/200?cb=20240708082850" width="64" alt="Fanged Metal">
<img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/e/e9/Drive_Disc_Moonlight_Lullaby_S.png/revision/latest/scale-to-width-down/200?cb=20250904185836" width="64" alt="Moonlight Lullaby">
<img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/0/02/Drive_Disc_Yunkui_Tales_S.png/revision/latest/scale-to-width-down/200?cb=20250606142958" width="64" alt="Yunkui Tales">
<img src="https://static.wikia.nocookie.net/zenless-zone-zero/images/3/3b/Drive_Disc_Monument_of_the_Star_S.png/revision/latest/scale-to-width-down/200?cb=20261202041510" width="64" alt="Monument of the Star">

**Woodpecker Electro** · **Puffer Electro** · **King of the Summit** · **Branch & Blade Song** · **Fanged Metal** · **Moonlight Lullaby** · **Yunkui Tales** · **Monument of the Star** (new in 3.4)

</div>

## Install as a skill

Download [`zzz_help_skill_pack.md`](https://github.com/will095614/ZzzAgentHelper/releases/download/v3.4/zzz_help_skill_pack.md) from the [v3.4 Release](https://github.com/will095614/ZzzAgentHelper/releases/tag/v3.4) and give it to your AI assistant: upload the file and ask the assistant to save it as a skill named `zzz_help`. The pack holds the skill instructions, the index and the full knowledge base in one file, with line numbers adjusted for the combined file.

Alternatively, clone the repo straight into the skills folder:

```bash
git clone https://github.com/will095614/ZzzAgentHelper.git ~/workspace/custom-skills/zzz_help
```

Once installed, ZZZ build and graduation questions route through the skill automatically.

## How to use

**For AI agents:** load `zzz_kb_index.md` first, then read only the line ranges it points to in `zzz_knowledge-base.md`. Typical flow for *"I just pulled X, how do I max her out?"*:

1. Find X in the Agent Index → read that §5 entry (~12 lines).
2. Add §2.5 (universal investment order) and §6 (new-pull playbook).
3. Answer in order: role → Discs (4+2, main stats) → W-Engine → investment order → graduation targets → teams → common mistakes. State the tier reached: **Usable / Graduated / Perfect** (§4.7).

**For players:** the same entries work as build guides — each Agent entry lists recommended sets with alternatives, Slot 4/5/6 main stats, sub-stat priorities and numeric targets, W-Engine rankings, skill/Core priorities, Mindscape stop points, teams, a step-by-step max-out path, and common mistakes.

## What's inside

- **§1 Version & Roster** — 3.4 dates and banners, the 64-Agent live roster, and an appendix of announced-but-unreleased Agents (kept strictly separate; e.g. Kafka releases 2027-01-01 and has no graduation guidance).
- **§2 Progression Systems** — promotion, skill, Core Skill and W-Engine upgrade costs; Potential Vision （潛能影像）; the universal investment order for a new pull.
- **§3 Drive Disc System** — partitions and main stats, sub-stat roll values, enhancement costs, Area Patrol farming, Bardic Needle crafting, Tuning Calibrators and Resonating Cores, all 32 set effects, and 4+2 / 2+2+2 combination logic.
- **§4 Stat Theory & Graduation Tiers** — damage zones, build-deciding breakpoints (e.g. Miyabi 80% CRIT, Trigger 90% CRIT, Alice 140 Anomaly Mastery), sub-stat value by specialty, endgame expectations, and the three graduation tiers.
- **§5 Agent Graduation Entries** — one uniform entry per live Agent, each with sets, main/sub stats, numeric targets, W-Engines, investment order, teams, and pitfalls.
- **§6 New-Pull Playbook** — Day 1 / Week 1 checklists and when to stop farming.
- **§7 Teams & Endgame** — team archetypes and endgame expectations.
- **§8 Source Ledger** — every source used, rejected sources with reasons, and a conflicts & unknowns register.
- **§9 EN ↔ zh-TW Lookup** — Agents (64/64), sets (32/32), stats, systems, and 77 verified W-Engine names in Traditional Chinese.

## Evidence policy

This knowledge base was built under a strict no-hallucination rule:

- Every number traces to a source listed in §8. Key claims were cross-checked against at least two independent evidence lines (sites that merely import Prydwen data count as one line).
- Values that could not be verified are marked **UNKNOWN** — never estimated or filled in. Arithmetic derivations are marked **[inference]** with their cap logic; single-source and contested values keep their caveats, and contested builds are presented side by side with their conditions.
- Beta/test-server values are excluded (example: Monument of the Star's 4-piece DEF-ignore is **20%** at release; 16% figures circulating online are beta data).
- Traditional Chinese names come only from official sources (HoYoverse announcements, HoYoWiki, official name tables); unverified translations are marked as such.
- Research breadth: ~98 verified domains examined, 285+ pages opened in the main research passes, 77 candidate sources rejected with reasons recorded.

## Updating

When a new game version drops, follow the update procedure in the knowledge base front matter: re-ground the roster from official notices, add new Agents/sets in the uniform §5 schema, re-check thresholds whose kits changed, move superseded builds into the §8.4 conflict register instead of deleting them, refresh the source ledger, then regenerate the index line numbers from the KB headings. Never edit a number without a source.

## 繁體中文簡介

ZzzAgentHelper 是絕區零（ZZZ）的離線知識庫，讓 AI agent 不必上網也能回答驅動光碟配裝與角色畢業問題，玩家也可直接查閱。

- 涵蓋 3.4 版全部 64 位可玩角色與 32 套 S 級驅動光碟。
- 每位角色都有畢業條目：套裝與替代、4/5/6 號位主詞條、副詞條優先與數值門檻、音擎排名、技能與核心優先、意象影畫停點、配隊、逐步養成順序與常見錯誤。
- 使用方式：先讀 `zzz_kb_index.md` 索引，再依行號跳讀 `zzz_knowledge-base.md` 對應段落。
- 證據紀律：每個數字都有來源；查不到的標「未定」（UNKNOWN），不推估、不編造；beta 數字全數排除；繁中譯名只認官方來源。
- 語言政策：依使用者提問的語言輸出（中文問中文答、英文問英文答），專有名詞透過 §9 對照表雙向轉換。

## Disclaimer

Unofficial fan-made reference. Not affiliated with or endorsed by HoYoverse. Zenless Zone Zero and all related names and images are trademarks and copyrighted works of their respective owners; Agent, Drive Disc, and UI images shown here are © HoYoverse, served via the [Zenless Zone Zero Wiki (Fandom)](https://zenless-zone-zero.fandom.com) for identification purposes. Build recommendations synthesize community sources (official notices, Fandom, Prydwen, Game8, Icy Veins, and CJK community guides) as of 2026-12-03; game balance and community consensus change over time — check §8 for source dates before treating any number as final.
