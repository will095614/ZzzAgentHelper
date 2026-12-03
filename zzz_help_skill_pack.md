---
name: zzz_help
description: Answer Zenless Zone Zero Drive Disc build and character graduation questions offline from a verified knowledge base covering all 64 live Agents and 32 disc sets in version 3.4. Use for any ZZZ build, max-out, set, stat breakpoint, cost or team question.
---

# zzz_help — Single-File Skill Pack

This one file is the complete zzz_help skill for AI assistants that cannot clone a Git repository. It contains everything the multi-file skill has, in three parts:

- **Part 1 — Skill instructions:** how to answer, the evidence discipline, language rules, maintenance.
- **Part 2 — Index & router:** question routing table plus line indexes into Part 3.
- **Part 3 — Knowledge base:** the full verified ZZZ v3.4 reference (64 Agents, 32 Drive Disc sets, costs, breakpoints, source ledger, EN↔zh-TW lookup).

**Install:** save this file as a skill named `zzz_help` (if a skill named `zzzhelper` already exists, overwrite/update it with this file). If your platform's naming rules require hyphens instead of underscores, `zzz-help` is the same skill. Answer ZZZ questions by reading Part 2 first, then only the Part 3 line ranges it points to. Line numbers in Part 2 are absolute line numbers in this file.

Source repo: https://github.com/will095614/ZzzAgentHelper (multi-file version, same content).

---

# Part 1 — Skill Instructions

# ZZZ Drive Disc Builds

## Answer from the knowledge base

- Read Part 2 of this file first. It is the router for the full knowledge base in Part 3 and holds the answer workflow, the question routing table and the line indexes.

- Read only the line ranges the index points to in Part 3. Never load the whole knowledge base when an index entry covers the question.

- Answer build and max-out questions in this order: role, Drive Discs with 4+2 sets and main stats, W-Engine, investment order, graduation targets, teams, common mistakes.

- State the graduation tier the build reaches, using the Usable, Graduated and Perfect tiers from section 4.7 of the knowledge base.

- Answer cost questions from section 2 and section 4.6. Answer stat breakpoint questions from the section 4.2 table, then confirm against the Agent entry in section 5.

- Present two sourced positions side by side with their conditions when the knowledge base records a contested build. Never silently pick one side.

## Keep the evidence discipline

- Treat UNKNOWN in the knowledge base as not verified. Say so plainly and never estimate a number to fill the gap.

- Present values marked [inference] with their cap logic, and keep the caveat on values marked [single-source] or [contested].

- Treat only the 64 Agents in section 1.2 as live and playable. Give appendix Agents from section 1.3 their release date and no graduation guidance.

- Check section 8 before repeating any number the user challenges. It holds the source ledger and the conflicts and unknowns register.

## Match the user's language

- Respond in the language the user writes in. Chinese question, Chinese answer. English question, English answer.

- Convert Agent names, set names and stat terms through the section 9 lookup table, which works in both directions.

- Give the other language's term in parentheses on first use, then use the user's language consistently.
- Users may ask in CJK community slang （32穿， 0+1, 主C, 拐， 歪， 保底， Agent nicknames such as 鯊魚妹 for Ellen). Resolve slang through section 9.6 of the knowledge base, then answer from the section it points to.

## Maintain the knowledge base

- Follow the update procedure in the knowledge base front matter when a new game version drops. Re-ground the roster from official notices before editing any entry.

- Move superseded builds into the section 8.4 conflict register instead of deleting them, and refresh the source ledger with every change.

- Regenerate the index line numbers from the knowledge base headings after any edit, and update the version badge and hero Agents in both README files.

- Regenerate this single-file pack after any knowledge base or index edit, with line numbers shifted to absolute positions in the pack. The multi-file source lives at https://github.com/will095614/ZzzAgentHelper.

- Never edit a number without a source. Record the source in section 8 in the same change.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Zenless Zone Zero Wiki on Fandom](https://zenless-zone-zero.fandom.com/wiki/Drive_Disc) for checking a set effect, Agent stat or version fact the knowledge base marks UNKNOWN. Verify the value on the page itself and record it in section 8 before answering with it.

---

# Part 2 — Index & Router

**Full knowledge base:** Part 3 of this file (the full knowledge base). This index points into Part 3 by section and line range; line numbers below are absolute line numbers in this combined file. Line numbers match the 2026-12-03 revision (32% PEN + slang additions); if the KB is edited later, section headings (§ numbers) are the stable anchors — regenerate line numbers from headings.

## How to answer (read this first)

1. **"I just pulled X, how do I max her out?"** → Find X in the Agent Index below, read only that entry (about 12 lines) plus §2.5 (universal investment order) and §6 (new-pull playbook). Answer in order: role → Discs (4+2, mains) → W-Engine → investment order → graduation targets → teams → common mistakes. State the tier reached (Usable / Graduated / Perfect, §4.7).
2. **Disc system questions** (mains, subs, farming, crafting) → §3. Set effect questions → §3.5 (Set Index below). "Which 4pc for my team?" → the Agent's §5 entry first, then §3.6 combination logic.
3. **"How much does maxing cost?"** → §2 (promotion/skills/W-Engine costs) and §4.6 (resource planning).
4. **Stat breakpoints** ("how much CRIT does X need?") → §4.2 table, then X's §5 entry for the full accounting.
5. **Language:** Respond in the language the user writes in — Chinese question, Chinese answer; English question, English answer. Convert names/terms with §9 (EN↔zh-TW lookup, works both ways). On first use give the other language's term in parentheses. If the user uses CJK community slang （32穿， 0+1, 主C, 歪， 保底， Agent nicknames like 鯊魚妹）, resolve it via §9.6 first, then answer from the anchored section.
6. **Evidence discipline (never break):** UNKNOWN in the KB means not verified — say so, never estimate. [inference] values are arithmetic derivations — present with their cap logic. [single-source] / [contested] values keep their caveat. Only the 64 Agents in §1.2 are live; §1.3 appendix Agents (e.g. Kafka, 2027-01-01) are NOT playable — give the release date, no graduation guidance. Where the KB records two sourced positions, present both with conditions.

## Routing table

| Question type | Read |
|---|---|
| Build / max-out one Agent | Agent Index → that §5 entry; add §2.5 + §6 |
| Which set / set effect | Set Index → §3.5 row; then §3.6 |
| Main/sub stats, roll values, enhancement | §3.1–§3.3 |
| Farming, Bardic Needle, Calibrator/Core | §3.4 |
| Costs: levels, skills, Core, W-Engine | §2.1–§2.3, §4.6 |
| Potential Vision （潛能影像） | §2.4 |
| Stat caps & breakpoints | §4.2, then §5 entry |
| Teams / endgame expectations | §7, §4.5 |
| Version, banners, roster, upcoming Agents | §1.1–§1.3 |
| Gacha: pity, 50/50, pull costs （保底/歪/墊池子） | §1.4 |
| Community slang （32穿， 0+1, 主C, 拐， nicknames) | §9.6, then the anchored section |
| EN↔zh-TW names & terms | §9 (Agents 9.1, sets 9.2, stats 9.3, systems 9.4, W-Engines 9.5, slang 9.6) |
| "Where did this number come from?" | §8 source ledger; §8.4 conflicts & unknowns register |

## Section map (line ranges in the full KB)

| § | Section | Lines |
|---|---|---|
| 1 | 1. Version & Roster | 23–122 |
| 2 | 2. Progression Systems (what "max-out" costs) | 320–368 |
| 3 | 3. Drive Disc System | 369–514 |
| 4 | 4. Stat Theory & Graduation Tiers | 515–593 |
| 5 | 5. Agent Graduation Entries | 594–1387 |
| 6 | 6. New-Pull Playbook | 1388–1428 |
| 7 | 7. Teams & Endgame | 1429–1455 |
| 8 | 8. Source Ledger | 1456–1551 |
| 9 | 9. EN ↔ zh-TW Lookup (bidirectional name/term table) | 1552–1773 |

Key subsections: §1.4 Signal Search (306–319) · §2.5 investment order (356–368) · §3.5 set catalog (461–501) · §3.6 combination logic (502–514) · §4.2 breakpoints (530–554) · §4.7 tiers (584–593) · §6 playbook (1388–1428) · §8.4 conflicts register (within §8) · §9.6 community slang (1737–1773).

## Agent index (64 live Agents → §5 entry lines)

| Agent | Lines | Agent | Lines |
|---|---|---|---|
| Ellen Joe | 600–610 | Burnice White | 990–1000 |
| Nekomiya Mana (Nekomata) | 612–622 | Tsukishiro Yanagi | 1002–1012 |
| Soldier 11 | 624–634 | Hoshimi Miyabi | 1014–1024 |
| Zhu Yuan | 636–646 | Vivian Banshee | 1026–1036 |
| Asaba Harumasa | 648–658 | Alice Thymefield | 1038–1048 |
| Evelyn Chevalier | 660–670 | Aria | 1050–1060 |
| Soldier 0 - Anby | 672–682 | Promeia | 1062–1072 |
| Hugo Vlad | 684–694 | Velina | 1074–1084 |
| Seed | 696–706 | Remielle Dan | 1086–1096 |
| Orphie Magnusson & Magus | 708–718 | Phoenix Reffaella | 1098–1108 |
| Ye Shunguang | 720–730 | Piper Wheel | 1110–1120 |
| Cissia | 732–742 | Alexandrina "Rina" Sebastiane | 1124–1134 |
| Pyrois | 744–754 | Astra Yao | 1136–1146 |
| Sigrid de l'Azur | 756–766 | Ukinami Yuzuha | 1148–1158 |
| Severian Lowell | 768–778 | Lucia Elowen | 1160–1170 |
| Anton Ivanov | 780–790 | Sunna | 1172–1182 |
| Billy Kid | 792–802 | Nicole Demara | 1184–1194 |
| Corin Wickes | 804–814 | Luciana "Lucy" de Montefio | 1196–1206 |
| Von Lycaon | 820–830 | Soukaku | 1208–1218 |
| Koleda Belobog | 832–842 | Caesar King | 1222–1232 |
| Qingyi | 844–854 | Zhao | 1234–1244 |
| Lighter | 856–866 | Robin | 1246–1256 |
| Trigger | 868–878 | Ben Bigger | 1258–1268 |
| Ju Fufu | 880–890 | Seth Lowell | 1270–1280 |
| Dialyn | 892–902 | Pan Yinhu | 1282–1292 |
| Nangong Yu | 904–914 | Yixuan | 1298–1308 |
| Norma Hollowell | 916–926 | Yidhari Murphy | 1310–1320 |
| Roxy Ifrita Pryce | 928–938 | Banyue | 1322–1332 |
| Anby Demara | 940–950 | Starlight - Billy Kid | 1334–1344 |
| Pulchra Fellini | 952–962 | Komano Manato | 1346–1356 |
| Grace Howard | 966–976 | Claret Flint | 1362–1372 |
| Jane Doe | 978–988 | Sunbringer | 1374–1386 |

Agent order in §5: Attack (§5.1) → Stun (§5.2) → Anomaly (§5.3) → Support (§5.4) → Defense (§5.5) → Rupture (§5.6) → Armorer (§5.7). Upcoming Agents (Kafka etc.) are in §1.3 only — no §5 entry exists.

## Set index (32 S-Rank sets → §3.5 row line)

| Set | Line | Set | Line |
|---|---|---|---|
| Swing Jazz | 467 | King of the Summit | 286 |
| Chaotic Metal | 468 | Shadow Harmony | 287 |
| Hormone Punk | 469 | Moonlight Lullaby | 288 |
| Soul Rock | 470 | Phaethon's Melody | 289 |
| Puffer Electro | 471 | Yunkui Tales | 290 |
| Shockstar Disco | 472 | Dawn's Bloom | 291 |
| Fanged Metal | 473 | Bunny in Wonderland | 292 |
| Thunder Metal | 474 | Notes From the Chained | 293 |
| Woodpecker Electro | 475 | White Water Ballad | 294 |
| Freedom Blues | 476 | Shining Aria | 295 |
| Inferno Metal | 477 | Thorned Rose | 296 |
| Chaos Jazz | 478 | The Sky Ablaze | 297 |
| Polar Metal | 479 | Feathered Fate | 298 |
| Proto Punk | 480 | Wuthering Salon | 299 |
| Astral Voice | 481 | Monument of the Star | 300 |
| Branch & Blade Song | 482 | Bloodwing Nocturne | 301 |

## Maintenance

- The full KB is the single source of truth; this index contains no build data of its own, only pointers and the answer workflow.
- After any KB edit, regenerate this index's line ranges from the KB headings (agents = `####` headings, sets = §3.5 table rows) and bump the version line above.
- When a new game version drops, follow the update procedure in the KB front matter, then regenerate this index.



# Part 3 — Knowledge Base

# Zenless Zone Zero — Drive Discs & Character Graduation Knowledge Base

**Game version:** 3.4 "The Finality of the Day" (live 2026-12-02 → 2027-01-13 06:00 UTC+8)
**Data date:** 2026-12-03 (Asia/Taipei; merge revision) · **Live roster:** 64 Agents (50 S / 13 A / 1 I-Rank) · **Live S-Rank Drive Disc sets:** 32
**Merge note (2026-12-03):** this revision merges content from a second AI-built knowledge base (preskills.md) after a three-way audit; the adjudication lists are kept with the research records (`merge-audit-A-systems.md`, `merge-audit-B-agents.md`). Adopted items were verified against primary sources before entry; the second file's beta and Lv.1 values were rejected (see §8.4).
**Purpose:** An offline knowledge base. Any AI agent with only this file should be able to answer ZZZ Drive Disc and character graduation ("max-out") questions without web access.

**How to update this file:** When a new version drops, (1) re-ground the roster from official notices, (2) add new Agents/sets with the uniform §5 schema, (3) re-check every "settled" threshold whose kit changed, (4) move superseded builds to the conflict register (§8.4) instead of deleting them, (5) refresh the source ledger counts. Never edit a number without a source.

## How an AI should answer with this file

1. **"I just pulled X, how do I max her out?"** → Open X's entry in §5. Answer in this order: role in one line → Discs (4+2, mains) → W-Engine → investment order (level/promotion → Core → skills → W-Engine → Discs, §2) → graduation targets → team suggestions → common mistakes. State which tier the plan reaches (Usable / Graduated / Perfect, §4.7).
2. **Disc questions** → §3 for system rules, the Agent entry for mains/subs. Never recommend a 4-piece set without its uptime condition (e.g., King of the Summit needs equipper CRIT Rate ≥50% for its full buff).
3. **UNKNOWN means UNKNOWN.** If this file marks a value UNKNOWN, say it is not verified; do not estimate, interpolate, or fill from memory. Values marked **[inference]** are arithmetic derivations — present them as derived, with the cap logic, never as sourced facts. Values marked **[single-source]** or **[contested]** must be presented with that caveat.
4. **Language:** Respond in the language the user writes in — Chinese question, Chinese answer; English question, English answer. Convert Agent names, set names, and terms between English and Traditional Chinese with the §9 lookup table (EN→zh-TW and reverse). On first use, give the other language's term in parentheses. Terms marked UNVERIFIED in §9 must not be presented as official translations — keep the English term and note the translation is unverified.
5. **Live vs upcoming:** Only the 64 Agents in §1.2 are live. Appendix Agents (§1.3) have no graduation guidance; say they are not yet playable and give the known release date if listed.
6. **Conflicts:** Where §5 or §8.4 records two sourced positions, present both with their conditions. Do not silently pick one.

**Evidence rules used to build this file:** every number carries a source in §8; key claims were cross-checked against ≥2 independent evidence lines (Prydwen-importing sites count as one line: LvlUrArti ShiyuStats → Prydwen → importers). Beta values are excluded — the tell: Monument of the Star 4pc at 16% DEF-ignore is beta; the release value is 20%.

---

## 1. Version & Roster

### 1.1 Live version

- **3.4 "The Finality of the Day"**, live 2026-12-02 (maintenance 06:00 UTC+8, ~5h), ends 2027-01-13 06:00 UTC+8; compensation 300+300 Polychrome. Official: HoYoverse news 2026-11-20; Steam announcement mirror.
- Banners: Sunbringer + Robin 2026-12-02 → 2027-01-12 14:59 server time (live). Kafka 2027-01-01 → 01-21 (upcoming); Alice rerun 2027-01-01 → 01-12. Note: banner end (Jan 12 14:59) precedes version end (Jan 13 06:00 UTC+8) — the official notice governs.
- Version history: 3.0 2026-06-17 · 3.1 2026-07-29 · 3.2 2026-09-09 · 3.3 2026-10-21 · 3.4 2026-12-02.
- Roster reconciliation: 61 playable on 2026-10-30 (47S/13A/1I) → 62 on 2026-11-11 (Severian) → **64 on 2026-12-02** (Sunbringer + Robin). "65" counts upcoming Kafka; "66" adds 3.5-beta Cecilia or Prydwen's placeholder "The Storyteller 3.x" (a story narrator, not playable in 3.4; playability UNKNOWN). Do not double-count.
- Taxonomy: **11 Attributes** = 7 regular (Physical, Fire, Ice, Electric, Ether, Wind, Lumiflux) + 4 special sub-Attributes (Honed Edge→Physical, Genesis Flare→Fire, Frost→Ice, Auric Ink→Ether). Specials take base-attribute DMG bonuses/RES and count as base for Additional Abilities, but have separate Anomaly gauges (can Disorder with their base). **7 Specialties:** Attack, Stun, Anomaly, Support, Defense, Rupture (2.0), Armorer (3.2). Attack Types: Slash / Strike / Pierce. Pyrois is the only I-Rank (Ether Attack, Phaethon, 3.0 story unlock; only 4 Mindscapes obtainable in 3.4). Soldier 0 - Anby and Starlight - Billy Kid count separately from Anby/Billy. Orphie & Magus count once.

### 1.2 Live roster (64)

| Agent | Rarity | Attribute | Specialty | Faction | Release |
|---|---|---|---|---|---|
| Alexandrina "Rina" Sebastiane | S | Electric | Support | Victoria Housekeeping | 1.0 |
| Anby Demara | A | Electric | Stun | Cunning Hares | 1.0 |
| Anton Ivanov | A | Electric | Attack | Belobog Heavy Industries | 1.0 |
| Ben Bigger | A | Fire | Defense | Belobog Heavy Industries | 1.0 |
| Billy Kid | A | Physical | Attack | Cunning Hares | 1.0 |
| Corin Wickes | A | Physical | Attack | Victoria Housekeeping | 1.0 |
| Ellen Joe | S | Ice | Attack | Victoria Housekeeping | 1.0 |
| Grace Howard | S | Electric | Anomaly | Belobog Heavy Industries | 1.0 |
| Koleda Belobog | S | Fire | Stun | Belobog Heavy Industries | 1.0 |
| Luciana "Lucy" de Montefio | A | Fire | Support | Sons of Calydon | 1.0 |
| Nekomiya "Nekomata" Mana | S | Physical | Attack | Cunning Hares | 1.0 |
| Nicole Demara | A | Ether | Support | Cunning Hares | 1.0 |
| Piper Wheel | A | Physical | Anomaly | Sons of Calydon | 1.0 |
| Soldier 11 | S | Fire | Attack | Obol Squad | 1.0 |
| Soukaku | A | Ice | Support | Section 6 | 1.0 |
| Von Lycaon | S | Ice | Stun | Victoria Housekeeping | 1.0 |
| Zhu Yuan | S | Ether | Attack | CISRT | 1.0 |
| Qingyi | S | Electric | Stun | CISRT | 1.1 |
| Jane Doe | S | Physical | Anomaly | CISRT | 1.1 |
| Seth Lowell | A | Electric | Defense | CISRT | 1.1 |
| Caesar King | S | Physical | Defense | Sons of Calydon | 1.2 |
| Burnice White | S | Fire | Anomaly | Sons of Calydon | 1.2 |
| Tsukishiro Yanagi | S | Electric | Anomaly | Section 6 | 1.3 |
| Lighter | S | Fire | Stun | Sons of Calydon | 1.3 |
| Asaba Harumasa | S | Electric | Attack | Section 6 | 1.4 |
| Hoshimi Miyabi | S | Frost | Anomaly | Section 6 | 1.4 |
| Astra Yao | S | Ether | Support | Stars of Lyra | 1.5 |
| Evelyn Chevalier | S | Fire | Attack | Stars of Lyra | 1.5 |
| Pulchra Fellini | A | Physical | Stun | Sons of Calydon | 1.6 |
| Soldier 0 - Anby | S | Electric | Attack | Silver Squad | 1.6 |
| Trigger | S | Electric | Stun | Obol Squad | 1.6 |
| Vivian Banshee | S | Ether | Anomaly | Mockingbird | 1.7 |
| Hugo Vlad | S | Ice | Attack | Mockingbird | 1.7 |
| Pan Yinhu | A | Physical | Defense | Yunkui Summit | 2.0 |
| Yixuan | S | Auric Ink | Rupture | Yunkui Summit | 2.0 |
| Ju Fufu | S | Fire | Stun | Yunkui Summit | 2.0 |
| Ukinami Yuzuha | S | Physical | Support | Spook Shack | 2.1 |
| Alice Thymefield | S | Physical | Anomaly | Spook Shack | 2.1 |
| Seed | S | Electric | Attack | Obol Squad | 2.2 |
| Orphie Magnusson & Magus | S | Fire | Attack | Obol Squad | 2.2 |
| Komano Manato | A | Fire | Rupture | Spook Shack | 2.3 |
| Lucia Elowen | S | Ether | Support | Spook Shack | 2.3 |
| Yidhari Murphy | S | Ice | Rupture | Spook Shack | 2.3 |
| Dialyn | S | Physical | Stun | Krampus Compliance Authority | 2.4 |
| Banyue | S | Fire | Rupture | Krampus Compliance Authority | 2.4 |
| Ye Shunguang | S | Honed Edge | Attack | Yunkui Summit | 2.5 |
| Zhao | S | Ice | Defense | Krampus Compliance Authority | 2.5 |
| Sunna | S | Physical | Support | Angels of Delusion | 2.6 |
| Aria | S | Ether | Anomaly | Angels of Delusion | 2.6 |
| Nangong Yu | S | Ether | Stun | Angels of Delusion | 2.7 |
| Cissia | S | Electric | Attack | Metropolitan Order Division | 2.7 |
| Promeia | S | Ice | Anomaly | Krampus Compliance Authority | 2.8 |
| Starlight - Billy Kid | S | Physical | Rupture | Cunning Hares | 2.8 |
| Pyrois | I | Ether | Attack | Phaethon | 3.0 |
| Velina | S | Wind | Anomaly | External Strategy Dept. | 3.0 |
| Norma Hollowell | S | Fire | Stun | External Strategy Dept. | 3.0 |
| Remielle Dan | S | Lumiflux | Anomaly | Covenant of Dayat | 3.1 |
| Sigrid de l'Azur | S | Ice | Attack | Airspace Patrol | 3.1 |
| Claret Flint | S | Electric | Armorer | Flint Workshop | 3.2 |
| Roxy Ifrita Pryce | S | Wind | Stun | Flint Workshop | 3.2 |
| Phoenix Reffaella | S | Fire | Anomaly | Krampus Compliance Authority | 3.3 |
| Severian Lowell | S | Wind | Attack | Metropolitan Order Division | 3.3 |
| Robin | S | Ether | Defense | Unknown Realm | 3.4 (free) |
| Sunbringer | S | Genesis Flare | Armorer | Roscaelifer | 3.4 |

### 1.3 Appendix — announced/upcoming (NOT live; no graduation guidance)

- **Kafka** (S Electric Anomaly, Unknown Realm) — 2027-01-01. Signature W-Engine Requiem Araneae via the Filmgoer Thank-You Gift pool (official text). A second AI's preliminary build for Kafka exists, but its mechanic numbers are beta leaks (e.g., Polarity 90% was already replaced in the 3.4.4 beta) — not adopted as graduation guidance; she is not playable in 3.4.
- **Cecilia Lorei** (S Wind Support, Angels of Delusion) — expected 3.5 first half; date unconfirmed (2027-01-13 vs 01-22 reports conflict).
- **Hugie Hermond** (S Ice Rupture, Ridu Times) — expected 3.5 second half, unconfirmed.
- **The Storyteller** — Season 3 story narrator; debuts in the 3.4 main story; not a banner Agent. Playability UNKNOWN.

### 1.4 Signal Search (gacha) — rates & guarantees

One search = 160 Polychrome or 1 tape (Encrypted Master Tape for limited channels, Master Tape for Stable, Boopon for Bangboo). Pity counters are per channel family (Exclusive Agents share one counter across concurrent boards; W-Engines share theirs; Stable and Bangboo count separately) and carry over between banners of the same family. Rates below are the official in-game Details values (ledger row 23).

- **Exclusive Channel (limited Agents):** S-Rank base 0.6% (consolidated 1.6% with guarantee); an S-Rank is guaranteed within **90 searches** (hard pity). Each S-Rank has a **50%** chance to be the featured Agent; after a miss, the next S-Rank is guaranteed featured. Worst case for a featured Agent: 180 searches = 28,800 Polychrome. S-Rank Signal Customization (3.x) lets the player pre-select 6 of the 9 off-banner S Agents that a lost 50/50 can produce.
- **W-Engine Channel:** S-Rank base 1.0% (consolidated 2.0%); guaranteed within **80 searches**; **75%** featured chance, miss → next S-Rank guaranteed featured. Worst case: 160 searches = 25,600 Polychrome.
- **A-Rank floor:** at least one A-Rank or above every 10 searches on Agent/W-Engine channels; the A counter is independent and pulling an A does not reset the S counter.
- **Stable Channel （常駐）:** same 0.6%/90 math, no featured rule; after the beginner phase the S pool mixes Agents and W-Engines. At **300 searches** a one-time selector grants one standard S Agent. Beginner rules: the first five 10-searches cost 8 Master Tapes each; the first S-Rank is an Agent and is guaranteed within the first 50 searches.
- **Bangboo Channel:** S-Rank base 1.0%, guaranteed within 80 searches, always the selected S Bangboo; Boopons only (no Polychrome conversion).
- **Rescreening / Reverberation （獨家重映／音擎迴響， 2.5+):** rerun channels where the player picks one of three past featured S Agents/W-Engines; the first S-Rank of the period is guaranteed to be the pick, and the first 10-search costs 8 tapes. Own pity family; the regular 90/80 hard pity carries to the next period.
- **Soft pity:** community-tracked rate ramp starting around search 75 (Agents) / 64–65 (W-Engines, Bangboo) — **not an official published rate**; plan budgets on hard pity. CJK terms for this system （小保底／大保底／歪／墊池子／不歪池） are in §9.6.

---

## 2. Progression Systems (what "max-out" costs)

### 2.1 Agent level & promotion

| Band | Promotion | Chips (class chip) | Dennies |
|---|---|---|---|
| 10→20 | C | 4 | 24,000 |
| 20→30 | C | 12 | 56,000 |
| 30→40 | B | 20 | 120,000 |
| 40→50 | B | 10 | 200,000 |
| 50→60 | A | 8 | 400,000 |

Promotion chip types by Specialty (3 per specialty: class chip, chip set, core). Verified against Fandom Playable Agents (crawled 2026-12-02). Total promotion Dennies to Lv.60: **800,000**.

### 2.2 Skills & Core Skill

- Six skill categories: Basic, Dodge, Assist, Special, Chain, Core. Max levels: **Core F** (Lv.7 = base + A–F six enhancements; all "Core F" values in §5 are Lv.7 unless labeled Lv.1) and **Lv.12** for other skills.
- Core A→F total: **405,000 Dennies** (10+20+30+45+60+120+120k) + HDD ×60 (Expert Challenge) + weekly materials ×9 (Notorious Hunt, 3/week). Game8's "400,000" is an arithmetic error — do not use.
- Each skill 1→12: Basic Chip ×5, Advanced ×15, Specialized ×50, Hamster Cage Pass ×1, **500,000 Dennies** (all five skills = 2,500,000). Level gates: 2@15, 4@25, 6@35, 8@45, 10@55, 12@60. Chips by attribute (Physical/Burn/Freeze/Ether/Shock/Windbite/Lumiflux); special-attribute Agents use base-attribute chips. Hamster Cage Passes are scarce (City Fund Lv.35, events, Hollow Zero) and every skill taken to 12 consumes one — spend them on the Agent's priority 1–2 skills first (§5), not evenly.
- Universal priority: **Core first** (Core-gated mechanics and thresholds unlock here), then the Agent's damage/utility skills per §5, then Chain/Assist, Dodge last (usually 1–3).
- Specialties: Defense/Rupture/Armorer Agents run **Assist Lv.12** as a working skill (Assist Follow-Up is their engine), not a dump.

### 2.3 W-Engines

- Max Lv.60. Refinements R1–R5 (duplicates); R5 effect ≈ ×1.6 of R1 on most engines [general pattern; per-engine values in §5 where settled].
- Every live Agent (64/64, including all 13 A-Ranks) has a signature W-Engine. Signatures are best-in-slot for their Agent in nearly all cases; §5 lists the best non-signature and F2P/craftable picks.
- W-Engine Lv.60 (S-Rank): components ×4/×32/×30 + **400,000 Dennies**. Passives apply only when the W-Engine's Specialty matches the Agent's. Craftable at the Gadget Store; City Fund Growth Plan is a source.

### 2.4 Potential Vision (Agent enhancements)

- Currency: **Daily Performance**, exchanged in the Potential Archive (Scott Outpost) for Agent-specific **Potential Silhouettes**; 1 Silhouette = 1 level, **6 levels per Agent, 1,000 Daily Performance per level → 6,000 total**.
- Daily Performance sources: Ridu Weekly; Outpost Logistics (100 per 200 Z-Merits, max 1,000/month); Association Supplies (100 per 200 Investigation Merits, max 1,000/month); Potential Hypothesis trial stages.
- Unlocks: Agent must be owned; Potential Archive via Scott Outpost (Chapter 1 Intermission, after Cat's Lost and Found); trials need Ridu Weekly. Ellen/Soldier 0 - Anby owners got Lv.1 auto-unlocked in 2.5.
- **13 Agents have Potential Vision in 3.4:** Ellen, Soldier 0 - Anby, Burnice, Grace, Soldier 11 (2.5); Harumasa, Lycaon (2.6); Jane, Nekomata, Rina (3.1); Koleda (3.2); **Vivian, Ju Fufu (3.4)**. "11 Agents" is the pre-3.4 count. The Vivian/Ju Fufu enhancement was announced in the 3.4 Special Program (three independent livestream reports); the official 3.4 update announcement itself does not mention it — effect values for these two are UNKNOWN until official/post-launch text is captured; do not use circulating beta numbers.
- Priority: Potential Vision is a post-graduation investment. Fund it only after the Agent's Core, skills, W-Engine and a Graduated disc set are done (§4.7).

### 2.5 Investment order for a new pull (universal)

1. **Level to 60 + promotions** (800,000 Dennies total) — unlocks everything else.
2. **Core to F** (405,000 Dennies) — most thresholds and mechanics live here.
3. **Key skills to 12** per §5 priority (Special/Basic/Chain/Assist as listed; Dodge stays low; Hamster Cage Passes go to the priority 1–2 skills first — §2.2).
4. **W-Engine to 60** (signature if owned; otherwise best craftable/standard pick from §5).
5. **Discs: correct 4+2 with correct mains at Lv.15** → Usable. Then farm sub-stats to the §5 targets → Graduated.
6. **Potential Vision** (if the Agent has it) and Mindscape chasing — last, and only for mains.

Battery planning: Battery storage caps at **240** (a storage cap, not a daily cap), regenerating 1 per 6 minutes; Reserve Battery caps at 2,400, +1 per 18 minutes. Ether Batteries run Auto Combat sweeps — Area Patrol accepts up to 4 per sweep (Combat Simulation up to 10). Spend order: promotion/skill materials (Expert Challenge) and W-Engine chips before disc farming; discs are the long tail and the only part that is pure RNG. A full S-disc set to Lv.15 costs 288,000 EXP + 432,000 Dennies (§3.3) — budget accordingly before starting a new Agent's disc farm.

---

## 3. Drive Disc System

### 3.1 Partitions & main stats

Six partitions. P1–P3 mains are fixed flats; P4–P6 are the build-defining rolls.

| Partition | Main-stat pool |
|---|---|
| P1 | Flat HP (fixed) |
| P2 | Flat ATK (fixed) |
| P3 | Flat DEF (fixed) |
| P4 | HP% / ATK% / DEF% / CRIT Rate% / CRIT DMG% / Anomaly Proficiency (flat) |
| P5 | HP% / ATK% / DEF% / PEN Ratio% / Attribute DMG Bonus% |
| P6 | HP% / ATK% / DEF% / Anomaly Mastery% / Impact% / Energy Regen% |

- P5 Attribute DMG Bonus options (10 total P5 mains = 4 generic + 6 attributes): Physical, Fire, Ice, Electric, Ether, Wind. **Special-attribute P5 mapping:** Frost → Ice DMG% · Auric Ink → Ether DMG% · Honed Edge → Physical DMG% · Genesis Flare → Fire DMG%. **Lumiflux has no P5 of its own** (settled: Fandom pool table + pity.gg enumeration + Mobalytics explicit statement): Attribute Flux inherits the attribute of the next Agent to take the field, so Remielle uses ATK% on P5. Sunbringer (Genesis Flare) uses Fire DMG%.
- Starting sub-stats: **S-Rank discs start with 3–4 sub-stats** (A: 2–3, B: 1–2), drawn from HP, ATK, DEF, HP%, ATK%, DEF%, CRIT Rate, CRIT DMG, Anomaly Proficiency, PEN (flat). A 3-sub S disc unlocks its 4th sub-stat at +3 and then has 4 upgrades left; a 4-sub S disc gets all 5 upgrades (§3.3). Anomaly Mastery, Impact and Energy Regen never appear as sub-stats.
- **Main/sub non-duplication:** the same stat cannot appear as both main and sub-stat on one disc. Flat and percentage forms are different stats (flat HP ≠ HP%; flat PEN ≠ PEN Ratio%) and may coexist.

### 3.2 Main-stat values (Lv.1 → max)

| Main stat | S (Lv.15) | A (Lv.12) | B (Lv.9) |
|---|---|---|---|
| HP (P1) | 550 → 2,200 | 374 → 1,496 | 183 → UNKNOWN |
| ATK (P2) | 79 → 316 | 53 → 212 | 26 → UNKNOWN |
| DEF (P3) | 46 → 184 | 31 → 124 | 15 → UNKNOWN |
| HP% | 7.5 → 30.0% | 5.0 → 20.0% | 2.5 → UNKNOWN |
| ATK% | 7.5 → 30.0% | 5.0 → 20.0% | 2.5 → UNKNOWN |
| DEF% | 12.0 → 48.0% | 8.0 → 32.0% | 4.0 → UNKNOWN |
| CRIT Rate% | 6.0 → 24.0% | 4.0 → 16.0% | 2.0 → UNKNOWN |
| CRIT DMG% | 12.0 → 48.0% | 8.0 → 32.0% | 4.0 → 16.0% [single-source] |
| Anomaly Proficiency | 23 → 92 | 15 → 60 | 8 → UNKNOWN |
| PEN Ratio% | 6.0 → 24.0% | 4.0 → 16.0% | 2.0 → UNKNOWN |
| Attribute DMG% | 7.5 → 30.0% | 5.0 → 20.0% | 2.5 → UNKNOWN |
| Anomaly Mastery% | 7.5 → 30.0% | 5.0 → 20.0% | 2.5 → UNKNOWN |
| Impact% | 4.5 → 18.0% | 3.0 → 12.0% | 1.5 → UNKNOWN |
| Energy Regen% | 15.0 → 60.0% | 10.0 → 40.0% | 5.0 → UNKNOWN |

B-Rank maxima are UNKNOWN (Fandom marks them unverified; only CRIT DMG 16% is stated anywhere). A and S maxima are exactly 4× their minima, but that pattern is **not** entered as B data — verify in-game on a Lv.9 B disc before using any B maximum.

### 3.3 Sub-stat rolls & enhancement costs

Per-roll sub-stat values (S / A / B): HP 112/75/39 · ATK 19/13/7 · DEF 15/10/5 · HP% 3.0/2.0/1.0% · ATK% 3.0/2.0/1.0% · DEF% 4.8/3.2/1.6% · CRIT Rate 2.4/1.6/0.8% · CRIT DMG 4.8/3.2/1.6% · Anomaly Proficiency 9/6/3 · PEN 9/6/3. Values are fixed per roll (no high/low rolls). A single S sub-stat caps at **6× its per-roll value**: HP 672 · ATK 114 · DEF 90 · HP% 18% · ATK% 18% · DEF% 28.8% · CRIT Rate 14.4% · CRIT DMG 28.8% · Anomaly Proficiency 54 · PEN 54.

Enhancement: +1 sub-stat upgrade every 3 levels (Lv.3/6/9/12/15 → 5 upgrades on S). Maxing one disc: **S 48,000 EXP / 72,000 Dennies · A 24,000 / 36,000 · B 8,000 / 12,000**. Full 6×S set: **288,000 EXP / 432,000 Dennies**. Plating Agents (disc EXP materials): 100 / 500 / 2,000 EXP tiers.

Roll-count arithmetic (S disc): a 4-sub start gets 5 upgrades = **9 rolls** total; a 3-sub start unlocks the 4th sub at +3, then 4 upgrades = **8 rolls** total. A "useful roll" = a roll landing on a sub-stat the Agent wants. Graduated sets typically carry 6–8 useful rolls per disc on the 4pc pieces; Perfect (§4.7) means ≥8 with no dead rolls on P4–P6.

### 3.4 Acquisition

**Area Patrol** (renamed from Routine Cleanup in 2.4) — 16 stages; each drops 2 sets. Unlock: Inter-Knot Lv.26 and completion of Chapter 2 "Trace the Source" (追本溯源）, then speak to Roland at Scott Outpost. One run costs 60 Battery; Auto Combat sweeps spend Ether Batteries instead (up to 4 per sweep, §2.5). Weekly disc cap 400. Stage rewards by stage level:

| Stage Lv. | S discs | A discs | Dennies | Inter-Knot gate |
|---|---|---|---|---|
| 30 | 0 | 2–3 | 3,000 | — |
| 40 | 1–2 | 3 | 3,375 | 35 |
| 50 | 2 | 4 | 3,750 | 45 |
| 60 | 2–3 | 5 | 4,125 | 50 |

| # | Sets | Added |
|---|---|---|
| 1 | Swing Jazz, Chaotic Metal | 1.0 |
| 2 | Hormone Punk, Fanged Metal | 1.0 |
| 3 | Shockstar Disco, Thunder Metal | 1.0 |
| 4 | Woodpecker Electro, Soul Rock | 1.0 |
| 5 | Puffer Electro, Inferno Metal | 1.0 |
| 6 | Polar Metal, Freedom Blues | 1.0 |
| 7 | Chaos Jazz, Proto Punk | 1.2 |
| 8 | Branch & Blade Song, Astral Voice | 1.4 |
| 9 | Shadow Harmony, Phaethon's Melody | 1.6 |
| 10 | King of the Summit, Yunkui Tales | 2.0 |
| 11 | Dawn's Bloom, Moonlight Lullaby | 2.2 |
| 12 | White Water Ballad, Shining Aria | 2.5 |
| 13 | Notes From the Chained, Bunny in Wonderland | 2.7 |
| 14 | The Sky Ablaze, Wuthering Salon | 3.0 |
| 15 | Feathered Fate, Thorned Rose | 3.1 |
| 16 | Monument of the Star, Bloodwing Nocturne | 3.4 |

Stage 16 is officially named "Attendant and Bodyguard" (Steam 3.4 announcement); the ordinal 16 is derived (15 pre-3.4 stages + 1). No new sets were added in 3.2/3.3. The 14-stage 3.3 count is rejected (omits the 3.1 stage). Victoria Housekeeping Coupons were removed in 2.5 (Auto Combat switched to Ether Batteries; coupons converted 1:1) — any guide listing them as a current Area Patrol support item is outdated.

**Bardic Needle (Tuning):** spend Master Copies to craft discs of a chosen set+partition. Store levels: Track Settings makes the chosen set 100% at every tier; **store Lv.2** (Inter-Knot 35) unlocks partition selection (extra Master Copy cost UNKNOWN); **store Lv.3** (Inter-Knot 40) unlocks main-stat targeting, which consumes a **Tuning Calibrator** (1 per use). **Resonating Core** (1 per selected sub-stat, up to 2; sub-stat targeting added in 2.5) selects sub-stats. Tier odds: Basic (5 Audio Booster) — A-Rank base 11%, total 25%, A guaranteed every 5 Tunings · Intermediate (5 Noise Reduction) — A/S at equal probability, S guaranteed · Advanced (3 Hi-Fi) — S 100%. Master Copy crafting: **3 lower → 1 higher** at each tier (9 Audio Booster → 1 Hi-Fi cross-tier; reverse 1→3). Master Copy craft Dennies fee: UNKNOWN.

**Tuning Calibrator sources (settled):** Logistics Shop — Association Supplies 2,000 Investigation Merits (stock 1, monthly); Outpost Logistics 2,000 Z-Merits (stock 1, monthly, added 2.5) [price single-source]. City Fund Basic Plan Lv.50 ×1/season (free track). One-time: Withered Domain License Lv.45; Lost Void License Lv.45; Lost Void Ether Activity first clears (Battlefront Purge V EA9, VI EA12, Task Force EA15; Withering Garden EA11 [single-source]). Seasonal/events rotate (e.g., Endless Tower Floor 15). 3.4 limited: Filmgoer Thank-You Gift 1,000 stubs ×1; Drive Tuning Supply bundle ×1 (price UNKNOWN).

**Resonating Core sources (settled):** City Fund Growth Plan Lv.50 ×1/season; Premium +1 instantly (total 2). Collectible Exchange: 1 Special Invitation Letter (from an S-Agent copy beyond max Mindscape, 8th copy onward) → 1 Core. Crafting: 100,000 Dennies + 2 Tuning Calibrators → 1 Core [single-source: Game8]. 3.4 limited: Filmgoer 4,000 stubs ×2; Drive Tuning Supply ×1. No Logistics Shop Core listing exists.

**Dismantling:** discs cannot be fed directly as enhancement EXP — enhancement consumes Plating Agents + Dennies only, and recycling goes through dismantling. Dismantling returns rarity-matched Master Copies (B→Audio Booster, A→Noise Reduction, S→Hi-Fi) plus Plating Agents; leveling-material return is **partial** (stepped by disc level). All refund percentages are UNKNOWN — no authoritative source states one (the circulating "80%" figure traces to a single hedged forum post; see §8.4). Check the in-game dismantle preview for exact returns. Quality-of-life: **Auto-Dismantle** (2.5) auto-dismantles A/B-Rank discs; **Drive Disc Smart Discard** (3.0) batch-processes unwanted discs.

**Calibration priority:** Calibrators/Cores are the scarcest disc resources. Spend them only on (1) P4/P5/P6 mains that gate a threshold (e.g., Miyabi P4 CRIT Rate, Alice P6 Anomaly Mastery), (2) Graduated-set completion. Never on P1–P3 (fixed mains) or transitional sets.

---

### 3.5 Set catalog (32 live S-Rank sets)

"39 named sets" counts A/B-capped sets too — do not conflate. Effects below are release values (beta tells excluded).

| Set | 2pc | 4pc | Farm | Serves / notes |
|---|---|---|---|---|
| Swing Jazz | Energy Regen +20% | Chain/Ult triggers squad DMG +15% 12s | AP1 | Support default; ER 2pc for ER-hungry builds |
| Chaotic Metal | Ether DMG +10% | CRIT DMG +20%; Corruption additional DMG → +5.5% (stacks 6×, 8s) | AP1 | Ether Anomaly; Zhu Yuan (contested, §5) |
| Hormone Punk | ATK +10% | Entering combat/switch-in: ATK +25% 10s | AP2 | Burst Attack (Hugo; Evelyn contested — §5); universal ATK 2pc |
| Soul Rock | DEF +16% | Take hit + lose HP → DMG taken −40% 2.5s (15s ICD) | AP4 | Defensive filler; rarely best |
| Puffer Electro | PEN Ratio +8% | Ult DMG +20%; Ult raises ATK +15% 12s | AP5 | Ult-centric Attack; universal PEN 2pc |
| Shockstar Disco | Impact +6% | Basic/Dash Attack/Dodge Counter Daze +20% | AP3 | Pure-Daze Stun (Basic-driven stunners) |
| Fanged Metal | Physical DMG +10% | Squad Assault → +35% DMG to target 12s | AP2 | Physical Attack/Anomaly |
| Thunder Metal | Electric DMG +10% | Shocked enemy: ATK +28% | AP3 | Electric (Grace, Harumasa, Cissia; Anton legacy alt — §5) |
| Woodpecker Electro | CRIT Rate +8% | Crit with Basic/Dodge Counter/EX → ATK +9% 6s (per skill type) | AP4 | Crit Attack default; CR 2pc |
| Freedom Blues | Anomaly Proficiency +30 | EX hit → target Buildup RES to equipper's Attribute −20% 8s (no same-attribute stack) | AP6 | Anomaly support/debuffer (Phoenix alt); AP 2pc |
| Inferno Metal | Fire DMG +10% | Hitting a Burning enemy: CRIT Rate +28% 8s | AP5 | Fire Attack (Burning uptime required) |
| Chaos Jazz | Anomaly Proficiency +30 | Fire/Electric DMG +15%; off-field EX/Assist DMG +20% (5s switch-in bonus, 7.5s ICD) | AP7 | Off-field Anomaly (Burnice, Vivian alt) |
| Polar Metal | Ice DMG +10% | Basic/Dash Attack DMG +20% (all-attribute, not Ice-only); Shatter/Freeze: Ice DMG +20% more 12s | AP6 | Ice Attack (Ellen Game8 line; Hugo 2pc) |
| Proto Punk | Shield +15% | Defensive/Evasive Assist → squad DMG +15% 10s (no stack) | AP7 | Shield Defense/Support (Caesar, Seth) |
| Astral Voice | ATK +10% | Quick Assist: the Agent entering via Quick Assist deals +8% DMG per Astral stack (stacks 3×, 15s; squad-unique — multiple Astral sets do not stack) | AP8 | Quick-Assist Support (Astra, Lucy, Pan; Caesar conditional; Orphie/Cissia unverified alts) |
| Branch & Blade Song | CRIT DMG +16% | Anomaly Mastery ≥115: CRIT DMG +30%; Freeze/Shatter → CRIT Rate +12% 15s | AP8 | Miyabi (AM 115 breakpoint); CD 2pc |
| King of the Summit | Daze +6% | Stun EX/Chain: squad CRIT DMG +15% 15s; equipper CRIT Rate ≥50% → extra +15% (no stack) | AP10 | Buffer Stun default (CR ≥50% for full value); not universal BiS — Basic-driven stunners prefer Shockstar (§5.2 rule) |
| Shadow Harmony | Aftershock + Dash DMG +15% | Matching-attribute Aftershock/Dash hit: ATK +4%, CRIT Rate +4% (stacks 3×, 15s; max 1 stack per skill use) | AP9 | Aftershock (Soldier 0 - Anby; Trigger/Harumasa alts) |
| Moonlight Lullaby | Energy Regen +20% | Support EX/Ult → squad DMG +18% 25s (no stack) | AP11 | Energy/buff Support (Rina, Sunna, Soukaku, Yuzuha, Lucia; Nicole/Lucy contested — §5) |
| Phaethon's Melody | Anomaly Mastery +8% | Any EX → AP +45 8s; EX user ≠ equipper → Ether DMG +25% | AP9 | Ether Anomaly (Vivian, Aria); Stun hybrid (Nangong Yu) |
| Yunkui Tales | HP +10% | EX/Chain/Ult → CRIT Rate +4% (stacks 3×, 15s); 3 stacks → Sheer DMG +10% | AP10 | Rupture (Sheer) default; HP 2pc |
| Dawn's Bloom | Basic Attack DMG +15% | Basic Attack DMG +20%; Attack EX/Ult → Basic DMG +20% 25s | AP11 | Basic-centric Attack (Soldier 11, Seed, Sigrid, Severian, Cissia, Anton, Billy; Zhu Yuan contested) |
| Bunny in Wonderland | HP +10% | Defense EX or Defensive/Evasive Assist → squad DMG +6% (stacks 3×, 25s, decaying) | AP13 | HP Defense (Zhao, Robin official); Seth conditional alt (§5) |
| Notes From the Chained | Ice DMG +10% | Abloom → AP +48 30s; Freeze → All-Attribute Anomaly + Disorder DMG +16% 30s | AP13 | Ice Anomaly (Promeia) |
| White Water Ballad | Physical DMG +10% | In Ether Veil: CRIT Rate +10% (persists 15s after); Attack activating/extending Veil → CRIT Rate +10%, ATK +10% 30s | AP12 | Ether Veil Attack (Ye Shunguang) |
| Shining Aria | Ether DMG +10% | Basic hit → AP +36 8s; enemy Stunned → DMG +25% 18s | AP12 | Ether Anomaly (Aria; Vivian alt) |
| Thorned Rose | DEF +16% | DMG +15%; initial DEF ≥1,000/1,800 → CRIT Rate +8%/+16% | AP15 | Armorer (Claret; Sunbringer alt route) |
| The Sky Ablaze | Ether DMG +10% | Ether equipper: CRIT DMG +30%; EX/Ult → ATK +10% 30s | AP14 | Ether Attack (Pyrois; Zhu Yuan alt) |
| Feathered Fate | Anomaly Proficiency +30 | Enter/switch-in: AP +50; Lumiflux → Attribute Anomaly DMG +15% 15s (persists off-field) | AP15 | Lumiflux Anomaly (Remielle); Yanagi/Phoenix alts only (Prydwen line; +15% is Lumiflux-only) |
| Wuthering Salon | Wind DMG +10% | EX → AP +25 (stacks 2×, 40s); Windswept → DMG +18% 40s | AP14 | Wind Anomaly (Velina) |
| Monument of the Star | DEF +16% | CRIT Rate +12%; Fire Sharp DMG ignores 20% enemy DEF | AP16 | Armorer endgame (Sunbringer; Claret CR-value alt only — Fire DEF-ignore does not apply to Electric Sharp) |
| Bloodwing Nocturne | Energy Regen +20% | CRIT DMG +30%, Daze +5%; Stun EX/Chain at CRIT Rate ≥50% → squad Sharp DMG +8% 25s (unique) | AP16 | Stun buffer for Armorer teams (new 3.4) |

Notes: (1) Set effects are verbatim substance from Fandom Drive Disc overview (read 2026-12-03, page crawled 2026-12-02, Monument at release 20%); zh-TW set names 32/32 from Fandom Other Languages (§9). (2) Bloodwing Nocturne is new in 3.4 — a Stun set whose 4pc grants squad Sharp DMG +8% at equipper CR ≥50%; per-Agent rankings are still settling, so §5 lists it only as an Armorer-team alternative. (3) Removed beta sets (Assassin's Ballad, Doom Grindcore, Ecstatic Punk, Mammoth Electro, Monsoon Funk, Noisy Pop, Twisted Grindcore, Unicorn Electro, Vagabond Folk) are not live — never recommend them. A/B-capped sets are transitional only; do not graduate on them.

### 3.6 Combination logic

- **4+2 is the default.** The 4pc carries the build identity; the 2pc patches the scarcest stat (CRIT Rate: Woodpecker; ATK: Hormone/Astral; PEN: Puffer; ER: Swing/Moonlight; AP: Freedom/Chaos; HP: Bunny/Yunkui; DEF: Thorned/Soul).
- **32% PEN (CJK community term: 32穿）:** Puffer Electro 2pc (PEN Ratio +8%) + P5 PEN Ratio main (+24%) = **32% PEN Ratio**. The standard PEN build for Attack direct-damage Agents — and Miyabi — whose W-Engine grants no PEN. P5 PEN Ratio is taken only paired with Puffer 2pc; alone, 24% PEN generally loses to Attribute DMG 30% (DEF-zone math, §4.1). §5 marks the Agents where this pattern is the graduation line or a named alternative (Ye Shunguang, Sigrid, Severian, Miyabi).
- **2+2+2 (rainbow)** is correct when: no 4pc uptime condition can be met (e.g., Inferno without Burning), the Agent is a pure stat-stick support (Rina PEN, Nicole AP), or transitional farming before the 4pc is complete. Rainbow is never the graduation endpoint for Attack/Stun mains except where §5 says so (Rina, Nicole, Soukaku variants).
- **Breakpoint-first rule:** choose the 2pc that reaches the Agent's hard breakpoint (Miyabi AM 115 for Branch & Blade 4pc; King CR 50%; Alice AM 140; Phoenix AM 255). A 2pc that misses the breakpoint loses to one that hits it, regardless of generic stat value.
- **Off-set pieces:** P1–P3 flats are the cheapest off-set slots (their mains are fixed; only subs matter). Spend Calibrators on P4–P6 of the 4pc set first; farm 2pc pieces last.
- **Uptime honesty:** every 4pc in §5 lists its trigger. If the team cannot trigger it (no Quick Assist for Astral, no Burning for Inferno, no Aftershock for Shadow), the set drops a tier — §5 alternatives assume this.
- **Bloodwing Nocturne (3.4):** a Stun 4pc (CRIT DMG +30%, Daze +5%; Stun EX/Chain at CR ≥50% → squad Sharp DMG +8%). It competes with King/Shockstar only in Armorer teams where the Sharp buff has a recipient; elsewhere King/Shockstar logic governs.
- **Dialyn condition (Puffer Electro):** Dialyn's Ult-frequency boost raises **Puffer Electro 4pc** to a graduation set for Ult-centric Attack Agents — Game8 states it explicitly for Ellen, Nekomata, and Hugo in Dialyn teams; for Zhu Yuan, Puffer is the Dialyn-condition second choice. Without Dialyn, Puffer 4pc drops back behind the Agent's generic set (§5).

---

## 4. Stat Theory & Graduation Tiers

### 4.1 Damage zones (why stats interact)

Damage = ATK zone × DMG-bonus zone × CRIT zone × DEF zone (PEN/DEF-shred) × RES zone × Stun multiplier × specialty zones (Anomaly, Sheer, Sharp). Rules of thumb:

- **CRIT zone:** expected crit multiplier = 1 + CR×CD. Balance CR:CD near **1:2** until CR caps at 100% (in-combat). Past 100% CR, extra CR is dead unless the kit converts it (Norma, Dialyn, Claret, Sunbringer convert overflow — §5). Count in-combat CR (buffs, set procs, W-Engine) toward the cap, not just panel CR. Panel targets in §5 are pre-combat sheet values; several Agents cap at panel values well below 100% because Core/set/W-Engine bonuses close the gap in combat (§4.2 rows marked [inference] show the arithmetic). Ult-frequency Attack Agents also gain from Puffer Electro 4pc when Dialyn raises Ult frequency (§3.6).
- **ATK zone:** ATK% and flat ATK dilute as team ATK buffs stack (Astra +1,200, Lucy, Sunna). PEN Ratio gains value as ATK buffs grow; Attribute DMG% gains value when the Agent's own DMG% sources are few. P5 choice per Agent is in §5 — do not generalize across Agents.
- **DEF zone:** PEN Ratio and DEF-ignore/shred multiply against enemy DEF — and dilute each other. The 32% PEN pattern (§3.6) gains value as team ATK buffs stack (the ATK zone dilutes, PEN does not) and against high-DEF enemies; it loses value when DEF reduction or PEN buffs already stack (Nicole's Core DEF reduction — the only Agent-applied DEF shred — Rina's PEN buff, M2 PEN grants) and against low-DEF enemies, where Attribute DMG P5 wins instead. Sharp DMG (Armorer) has its own DEF interaction: Monument 20% ignore and Thorned Rose are Armorer-only value.
- **Anomaly zone:** Anomaly Proficiency (AP) scales Anomaly/Disorder/Abloom damage; Anomaly Mastery (AM) scales buildup speed. AP without AM builds too slowly; AM without AP hits soft. Disorder damage scales off the triggering Anomalies — pair Anomaly Agents whose gauges interact (§7). **Gauge ownership:** an Anomaly proc's damage is weighted by its contributors' AP, so a same-attribute teammate with low AP who helps fill the gauge dilutes the main Anomaly Agent's proc (CJK: 異常條污染） — keep same-attribute teammates' AP comparable or let the main carry the gauge. **Gauge lock （鎖條）:** some hits cannot trigger Stun or Anomaly directly — the gauge can sit full until a qualifying hit lands (light attacks do not trigger Stun; off-field and Bangboo hits do not trigger Anomaly), and certain enemy states lock the gauge entirely. Named sub-archetypes: the **Abloom family** (Vivian, Aria, Promeia, Nangong Yu; Potential Vision Grace/Burnice join via Pulse/Afterburn Abloom procs), the **Vortex team** (Velina + Phoenix + Remielle), and **Polarity Disorder** (Yanagi, Nangong Yu; Kafka is not live — excluded). Several §5 AM figures are equipment floor values (base AM × P6/set multipliers), not thresholds — they are labeled as such.
- **Stun zone:** Impact scales Daze; Stun DMG Multiplier is a separate multiplier active while the enemy is Stunned. Stun Agents split into pure-Daze (Shockstar) and buffer-Stun (King) — §3.6 rule applies.
- **Sheer Force (Rupture):** Sheer Force = **30% ATK + 10% HP** (settled formula). Rupture damage scales off Sheer, not ATK alone — HP subs are damage subs for Rupture. Rupture Agents spend **Adrenaline**, not Energy — Energy Regen is a dead stat for them (P6 is HP%). Yunkui Tales is the Rupture set family. PEN Ratio, PEN, and DEF shred do not raise Sheer DMG (it already ignores DEF).
- **Armorer / Sharp:** Armorer Agents (Claret, Sunbringer) deal Sharp DMG scaling off DEF. DEF% mains and DEF subs are damage stats; ATK is dead. Armorers spend **Sharpness** instead of Energy — Energy Regen is ineffective. Crits roll **Laceration checks**: CRIT Rate past 100% grants a second check on the excess, and 200% in-combat CR guarantees it — CR past 100% is not dead. Gash stacks to 3; **Maim** consumes 1 Gash stack (Maim's AoE, where present, is skill-specific, not a specialty rule). Both Armorers' Cores convert initial CRIT DMG → CRIT Rate at 0.35% per 1%. Thorned Rose CRIT tiers sit at initial DEF ≥1,000 (+8%) / ≥1,800 (+16%); Monument (20% Fire Sharp DEF-ignore) is the endgame 4pc.
- **Ether Veil:** Veil Agents (Ye Shunguang, Zhao, Lucia, Sunna, Nangong Yu teams) gain Veil-specific bonuses; White Water Ballad keys off Veil state (Feathered Fate keys off Lumiflux instead). Veil uptime is a team property — check §5 team notes before choosing Veil sets.

### 4.2 Breakpoints that decide builds

| Breakpoint | Value | Decides |
|---|---|---|
| Miyabi CRIT Rate | 80% panel (100% in-combat) | Branch & Blade 4pc value; P4 choice |
| Branch & Blade AM gate | AM ≥115 | 4pc CD bonus on/off |
| Alice Anomaly Mastery | 140 | P6 AM vs ATK |
| Phoenix Anomaly Mastery | 255 | 100% squad CRIT (hard cap-point) |
| King of the Summit CR | ≥50% equipper CR | Full squad CD buff (+30% total) |
| Burnice AP cap | 300 | Afterburn max; AP past 300 is dead |
| Trigger CRIT Rate | 90% | Aftershock Daze cap (40%→+1.5%/1%, cap 75%) |
| Norma / Dialyn CR | 100% | Core conversion caps (CD 85% / Impact +100) |
| Ju Fufu CR / ATK | 50% / 3,400 | Core buff caps |
| Yuzuha ATK / AM | 3,000 / 200 | Core buff caps |
| Sunna ATK | 3,500 | Core ATK buff cap 1,050 (30%) |
| Lucia HP | 24,000 | Darkbreaker Sheer cap 900 |
| Zhao / Robin HP | 27,000 / 26,000 | Squad buff caps |
| Sunbringer CR / DEF | initial CR 128 (signature) / 123 (Crimson Thirst) / 148 (no-CR engine); 200% cap needs 160%; DEF ≥2,600 [commercial-source] | Laceration uptime; Thorned 1,800 is only a proc gate |
| Remielle ATK | 4,000 | Game8 explicit graduation target |
| Severian CR | panel 81.8% caps (+850 ATK); 79.4% → 99.4% in-combat [inference] | Additional ATK cap (+8.5/1% CR) |
| Ye Shunguang panel CR | 50.6% [inference: Core +30 + White Water +20] | P4 ATK% default; Veil uptime |
| Sigrid panel CR | 33.8% (6-roll target, 99.8% in-combat); 36.2% guarantees 100% [inference] | CD-first building |
| Harumasa panel CR | ~43–75% by set/W-Engine [inference] | Core +25% is Dash-only (Ult needs PV) |
| Evelyn panel CR | 55–75% → 80–100% in-combat [inference: Core +25%] | ×1.25 Chain/Ult at ≥80% in-combat |

### 4.3 Sub-stat value by specialty

- **Attack:** CRIT Rate > CRIT DMG > ATK% > PEN > flat ATK (order flips once CR caps in-combat).
- **Stun:** CRIT Rate (King gate) > CRIT DMG > ATK% > PEN. Impact comes from P6 + W-Engine, never subs.
- **Anomaly:** AP > ATK% > AM (via P6/W-Engine) > PEN. CRIT subs are dead weight except Jane (Passion crit) and Miyabi (crit-converted Frostburn).
- **Support:** the buff stat first (ATK for Astra/Lucy/Sunna, PEN for Rina, AP for Nicole), then ER-enabling stats. CRIT subs only for crit-converting supports (Roxy, Sunna M6).
- **Defense:** HP% (Zhao/Robin) or DEF% (Ben) or ATK% (Seth/Pan shields scale off ATK) — §5 per Agent.
- **Rupture:** CRIT pair + HP% (Sheer) > ATK%. HP subs are never dead on Rupture.
- **Armorer:** CRIT Rate > DEF% > CRIT DMG > flat DEF.

### 4.4 W-Engine stat notes (settled values)

- **Serpentine Seeker** (Cissia): R1 CRIT Rate +25%, Electric DMG ignores 28% DEF (R5 40%/42%). Advanced stat Energy Regen 24%→60%.
- **Weeping Cradle** (Rina): PEN Ratio advanced stat 9.6% → **24.0%** max. Store both; single-value form = 24%.
- **AM advanced-stat engines** (Plume of Rebirth/Phoenix, Angel in the Shell/Aria, Frostfall Sickle/Promeia): all **12.0% → 30.0%** Anomaly Mastery.
- **Anton F2P:** Starlight Engine is the best generally-available F2P/craftable pick (Icy Veins explicit; Game8 ranking). Contested: Prydwen's stale 1.5 S5 calcs edge Street Superstar ahead; Mobalytics prefers Marcato Desire (1.4 event engine, now Potential Archive-gated).

### 4.5 Endgame expectations

- **Shiyu Defense Critical Node:** **780 Polychrome per cycle** at full clear (all 5 Frontiers, every objective; ~14-day cycle, alternating Fridays). Companion rewards (Merits/Dennies) are contested between sources — 780 is the settled figure. The 740/720 figures are a superseded structure; 3,000 is the one-time Stable Node total.
- **Deadly Assault:** per cycle **300 Polychrome / 720 Investigation Merits / 225,000 Dennies / 700 Investigation Certificates** (Trial 9 stars; Polychrome caps at 6 stars; Adversity pays Certificates). Per-star Certificate split is contested (300/200/200 vs 300/300/100); total 700 settled.
- **Tier expectations:** Usable clears general content and Shiyu Frontiers 1–3. Graduated is the Shiyu Frontier 5 / Deadly Assault 9-star standard. Perfect is for score-chasing and speed clears — diminishing returns by design.

### 4.6 Resource planning

- One maxed Agent ≈ 800k (promotion) + 405k (Core) + 2,500k (five skills 1→12; key-skills-only ≈1,500k) + 400k (S W-Engine) + 432k (discs) Dennies before RNG disc farming — ≈3.7M with key skills, ≈4.5M all-in. Dennies are the universal bottleneck; do not start a second Agent's disc farm while the first lacks Core F.
- Polychrome income anchors: Shiyu 780 + Deadly Assault 300 per ~14-day cycle, plus dailies/events. Version 3.4 compensation: 600 Polychrome.
- Disc RNG budget: expect to farm a 4pc set across multiple weeks for Graduated subs; Calibrators/Cores (§3.4) shortcut exactly one mains-gate per Agent — reserve them for threshold P4–P6 pieces.

### 4.7 Graduation tiers (fixed meanings; thresholds per Agent in §5)

- **Usable:** correct 4+2 (or §5 transitional 2+2+2), correct P4/P5/P6 mains at Lv.15, Core F, key skills ≥9, W-Engine Lv.60. Clears general content; thresholds may be unmet.
- **Graduated:** Usable + §5 numeric targets met (breakpoints hit, sub-stat priorities satisfied with ≥6 useful rolls on key pieces), key skills 12, signature or best-available W-Engine maxed. Endgame-ready (Shiyu F5 / DA 9★).
- **Perfect:** Graduated + breakpoint-optimized rolls (≥8 useful rolls, no dead rolls on P4–P6, CRIT ratio tuned to cap). Stop here — further farming is score-chasing, not power.

**Max-out path (every Agent):** Lv.60 + promotions → Core F → key skills 12 → W-Engine 60 → discs Usable → discs Graduated → Potential Vision (if any) → Perfect rolls. §5 entries give the Agent-specific order inside these steps.

---

## 5. Agent Graduation Entries

Uniform schema: Role · Discs · Mains · Subs & targets · W-Engines · Skills · Mindscape · Teams · Max-out · Mistakes. "Core F" = Core Lv.7 values. Targets marked [inference] are cap arithmetic, not sourced sheet targets. Community investment notation: "0+1" = M0 + signature W-Engine at refinement 1; "6+5" = M6 + signature R5; a trailing 0 means no signature (see §9.6).

### 5.1 Attack

#### Ellen Joe — Ice Attack (S, Victoria Housekeeping, 1.0)
- **Role:** Burst Ice DPS; Charged Scissors/Flash Freeze windows. Core F: skill CRIT DMG +100% (50→100 — this is Core scaling, not a Potential Vision effect). Additional: Ice DMG +3%/stack, cap 10. Potential Vision (2.5): Glacial Blade Wave (new move), Enhanced Core (Core effects extend to Chain/Ult/Icy Blade), Rising Storm per-stack CRIT DMG [+4.8%/stack, 10 stacks ignore 10% Ice RES — single-source, pending Fandom node text]; treat pre-PV guides as stale.
- **Discs:** **Contested — present by team.** With Dialyn: **Puffer Electro 4** + Woodpecker Electro 2 (Game8 explicit; Dialyn's Ult frequency carries the 4pc). Generic: **Woodpecker Electro 4** + Polar Metal 2 (Icy Veins: best general) vs **Polar Metal 4** + Woodpecker 2 (Game8: best) — source split, either is defensible; Puffer wins only in Dialyn teams.
- **Mains:** P4 CRIT Rate or CRIT DMG (balance to cap) · P5 Ice DMG · P6 ATK%.
- **Subs & targets:** CRIT DMG > CRIT Rate > ATK%. Target ~100% CRIT Rate **in-combat**, counting signature Deep Sea Visitor +20% (+10% Basic, +10% Dash) and Core +14.4%; panel ~65–80% with signature [community target]. A panel 90–100% overcaps with the signature — do not use it. CD stacking after CR (Core supplies +100% CD in windows).
- **W-Engines:** Deep Sea Visitor > The Brimstone > Cannon Rotor > Street Superstar / Starlight Engine (F2P).
- **Skills:** Core = Basic = Special > Chain > Dodge > Assist.
- **Mindscape:** M0 complete with PV; M1/M2 comfort; M6 luxury. Mindscape stops beyond report data: UNKNOWN (429 gap) — do not overclaim.
- **Teams:** Lycaon + Soukaku (Penguinboo); Lighter + Astra (Knightboo). Needs a Stun partner + Ice/ATK support.
- **Max-out:** Core F first (CD window), then Special/Basic 12, 4pc mains (Puffer with Dialyn, else Woodpecker/Polar), then CD rolls. PV after Graduated discs.
- **Mistakes:** Panel CR 90–100% with signature (overcaps in-combat); attributing Core F's +100% CD to Potential Vision; ignoring PV (2.5) when reading old guides.

#### Nekomiya Mana (Nekomata) — Physical Attack (S, Cunning Hares, 1.0)
- **Role:** Dodge-counter Physical DPS; back-attack crit bonuses. Potential Vision (3.1): Purr Energy starts at 40, +1/s, cap 60; Enhanced Dodge Counter enters Pawpad Ambush for 40s — all attacks count as back attacks during Ambush, with CRIT DMG +60% (Prydwen; Game8 node text shows +20% base scaling).
- **Discs:** Woodpecker Electro 4 + Fanged Metal 2 (Prydwen line, post-3.1). With Dialyn: **Puffer Electro 4** (Game8 #1 with Dialyn; Woodpecker #2). Fanged Metal 4 is the pre-3.1 conclusion — demoted to Assault-team alt.
- **Mains:** P4 CRIT Rate · P5 Physical DMG · P6 ATK%.
- **Subs & targets:** CRIT Rate > CRIT DMG > ATK%. Back-attack CRIT bonus lowers panel CR needs; with PV, Pawpad Ambush makes every attack a back attack for 40s [exact panel breakpoint UNKNOWN — do not invent].
- **W-Engines:** Steel Cushion > The Brimstone > Cannon Rotor > Street Superstar (F2P).
- **Skills:** Basic = Core > Special > Dodge > Chain > Assist.
- **Mindscape:** M0 fine; M1/M2 improve crit consistency; M6 burst. PV (3.1) outvalues M1 for most players.
- **Teams:** Nicole + Anby (Bagboo/Avocaboo); Caesar + Lucy. Wants DEF-shred (Nicole) or shield uptime.
- **Max-out:** Basic/Core first; Woodpecker (or Puffer with Dialyn) mains; CR rolls until back-attacks crit reliably; PV before M1.
- **Mistakes:** Front-facing rotations outside Pawpad Ambush (loses back-attack bonus); Fanged 4pc as default (pre-3.1 ranking); over-investing CRIT DMG before CR.

#### Soldier 11 — Fire Attack (S, Obol Squad, 1.0)
- **Role:** Fire Suppression-state DPS; sustained Basic chains. Potential Vision (2.5): Blazing Melody I unlocks the Fire Assault Basic chain and enhances Fire Suppression — a guaranteed Suppression trigger unlocks the 5th hit; Chain/Ult enhances the next 5th hit and consumes remaining guaranteed triggers (Game8 node table). Heatwave 35%→70% and Infernal Blaze CRIT DMG up to +48% [single-source T3, pending verification].
- **Discs:** Puffer Electro 4 + Woodpecker Electro 2 (Prydwen line #1, Dialyn teams strongest) / Dawn's Bloom 4 + Woodpecker 2 (Game8 #1). Ranking by line: Prydwen Puffer > Woodpecker > Dawn > Inferno; Game8 Dawn > Inferno. Inferno Metal 4 demoted to alt (needs Burning coverage — pair with Burnice).
- **Mains:** P4 CRIT Rate · P5 Fire DMG · P6 ATK%.
- **Subs & targets:** CRIT Rate > CRIT DMG > ATK%. On the Inferno alt, its +28% CR vs Burning lowers the panel CR need [exact sheet target UNKNOWN].
- **W-Engines:** The Brimstone > Cannon Rotor > Street Superstar (F2P) > Starlight Engine.
- **Skills:** Basic = Core > Special > Chain > Dodge > Assist.
- **Mindscape:** M0 playable; M1 extends Suppression; M6 strong but PV first.
- **Teams:** Burnice + Lucy (Rocketboo); Koleda + Ben (Rocketboo, Belobog core).
- **Max-out:** Core F → Basic 12 → Puffer/Dawn mains → CR rolls (count Inferno's +28% only on that alt) → PV.
- **Mistakes:** Inferno 4pc as default without a Burning source (it is the alt now); dropping Suppression state for Chain spam.

#### Zhu Yuan — Ether Attack (S, CISRT, 1.0)
- **Role:** Ether burst DPS; Enhanced Shotshells. Core F: Shotshell DMG +40%, +40% more vs Stunned. Additional: CRIT Rate +30% for 10s after EX/Chain/Ult.
- **Discs:** **Contested — present both.** (A) Chaotic Metal 4 + Woodpecker 2 (Kaption; CJK consensus ranks Chaotic first): 4pc CRIT DMG +20% plus Corruption stacks — value scales with Corruption uptime (needs an Ether Anomaly partner). (B) Dawn's Bloom 4 + Woodpecker 2 (Game8 ranks Dawn first): Basic-DMG value is rotation-stable without Corruption. Alt: The Sky Ablaze 4 (Game8 alt; Ether CRIT DMG +30%). Rule: with reliable Corruption (Vivian/Nicole teams) Chaotic ≥ Dawn; without it, Dawn. Neither source set is wrong — the condition decides. With Dialyn, Puffer Electro 4 is the condition second choice (Ult frequency).
- **Mains:** P4 CRIT Rate · P5 Ether DMG · P6 ATK%.
- **Subs & targets:** ATK **3,000+**, panel CRIT Rate **60–70%** (90–100% in-combat with the +30% Additional; ≤55% with Nicole M6), CRIT DMG **160–180%+** (Game8 targets).
- **W-Engines:** Riot Suppressor Mark VI > The Brimstone > Cannon Rotor > Starlight Engine > Street Superstar (F2P).
- **Skills:** Basic > Chain first; then Core = Special > Dodge > Assist.
- **Mindscape:** M0 complete; M1 ammo economy; M2 burst; M4 ignores 25% Ether RES; M6 luxury.
- **Teams:** Qingyi + Nicole (Resonaboo); Astra + Nicole. Wants Stun window + DEF shred.
- **Max-out:** Core F → Basic/Special 12 → choose set by team Corruption → CR rolls to window cap.
- **Mistakes:** Copying one region's set ranking without checking Corruption uptime; panel CR 100% (wastes the +30% Additional).

#### Asaba Harumasa — Electric Attack (S, Section 6, 1.4)
- **Role:** Electric dash-attack DPS; Electro Quivers. Potential Vision (2.6).
- **Discs:** Thunder Metal 4 + Woodpecker Electro 2. Alts: Shadow Harmony 4 + Woodpecker 2 (Aftershock/Dash teams — P4 ATK% viable there); Woodpecker 4 + Thunder 2 (Shock uptime low).
- **Mains:** P4 CRIT Rate · P5 Electric DMG · P6 ATK%.
- **Subs & targets:** CRIT Rate > CRIT DMG > ATK%. Core CRIT Rate +25% applies to Dash attacks only (Ult coverage needs Potential Vision). Full-build Dash in-combat bonus reaches 57% (Core +25 + Shadow 4pc +12 + signature +10/+10), so panel CR ~43.4% already caps Dash; panel target ~43–75% depending on set/W-Engine [inference]. Thunder 4pc ATK +28% needs Shocked targets — pair with Shock applier (Grace/Rina/Trigger teams).
- **W-Engines:** Zanshin Herb Case > The Brimstone > Cannon Rotor > Street Superstar (F2P).
- **Skills:** Basic = Core > Special > Chain > Dodge > Assist.
- **Mindscape:** M0 fine; M1/M2 quiver economy; PV (2.6) before M2 for most.
- **Teams:** Qingyi + Rina (Plugboo); Anby + Astra (Plugboo).
- **Max-out:** Core F → Basic 12 → Thunder mains → CR rolls.
- **Mistakes:** Thunder 4pc in teams with no Shock source; ignoring PV-era guides.

#### Evelyn Chevalier — Fire Attack (S, Stars of Lyra, 1.5)
- **Role:** Fire chain-combo DPS; Burning Embers. Core Final: CRIT Rate +25% in-combat; at ≥80% in-combat CR, Chain/Ult multiplier ×1.25. In-combat CRIT Rate target 80% (settled).
- **Discs:** **Contested — present both.** Hormone Punk 4 + Inferno Metal 2 = calculated ceiling (Prydwen full-team calc #1; the 10s ATK window must align with the Stun window; with Dialyn, Puffer Electro 4 overtakes it). Woodpecker Electro 4 + Inferno 2 = stable general default (Game8 #1; CJK consensus). Hormone for ceiling-chasing with window discipline; Woodpecker for reliability.
- **Mains:** P4 CRIT Rate · P5 Fire DMG · P6 ATK%.
- **Subs & targets:** Panel CRIT Rate **55–75%** → 80–100% in-combat (Core +25%; 55+25 = 80 threshold, 75+25 = 100 cap; reachable breakpoint 55.4% [inference]) > CRIT DMG > ATK%.
- **W-Engines:** Heartstring Nocturne > The Brimstone > Cannon Rotor > Street Superstar (F2P).
- **Skills:** Basic = Special = Core > Chain > Dodge > Assist.
- **Mindscape:** M0 complete; M1 combo comfort; M2 strong; M6 luxury.
- **Teams:** Astra + Lighter (Snap); Norma + Astra (Snap). Wants Astra's ATK buff + a Stun buffer.
- **Max-out:** Core F → Basic/Special 12 → Woodpecker (or Hormone) mains → panel CR 55–75%.
- **Mistakes:** Panel CR 80% without counting Core's +25% (overcaps); Hormone 4pc without Stun-window alignment (its ceiling assumes the window lands).

#### Soldier 0 - Anby — Electric Attack (S, Silver Squad, 1.6)
- **Role:** Aftershock Electric DPS; Silver Star mark. Core Final: DMG +25% vs Silver Star; Aftershock CRIT DMG bonus = **30% of own CRIT DMG** (the 15% figure is Lv.1). Potential Vision (2.3 event → 2.5 system): the CD share rises to **35%**; Chain/Ult count as Aftershock.
- **Discs:** Shadow Harmony 4 + Woodpecker Electro 2. Alt: Thunder Metal 4 (Shock teams).
- **Mains:** P4 CRIT Rate · P5 Electric DMG · P6 ATK%.
- **Subs & targets:** Panel CRIT Rate **58–78%** (Additional +10% and Shadow Harmony 4pc +12% close the gap: 78+22 = 100) [inference] > CRIT DMG > ATK%. The 30%/35% CD share rewards CD stacking once CR is in range.
- **W-Engines:** Severed Innocence > The Brimstone > Cannon Rotor > Street Superstar (F2P).
- **Skills:** Basic = Core > Special > Chain > Dodge > Assist.
- **Mindscape:** M0 complete; M1 mark uptime; M2 Aftershock value; PV outvalues M1.
- **Teams:** Trigger + Astra (Knightboo); Pulchra + Astra (Knightboo). Wants Aftershock partners (Trigger/Pulchra).
- **Max-out:** Core F → Basic 12 → Shadow mains → CR/CD rolls → PV.
- **Mistakes:** Non-Aftershock teams (Shadow 4pc dead); quoting the Lv.1 15% CD share as Final (Final is 30%, PV 35%).

#### Hugo Vlad — Ice Attack (S, Mockingbird, 1.7)
- **Role:** Ice burst DPS; Totalize finisher scales with Stun duration remaining. Core: Dark Abyss Reverb CRIT Rate +12%; with 1/2 Stun teammates, ATK +300/+900; Totalize converts each remaining Stun second into +5% Daze accumulation, cap 25%.
- **Discs:** Hormone Punk 4 + Polar Metal 2 (Prydwen line #1). With Dialyn: **Puffer Electro 4** (Game8 #1 with Dialyn; Hormone #2). Polar Metal 4pc is removed as a build — Polar is 2pc filler only.
- **Mains:** P4 CRIT Rate · P5 Ice DMG · P6 ATK%.
- **Subs & targets:** CRIT Rate **70–88%** (88 = cap with Core +12%; 70 = guide floor; at M1 the panel cap drops to 76%) > CRIT DMG > ATK%. Totalize wants long Stun windows — team Stun quality is a build stat.
- **W-Engines:** Myriad Eclipse > The Brimstone > Cannon Rotor > Street Superstar (F2P).
- **Skills:** Special = Core > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 complete; M1 Totalize comfort; M2 strong; M6 burst luxury.
- **Teams:** Lycaon + Lighter (Robin); Vivian + Lycaon. Double-Stun or Stun+Support cores.
- **Max-out:** Core F → Special 12 → Hormone (or Puffer with Dialyn) mains → CR rolls; invest in the Stun partner next.
- **Mistakes:** Totalize into short Stun windows; Polar 4pc (2pc filler only); solo-Stun teams with low Impact.

#### Seed — Electric Attack (S, Obol Squad, 2.2)
- **Role:** Electric mech DPS (Seed Sr.); on-field/off-field split damage. Vanguard state: ATK +1,000, DMG +30%, +25% (three-source consensus; Game8's 35% is a lone-source error — do not use).
- **Discs:** Dawn's Bloom 4 + Woodpecker Electro 2 (both evidence lines rank Dawn #1). Alt: Thunder Metal 4 (Shock teams).
- **Mains:** P4 CRIT Rate · P5 Electric DMG · P6 ATK%.
- **Subs & targets:** CRIT Rate > CRIT DMG > ATK%. Vanguard's +1,000 ATK dilutes ATK% subs — CRIT pair first. Sheet target UNKNOWN.
- **W-Engines:** Cordis Germina > The Brimstone > Cannon Rotor > Street Superstar (F2P).
- **Skills:** Basic = Core > Special > Chain > Dodge > Assist.
- **Mindscape:** M0 complete; M1 mech uptime; M2 damage; M6 luxury.
- **Teams:** Orphie + Trigger (Knightboo); Astra + Trigger. Obol Aftershock core.
- **Max-out:** Core F → Basic 12 → Dawn mains → CR rolls.
- **Mistakes:** Treating Seed Sr. uptime as free — positioning decides mech DPS; quoting Game8's Vanguard 35%.

#### Orphie Magnusson & Magus — Fire Attack (S, Obol Squad, 2.2)
- **Role:** Fire Aftershock DPS/support hybrid; Zeroed In converts ER to ATK. Core F: Zeroed In base +280 ATK, +20 per 0.1 initial ER over 1.6, cap 700 ATK [cap-point ER 3.7 by arithmetic — inference]; CRIT Rate +25%, Aftershock DMG +85%. Additional: Aftershock ignores 25% DEF while Zeroed In.
- **Discs:** Shadow Harmony 4 + Swing Jazz 2 (ER 2pc feeds the Zeroed In cap; Moonlight Lullaby 2 equivalent). Alt: Inferno Metal 4 (Burning teams).
- **Mains:** P4 CRIT Rate · P5 Fire DMG · **P6 Energy Regen** (the ER cap is a mechanical requirement, not an uptime patch; ATK% only once ER 3.7 is met without it).
- **Subs & targets:** CRIT Rate > CRIT DMG > ATK%. ER: conversion starts at 1.6 initial ER and caps at **3.7** [inference: 1.6 + (700−280)/20×0.1]; the often-quoted 3.744 is a reachable panel value (1.56×2.4), not the threshold. Guides' "~2.8 maxes" claim is superseded by the cap arithmetic.
- **W-Engines:** Bellicose Eclipse > The Brimstone > Cannon Rotor > Street Superstar (F2P).
- **Skills:** Special = Core > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 complete; M1 Zeroed In uptime; M2 Aftershock; M6 luxury.
- **Teams:** Seed + Trigger (Knightboo); Soldier 0 - Anby + Astra.
- **Max-out:** Core F → Special 12 → Shadow mains (P6 ER) → ER to 3.7 cap-point → CR rolls.
- **Mistakes:** P6 ATK% by default (ER is required to reach the 3.7 cap-point); treating 3.744 as the threshold (it is a panel value).

#### Ye Shunguang — Honed Edge Attack (S, Yunkui Summit, 2.5)
- **Role:** Honed Edge (Physical subtype) Ether Veil DPS; Qingming Sword states.
- **Discs:** White Water Ballad 4 + Puffer Electro 2 or Woodpecker Electro 2 (Ether Veil crit: Veil CRIT Rate +10%, Attack Veil activation +10% CR/+10% ATK; both 2pc options are listed). Alt: Fanged Metal 4 (non-Veil teams).
- **Mains:** **P4 ATK%** (CR need is low — see targets) · P5 Physical DMG (PEN Ratio / ATK% also listed; the 32% PEN pattern — Puffer 2 + P5 PEN — is the CJK-line strongest below M2, margins single-source [LDShop guide calcs]; M2's PEN grants dilute it to parity) · P6 ATK%.
- **Subs & targets:** Panel CRIT Rate **50.6%** [inference: Core +30% + White Water two-stage +20% = 50% cap; 50.6% is the reachable breakpoint] > CRIT DMG > ATK%. Veil uptime is the breakpoint — pair with Veil supports (Zhao/Sunna/Dialyn teams).
- **W-Engines:** Cloudcleave Radiance > The Brimstone > Cannon Rotor > Street Superstar (F2P).
- **Skills:** Basic = Special = Core > Chain > Dodge > Assist.
- **Mindscape:** M0 complete; M1 Veil comfort; M2 strong; M6 luxury.
- **Teams:** Dialyn + Sunna (Sprout); Zhao + Dialyn (Sprout).
- **Max-out:** Core F → Basic/Special 12 → White Water mains (P4 ATK%) → CR to 50.6% → CD rolls.
- **Mistakes:** White Water Ballad without Veil uptime; P4 CRIT Rate by default (ATK% wins at her low CR need); P5 "Honed Edge DMG" (does not exist — Physical DMG is correct).

#### Cissia — Electric Attack (S, Metropolitan Order Division, 2.7)
- **Role:** Electric Energy-conversion DPS; Serpentine Seeker DEF-ignore engine. Core: Venom — squad Electric DMG ignores 6% DEF; initial Energy Regen over 1.4 adds +1% per 0.12 ER, cap 25% [cap-point ER 3.68 inference]. Corrode Bone: +6% per stack, 3 stacks = +18%. The signature's own 28% DEF-ignore (§4.4) is a separate source from the Core conversion.
- **Discs:** Astral Voice 4 + Woodpecker Electro 2 (Seed teams) / Dawn's Bloom 4 + Woodpecker 2 (generic) [Prydwen line]. Alt: Thunder Metal 4 (Shock teams).
- **Mains:** P4 CRIT Rate · P5 Electric DMG (PEN Ratio acceptable with signature's 28% ignore [source split — Electric default]) · **P6 Energy Regen** (required to reach the 3.68 cap-point).
- **Subs & targets:** ER to **3.68** cap-point [inference] and CRIT Rate **50–57%** [guide range; signature R1 adds CR +25%, Electric DEF-ignore 28% — §4.4] > CRIT DMG > ATK%.
- **W-Engines:** Serpentine Seeker > The Brimstone > Cannon Rotor > Street Superstar (F2P).
- **Skills:** Basic = Core > Special > Chain > Dodge > Assist.
- **Mindscape:** M0 complete with signature; M1 Energy economy; M2 damage; M6 luxury.
- **Teams:** Trigger + Astra (Knightboo); Qingyi + Rina (Plugboo).
- **Max-out:** Core F → Basic 12 → Astral/Dawn mains (P6 ER) → ER 3.68 → CR rolls counting signature +25%.
- **Mistakes:** LootBar's "30% ignore" figure (rejected outlier; settled 28%); P6 ATK% by default (ER cap is mechanical); P5 PEN by default.

#### Pyrois — Ether Attack (I, Phaethon, 3.0)
- **Role:** Story-unlocked Ether DPS; F2P-friendly all-rounder. Only 4 Mindscapes obtainable in 3.4. Four Ultimates each deal 2,000 Daze; Sunflare lasts 200s; Mirage grants +40% Ult CRIT DMG **against Stunned enemies only**.
- **Discs:** The Sky Ablaze 4 + Woodpecker Electro 2 (BiS; Ether CRIT DMG +30%, EX/Ult ATK +10%). Alt: Chaotic Metal 4 (Corruption teams).
- **Mains:** P4 CRIT Rate · P5 Ether DMG · P6 ATK%.
- **Subs & targets:** CRIT Rate > CRIT DMG > ATK%. Sheet target UNKNOWN.
- **W-Engines:** **Sol Exuvia** (free signature, best-in-slot) > The Brimstone > Cannon Rotor > Street Superstar (F2P). Radiowave Journey is a Rupture W-Engine — its passive cannot activate on an Attack Agent; never list it for Pyrois.
- **Skills:** Basic = Core > Special > Chain > Dodge > Assist.
- **Mindscape:** Story-gated; do not plan around M5/M6 in 3.4.
- **Teams:** Nicole + Anby (Booressure); Norma + Nicole. F2P cores in §5 Game8 teams.
- **Max-out:** Core F → Basic 12 → Sky Ablaze mains → CR rolls. A safe early investment (free, always available).
- **Mistakes:** Radiowave Journey (Rupture engine, dead passive on Attack); Mirage's +40% quoted without the Stunned-enemy condition; treating Pyrois as a limited S-Rank for resource priority.

#### Sigrid de l'Azur — Ice Attack (S, Airspace Patrol, 3.1)
- **Role:** Stunned-target Ice DPS; Aerial Patrol Spear. Core F: CRIT Rate +33%→66%; Stun DMG Multiplier +20% vs Stunned. Additional: ATK +840; vs Contamination DMG +15%.
- **Discs:** Dawn's Bloom 4 + Branch & Blade Song 2 (Game8). Prydwen-line alts: Hormone Punk 4 / Puffer Electro 4 with P5 PEN Ratio. CJK line: Dawn 4 + Puffer 2 with P5 PEN (32% PEN pattern) as the general default 2pc choice; swap P5 to Ice DMG against low-DEF enemies.
- **Mains:** P4 CRIT DMG · P5 Ice DMG (PEN Ratio on the Prydwen-line alt and the CJK 32% PEN pattern) · P6 ATK%.
- **Subs & targets:** CRIT DMG > CRIT Rate > ATK. Panel CRIT Rate **33.8%** is the 6-roll target (19.4 + 6×2.4 = 33.8 → 99.8% in-combat with Core +66%); a guaranteed 100% needs **36.2%** [inference]. CD-first building — Core supplies the CR.
- **W-Engines:** Knight's Extolment > Myriad Eclipse > Deep Sea Visitor > The Brimstone > Marcato Desire > Cannon Rotor.
- **Skills:** Core = Basic = Chain > Special > Dodge > Assist.
- **Mindscape:** M1 ★5; M2 ★5 best stop (PEN +24%).
- **Teams:** Norma + Astra (Ultra Jake); Anby + Soukaku (Bagboo, F2P).
- **Max-out:** Core F → Basic/Chain 12 → Dawn mains → CD rolls → CR check vs Core +66%.
- **Mistakes:** CRIT Rate P4 (Core already supplies CR); Polar 4pc as default (it is the alt).

#### Severian Lowell — Wind Attack (S, Metropolitan Order Division, 3.3)
- **Role:** Wind CR-converting DPS; Azure Wind's Shadowhunt finisher. Core F: CRIT DMG +55%→60%, DMG +22.9%→25% (+27.5%→30% with a Wind teammate). Additional: +8.5 ATK per 1% CRIT Rate, cap at 100% CR. **M6 confirmed:** max Flow 150→180; Shadowhunt final hit +350% additional DMG multiplier; Windrise (5 Flow/s, 5s).
- **Discs:** Dawn's Bloom 4 + Woodpecker Electro 2. Alts: Dawn 4 + Puffer Electro 2 (with signature — the 32% PEN pattern with P5 PEN); Dawn 4 + Wuthering Salon 2.
- **Mains:** P4 CRIT Rate · P5 PEN Ratio (32% PEN pattern) or Wind DMG · P6 ATK%.
- **Subs & targets:** Panel CRIT Rate **79.4%** (5 base + 24 signature advanced + 24 P4 + 11×2.4 rolls) → 99.4% in-combat (~+845 ATK); the full +850 cap needs panel **81.8%** (12 rolls) [inference] > CRIT DMG > ATK% > flat ATK.
- **W-Engines:** Incarcerating Grip > Sol Exuvia > The Brimstone > Marcato Desire > Starlight Engine > Cannon Rotor.
- **Skills:** Core = Basic = Special > Chain > Dodge > Assist.
- **Mindscape:** M1 ★5 best stop; M2 ★4; **M6 is a real breakpoint** (+350% Shadowhunt, settled dual-source; absent from Game8's M6 text — Fandom governs).
- **Teams:** Norma + Astra (Ultra Jake); Anby + Nicole (Booressure, F2P).
- **Max-out:** Core F → Basic/Special 12 → Dawn mains → CR to 100% → CD rolls.
- **Mistakes:** Stopping CR at 80% (Additional still scaling); denying M6's +350%.

#### Anton Ivanov — Electric Attack (A, Belobog, 1.0)
- **Role:** Electric drill DPS; Burst-mode crits retrigger Shock. Core F: Piledriver DMG +24%, Drill DMG +40%. Additional: every 4 Burst crits → 45% Shock DMG.
- **Discs:** Dawn's Bloom 4 + Swing Jazz 2 (Game8 current best). Alt: Hormone Punk 4 + Swing 2. Thunder Metal 4 rankings trace to Patch 1.5 calculations (pre-Dawn's Bloom) — legacy alt only, do not present as current.
- **Mains:** P4 CRIT Rate or CRIT DMG · P5 Electric DMG or PEN Ratio · P6 ATK%.
- **Subs & targets:** CRIT Rate > CRIT DMG > ATK% > PEN. Core grants +14.4% CR total. Sheet target UNKNOWN.
- **W-Engines:** Severed Innocence > Cordis Germina > Drill Rig - Red Axis (signature) > **Starlight Engine (best F2P/craftable; contested — §4.4)** > Street Superstar.
- **Skills:** Basic = Special > Core > Chain > Dodge = Assist.
- **Mindscape:** M0 fine; M2/M6 Burst comfort (stops UNKNOWN in gap-fill — Fandom values in main research apply).
- **Teams:** Anby + Nicole (Electroboo); Grace + Rina (Plugboo); Qingyi + Grace (Plugboo).
- **Max-out:** Basic/Special 12 → Core F → Dawn mains → CR rolls.
- **Mistakes:** ONE Esports talent numbers (14%/23.3% — rejected as incoherent); skipping Shock partners.

#### Billy Kid — Physical Attack (A, Cunning Hares, 1.0)
- **Role:** Physical crouch-shot DPS. Core F: Crouching Shot DMG +50%. Additional: Ult after Chain +50% (2 stacks).
- **Discs:** **Contested — present both.** Woodpecker Electro 4 + Dawn's Bloom 2 (Prydwen line #1) vs Dawn's Bloom 4 + Woodpecker 2 (Game8 #1). Alts: Puffer Electro 4 / Shadow Harmony 4 (Prydwen line); Fanged Metal 4.
- **Mains:** P4 CRIT Rate or CRIT DMG · P5 Physical DMG · P6 ATK%.
- **Subs & targets:** CRIT DMG > CRIT Rate > ATK%. Sheet target UNKNOWN. (Game8's Lv.60 base HP "25" is a truncation error — never quote it; its Puffer Electro praise text is stale vs its own tables.)
- **W-Engines:** Starlight Engine Replica (signature, very accessible) > The Brimstone > Steel Cushion > Starlight Engine > Street Superstar.
- **Skills:** Core = Basic > Chain > Dodge = Special > Assist.
- **Mindscape:** M0 fine; M1/M2 comfort; M6 burst (stops per main research).
- **Teams:** Nicole + Anby (Bagboo); Nicole + Dialyn (Amillion).
- **Max-out:** Core/Basic 12 → Woodpecker or Dawn mains (by evidence line) → CD rolls.
- **Mistakes:** CBT-era 13% Core figures (rejected); standing shots instead of Crouching Shot.

#### Corin Wickes — Physical Attack (A, Victoria Housekeeping, 1.0)
- **Role:** Physical saw DPS; extended-slash windows. Core F: extended slash DMG +37.5%. Additional: +35% vs Stunned.
- **Discs:** Puffer Electro 4 + Woodpecker Electro 2 (Prydwen line #1; Game8 #2 — cross-line support). Alts: Hormone Punk 4; Fanged Metal 4 (Game8 #1; Assault-team alt).
- **Mains:** P4 CRIT Rate or CRIT DMG · P5 Physical DMG · P6 ATK%.
- **Subs & targets:** CRIT DMG > CRIT Rate > ATK. Sheet target UNKNOWN.
- **W-Engines:** Housekeeper (signature) > Steel Cushion > Cannon Rotor > Lunar - Noviluna (F2P).
- **Skills:** Special > Chain = Core > Basic = Dodge = Assist.
- **Mindscape:** M0 fine; M1/M2 slash comfort; M6 burst.
- **Teams:** Dialyn + Caesar (Bangvolver); Billy + Anby (Booressure); Lycaon + Soukaku (Penguinboo).
- **Max-out:** Special 12 → Core F → Puffer mains → CD rolls; pair with a strong Stun (Additional +35%).
- **Mistakes:** Short slash cancels (loses extended-slash bonus); no Stun partner.

### 5.2 Stun

**King vs Shockstar rule (applies to all Stun entries):** King of the Summit 4pc is the default when the equipper's CRIT Rate ≥50% (full squad CRIT DMG +30%) and the team values the buff. Shockstar Disco 4pc wins for Basic/Dash/Dodge-Counter Daze stunners (Game8: Qingyi, Lycaon, Anby) and whenever CR <50%. Both positions are sourced; the equipper's CR and Daze profile decide.

#### Von Lycaon — Ice Stun (S, Victoria Housekeeping, 1.0)
- **Role:** Ice Stun buffer; charged Basic Daze. Core F: charged Basic Daze +80%; EX/Assist Follow-Up Ice RES −25% 30s. Additional: Stun DMG Multiplier +35% vs Stunned. Potential Vision (2.6): Additional trigger adds Anomaly teammates; Potential Core adds +30% other-attribute DMG taken 30s.
- **Discs:** Shockstar Disco 4 + Swing Jazz 2 (Game8 best). Alt: King of the Summit 4 + Swing 2 (team CD buffs; CJK-lean). CJK current-source evidence for Lycaon specifically: UNKNOWN — present Game8 Shockstar-first with King alt.
- **Mains:** P4 CRIT Rate or CRIT DMG · P5 Ice DMG · P6 Impact.
- **Subs & targets:** CRIT DMG > CRIT Rate. CR ≥50% unlocks King alt value. Sheet target UNKNOWN.
- **W-Engines:** The Restrained (signature) > Blazing Laurel > Ice-Jade Teapot > Hellfire Gears > Steam Oven > Precious Fossilized Core (F2P).
- **Skills:** Core = Basic > Special > Chain > Dodge > Assist.
- **Mindscape:** M1 5/5 (EX Daze +12%, +10% more fully charged [22% total inference]); M2 3/5; M6 3/5 (exact number UNKNOWN). PV before M2.
- **Teams:** Corin + Soukaku (Penguinboo); Ellen + Astra (Sharkboo); Lighter + Hugo (Robin); Yidhari + Lucia (Miss Esme).
- **Max-out:** Core F → Basic 12 → Shockstar mains → CR rolls (50% gate for King alt) → PV.
- **Mistakes:** Uncharged Basics (loses +80% Daze); King 4pc below 50% CR.

#### Koleda Belobog — Fire Stun (S, Belobog, 1.0)
- **Role:** Fire EX-Daze Stun. Core F: EX/EX-Basic Daze +60%. Additional: Chain DMG +35% vs Stunned (2 stacks). Agent Enhancement v3.2 (live 2026-09-09); Potential Vision (3.2). Awakened Potential (separate): Armorer Laceration +12%, non-Armorer CRIT DMG +35%.
- **Discs:** King of the Summit 4 + Shockstar Disco 2 (Game8 best). Alt: Shockstar 4 + Swing Jazz 2.
- **Mains:** P4 CRIT Rate · P5 Fire DMG · P6 Impact. (Game8 text stresses ER for EX frequency but lists Impact only on P6 — tension flagged; Impact default, ER if EX uptime fails.)
- **Subs & targets:** CRIT DMG > CRIT Rate. CR ≥50% for King. Impact **166–190+** [Prydwen Endgame Stats; base × (1 + 18% P6 + 6% Shockstar 2pc [+18% Impact W-Engine])].
- **W-Engines:** Hellfire Gears (signature) > Chief Sidekick > Blazing Laurel > Ice-Jade Teapot > Precious Fossilized Core (F2P).
- **Skills:** Special > Core = Basic > Chain > Dodge = Assist.
- **Mindscape:** M1 5/5 (Daze +15%); M2 4/5 (+60 Energy); M6 3/5 (exact UNKNOWN).
- **Teams:** Rina + Claret (Plugboo); Lucia + Banyue (Rocketboo); Astra + Evelyn (Snap); Ben + Pyrois (Avocaboo).
- **Max-out:** Special 12 → Core F → King mains → CR to 50%+ → PV.
- **Mistakes:** King below 50% CR; ignoring v3.2 enhancement in old guides.

#### Qingyi — Electric Stun (S, CISRT, 1.1)
- **Role:** Electric Subjugation Stun. Core F: Subjugation +4% Stun DMG Multiplier per stack, cap 20 [80% max inference]; Finishing Move 5 stacks, Perfect Dodge →10, resets on Stun recovery. Additional: Impact >120 → +6 ATK/point, cap +600 [cap-point 220 Impact inference].
- **Discs:** Shockstar Disco 4 + Swing Jazz 2 (Game8 best). Alt: King of the Summit 4 + Swing 2 (CD buffs; CJK consensus King — present both, CR ≥50% decides).
- **Mains:** P4 CRIT Rate or CRIT DMG · P5 Electric DMG or PEN Ratio · P6 Impact.
- **Subs & targets:** CRIT Rate > CRIT DMG > ATK% > PEN. Impact 220 cap-point [inference]; panel Impact **169–193+** [Prydwen Endgame Stats; the upper bound assumes the Shockstar 2pc].
- **W-Engines:** Ice-Jade Teapot (signature) > The Restrained > Hellfire Gears > Steam Oven > Precious Fossilized Core (F2P) > Six Shooter.
- **Skills:** Core = Basic = Special > Dodge = Chain > Assist.
- **Mindscape:** M1 5/5 (DEF −15%, CR +20% vs target); M2 5/5 (Subjugation to 135%, Daze +15% at max); M6 4/5 (CD +100%, All RES −20%).
- **Teams:** Nicole + Billy (Sumoboo); Astra + Zhu Yuan (Resonaboo); Astra + Harumasa (Plugboo).
- **Max-out:** Core F → Basic/Special 12 → Shockstar/King mains → Impact toward 220 → CR rolls.
- **Mistakes:** Subjugation stacks reset on Stun recovery — re-stack before the next window; King below 50% CR.

#### Lighter — Fire Stun (S, Sons of Calydon, 1.3)
- **Role:** Fire/Ice Elation buffer-Stun. Core F: Accelerant — per 10 Morale, Impact +2%, cap +20%, 6s; Morale Burst Ice/Fire RES −15% 30s; Collapse Stun +3s. Additional: Elation +1.25% Ice/Fire DMG/stack, cap 20; Impact >170: +0.25%/stack per 10, total cap 75% [cap-point 270 Impact inference: 75% at 20 stacks needs 3.75%/stack = 100 Impact over 170].
- **Discs:** King of the Summit 4 + Swing Jazz 2. Alt: King 4 + Shockstar Disco 2.
- **Mains:** P4 CRIT Rate or CRIT DMG · P5 Fire DMG or ATK · P6 Impact.
- **Subs & targets:** CRIT DMG > CRIT Rate > ATK. Impact 270 cap-point [inference] — note 270 is an **in-combat** value: with an R1 signature the peak is ≈256, and reaching 270 needs total in-combat Impact bonuses ≥35.1% (high refinement). Panel Impact 170 (no Impact W-Engine) / 195 (with) [arithmetic]. CR ≥50% for King.
- **W-Engines:** Blazing Laurel (signature) > Ice-Jade Teapot > The Restrained > Steam Oven (F2P).
- **Skills:** Core = Special = Assist > Basic > Chain > Dodge.
- **Mindscape:** M1 4/5 (Collapse Stun +5s over base +3s; RES −10% more [25% total inference]); M2 5/5 (best stop: Collapse Stun DMG Mult +25%, Elation to 120%); M6 4/5.
- **Teams:** Astra + Evelyn (Snap); Soukaku + Ellen (Sharkboo); Lucy + Miyabi (Rocketboo); Lycaon + Hugo (Robin).
- **Max-out:** Core F → Special/Assist 12 → King mains → Impact toward 270 → CR 50%+.
- **Mistakes:** Elation stacks dropped between windows; non-Fire/Ice teams (Elation wasted).

#### Trigger — Electric Stun (S, Obol Squad, 1.6)
- **Role:** Off-field Aftershock Stun. Core F: Stun DMG Multiplier +35% (20→35), 5s, applies even if target not Stunned. Additional: CRIT Rate over 40% → +1.5% Aftershock Daze per 1%, cap 75% → **CR 90% cap-point (settled)**. M1 +20%.
- **Discs:** King of the Summit 4 + Woodpecker Electro 2 (default; CJK consensus + Kayco). Alts: Shadow Harmony 4 (Aftershock teams; JP alternative, Game8-report position), Shockstar Disco 4 (pure Daze). Game8's own Trigger disc position was not directly captured in gap-fill [UNKNOWN] — present King default with Shadow/Shockstar alts and the CR ≥50% condition.
- **Mains:** P4 CRIT Rate · P5 Electric DMG · P6 Impact.
- **Subs & targets:** CRIT Rate to **90%** > CRIT DMG > ATK%. Panel Impact **162–186+** [Prydwen Endgame Stats; 186 requires swapping to an Impact W-Engine — her signature is a CRIT engine].
- **W-Engines:** Spectral Gaze (signature) > Ice-Jade Teapot > Hellfire Gears > Precious Fossilized Core (F2P).
- **Skills:** Core = Special > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 complete at CR 90%; M1 Stun Mult +20% (strong); M2 Aftershock; M6 luxury.
- **Teams:** Soldier 0 - Anby + Astra (Knightboo); Seed + Orphie (Knightboo); Cissia + Astra.
- **Max-out:** Core F → Special 12 → King mains → CR to 90%.
- **Mistakes:** CR below 50% on King; Shadow 4pc without Aftershock partners.

#### Ju Fufu — Fire Stun (S, Yunkui Summit, 2.0)
- **Role:** Fire Might-stacking Stun/buffer. Core caps: CRIT Rate 50% / ATK 3,400 (settled thresholds). **3.4 Potential Vision enhancement live** (Special Program sourcing; effect values UNKNOWN — do not use beta numbers).
- **Discs:** King of the Summit 4 + Woodpecker Electro 2. Alt: Shockstar Disco 4 (pure Daze).
- **Mains:** P4 CRIT Rate · P5 Fire DMG · P6 Impact (ATK% if ATK 3,400 unmet).
- **Subs & targets:** CRIT Rate to **50%** and ATK to **3,400** (both caps) > CRIT DMG. Panel Impact **139–160+** [Prydwen Endgame Stats].
- **W-Engines:** Roaring Fur-nace (signature) > Hellfire Gears > Ice-Jade Teapot > Precious Fossilized Core (F2P).
- **Skills:** Core = Special > Basic > Chain > Assist > Dodge.
- **Mindscape:** M0 complete at caps; M1 Might comfort; M2 strong; M6 luxury. PV (3.4) values pending official text.
- **Teams:** Yixuan + Pan (Belion); Banyue + Lucia (Birkblick). Rupture cores.
- **Max-out:** Core F → Special 12 → King mains → CR 50% + ATK 3,400 → PV when values publish.
- **Mistakes:** ATK below 3,400 with P6 Impact (swap P6 ATK% until capped); quoting beta PV numbers.

#### Dialyn — Physical Stun (S, Krampus, 2.4)
- **Role:** Physical CR-converting Stun. Core F: CRIT Rate over 50% → +2 Impact per 1%, cap +100 (at 100% CR); Stun DMG Multiplier 30%; Malicious Complaint +2s Stun duration. (The +1.4/1% figure circulating in guides is the Core Lv.1 value — at Lv.1 the cap would be +70, never +100; do not use it.)
- **Discs:** King of the Summit 4 + Woodpecker Electro 2. Alt: King 4 + Swing Jazz 2 (Moonlight Lullaby 2 also for ER).
- **Mains:** P4 CRIT Rate · P5 Physical DMG · P6 Impact or Energy Regen.
- **Subs & targets:** CRIT Rate to **100%** (explicit Game8 target; full Core Impact buff — "not mandatory" but Graduated standard) > CRIT DMG > ATK. CR >50% also guarantees King 4pc extra buff.
- **W-Engines:** Yesterday Calls (signature) > Hellfire Gears > Steam Oven > Precious Fossilized Core (F2P).
- **Skills:** Core = Special > Basic > Chain > Dodge = Assist.
- **Mindscape:** M1 5/5 (All-Attribute RES ignore 15%); M2 5/5 (Stun DMG Mult +10% more; +15% DMG to afflicted); M6 4/5 (Aftertone 480% ATK EX DMG).
- **Teams:** Billy + Nicole (Bagboo); Sunna + Ye Shunguang (Sprout); Banyue + Lucia (Birkblick).
- **Max-out:** Core F → Special 12 → King mains → CR to 100%.
- **Mistakes:** CR 80% "close enough" (Impact conversion still scaling); P6 ER before CR caps.

#### Nangong Yu — Ether Stun (S, Angels of Delusion, 2.7)
- **Role:** Ether Anomaly-Stun hybrid; Vibrato/Abloom engine. Core F: Anomaly Proficiency +120; initial Anomaly Mastery over 110 → +1 Impact/point; A/B/C states (30s): Anomaly Buildup Rate +35%, Daze +20%, squad DMG +25%. Vibrato-clear Abloom by attribute (Ether 720% …) +25%/stack. Additional "Angel Captain" full text: summary-level only [NOT settled — do not quote precise values].
- **Discs:** Phaethon's Melody 4 + Freedom Blues 2. Alts: Freedom Blues 4 + Phaethon's 2 (Disorder); Phaethon's 4 + Shockstar Disco 2.
- **Mains:** P4 Anomaly Proficiency · P5 Ether DMG or PEN Ratio or ATK · P6 Anomaly Mastery.
- **Subs & targets:** AP > ATK% > ATK > PEN. AM >110 threshold (Core); total AM **173–211** [arithmetic: base AM 126 ×1.38 (P6 + Phaethon's 2pc) = 173 without signature; ×1.68 with signature +30% = 211]. AP sheet target UNKNOWN.
- **W-Engines:** Neon Fantasies (signature) > Hellfire Gears > The Simmering Pot > Steam Oven > The Restrained.
- **Skills:** Core = Basic = Special > Chain > Dodge = Assist.
- **Mindscape:** M1 5/5 (All-Attribute RES −18% 40s); M2 5/5 (Abloom +10%/stack; Stun DMG Mult +30%; Polarity Disorder 25%); M6 4/5 (Daze +50%; Abloom table).
- **Teams:** Piper + Nicole (Booressure); Aria + Sunna (Biggest Fan); Miyabi + Yuzuha (Baddieboo).
- **Max-out:** Core F → Basic/Special 12 → Phaethon's mains → AP rolls → AM 110+.
- **Mistakes:** Building her as pure Stun (AP/AM are the engine); quoting Angel Captain numbers as settled.

#### Norma Hollowell — Fire Stun (S, External Strategy Dept., 3.0)
- **Role:** Fire Sheer-converting Stun. Core (non-Fandom settled; Fandom scaling placeholders): initial CRIT Rate over 50% → CRIT DMG +1.7%/1% (cap 85%) and Daze +0.8%/1% (cap 40%) [caps at 100% CR inference]. Sheer→ATK: 1.25 ATK per 1 Sheer Force, cap 1,200 ATK. Additional: Tech Divide +3% Stun DMG Mult/stack (cap 10), Stun +2s; En-Nah Barrage squad DMG +20%. Beta values (0.9%/81%, 2.25%/90%) superseded — never use.
- **Discs:** King of the Summit 4 + Woodpecker Electro 2 (3★). Alt: King 4 + Swing Jazz 2 (if CR maxed without Woodpecker).
- **Mains:** P4 CRIT Rate · P5 Fire DMG or ATK · P6 Impact or Energy Regen.
- **Subs & targets:** CRIT Rate to **100%** [cap-point inference] > CRIT DMG > ATK. No explicit sheet target.
- **W-Engines:** Chief Sidekick (signature) > Hellfire Gears > Roaring Fur-nace > Steam Oven.
- **Skills:** Core = Special > Chain > Assist > Basic > Dodge.
- **Mindscape:** M1 5/5 (missile bay 12s, All-Attribute RES −15% 15s); M2 4/5 (Stun DMG Mult/stack 3%→6%, max 10; Hat Trick +25 Energy); M6 3/5 (missiles 200% ATK Ult DMG; warhead Daze/DMG +30%).
- **Teams:** Evelyn + Astra (Snap); Starlight Billy + Lucia (Miss Esme); Rina + Claret (Ultra Jake); Pyrois + Nicole (Knightboo, F2P).
- **Max-out:** Core F → Special 12 → King mains → CR to 100%.
- **Mistakes:** Beta Core numbers; CR 50% treated as the goal (it is the floor). (Game8 page base stats are TBD — ignore its profile block.)

#### Roxy Ifrita Pryce — Wind Stun (S, Flint Workshop, 3.2)
- **Role:** Wind ER-converting Stun/buffer. Core rates: 1 Wind Energy per 25 Energy (cap 3); initial ER over 1.2 → +5 ATK and +0.4 Impact per 0.01 ER; per 1% CRIT Rate: non-Armorer CRIT DMG +0.4%, Armorer Laceration +0.2%; 50s. Caps (non-Fandom settled): ATK 960, Impact 76.8 [ER cap-point 3.12 inference: 192 steps]. Additional: squad Stun DMG Mult +30%, Stun +2s, EX Anomaly Buildup +30% 50s.
- **Discs:** Swing Jazz 4 + Woodpecker Electro 2. Alts: Astral Voice 4 + Swing 2; King of the Summit 4 + Moonlight Lullaby 2 (best for Attack/Rupture where CD buff matters); Bloodwing Nocturne 4 (3.4: squad Sharp DMG +8% at CR ≥50% — Armorer-team option, still settling); Swing 2 + Moonlight 2 + Woodpecker 2. Sets 1/2/4 suit Armorer teams.
- **Mains:** P4 CRIT Rate · P5 PEN Ratio or Wind DMG or ATK% · P6 Energy Regen.
- **Subs & targets:** CRIT Rate > CRIT DMG > ATK%. ER ≥1.2 initial floor; ER conversion caps at **3.12** [inference: 192 steps × 0.01 over 1.2; 192 = 960/5 = 76.8/0.4].
- **W-Engines:** Crimson Moon Casket (signature) > Hellfire Gears > Steam Oven.
- **Skills:** Core = Special > Assist > Chain > Dodge > Basic.
- **Mindscape:** M1 5/5 (All-Attribute RES −15% 50s; own CD +40%); M2 4/5 (Stun DMG Mult +30%); M6 3/5 (Wind RES ignore 15%; Giant Windstorm 250%, Daze +20%).
- **Teams:** Claret + Rina (Ultra Jake); Pyrois + Nicole (Booressure). Armorer pairing is her premium slot.
- **Max-out:** Core F → Special 12 → Swing mains → CR rolls → ER floor check.
- **Mistakes:** EnjoyGM pre-live numbers (20 Energy, caps 1,152/77 — unreliable); King 4pc by default (Swing is her best).

#### Anby Demara — Electric Stun (A, Cunning Hares, 1.0)
- **Role:** Electric Basic-Daze Stun. Core F: extra Daze +64% (32→64). Additional: Dodge Counter +7.2 Energy (5s CD).
- **Discs:** Shockstar Disco 4 + Swing Jazz 2 (Game8 best). Alt: King of the Summit 4 + Swing 2.
- **Mains:** P4 CRIT Rate or CRIT DMG · P5 Electric DMG · P6 Impact%.
- **Subs & targets:** CRIT DMG > CRIT Rate > ATK% > flat ATK. Panel Impact **169–190+** [Prydwen Endgame Stats; base × (1 + 18% P6 + 6% Shockstar 2pc [+18% Impact W-Engine])].
- **W-Engines:** The Restrained > Hellfire Gears > Steam Oven > Precious Fossilized Core (F2P) > Demara Battery Mark II (signature) > Vortex - Arrow.
- **Skills:** Core = Basic = Special > Chain > Dodge = Assist.
- **Mindscape:** M1 3/5 (Energy Gen Rate +12%); M2 5/5 (Thunderbolt vs Stunned +30%; EX Daze +10% vs non-Stunned); M6 5/5 (exact numbers UNKNOWN).
- **Teams:** Nicole + Billy (Electroboo); Astra + Harumasa (Plugboo).
- **Max-out:** Core/Basic/Special 12 → Shockstar mains → CR rolls.
- **Mistakes:** Confusing her with Soldier 0 - Anby (different Agent, different build).

#### Pulchra Fellini — Physical Stun (A, Sons of Calydon, 1.6)
- **Role:** Physical Aftershock Stun. Core F: Daze +30% in Hunter's Gait (6s). Additional: Binding Trap 15s, Aftershock DMG **+30%** (Fandom; Game8's 15% is wrong — adopt 30%).
- **Discs:** King of the Summit 4 + Shockstar Disco 2 (Game8 best). Alt: King 4 + Shadow Harmony 2.
- **Mains:** P4 CRIT Rate · P5 Physical DMG · P6 Impact.
- **Subs & targets:** CRIT DMG > CRIT Rate > ATK. CR ≥50% for King. Sheet target UNKNOWN.
- **W-Engines:** Box Cutter (signature) > Hellfire Gears > Six Shooter > Precious Fossilized Core (F2P).
- **Skills:** Core = Special = Chain > Assist > Basic = Dodge.
- **Mindscape:** M1 4/5 (CR +10% vs Binding Trap); M2 3/5 (ATK +10% in Hunter's Gait); M6 5/5 (Additional buff extends to all DMG types; needed for non-Aftershock viability; exact numbers UNKNOWN).
- **Teams:** Nicole + Corin (Booressure); Yixuan + Lucia (Belion); Astra + Soldier 0 - Anby (Knightboo).
- **Max-out:** Core/Special/Chain 12 → King mains → CR 50%+.
- **Mistakes:** Quoting Binding Trap 15%; M0 in non-Aftershock teams without noting the M6 caveat.

### 5.3 Anomaly

#### Grace Howard — Electric Anomaly (S, Belobog, 1.0)
- **Role:** Electric Shock applier; off-field Anomaly engine. Potential Vision (2.5): Steel Symphony — from node 2, consuming Zap grants Enhanced Zap (Electric DMG +10%→25% by node); Pulse: Ult grants 25 Pulse stacks, gaining Zap consumes Pulse 1:1, and after 8 Pulse consumed the next grenade becomes a Pulse Grenade triggering Abloom (560/280/700/50/70/28% by attribute). That is ≈3 Ablooms per Ult (25÷8); a Cycle Special can add 25 more Pulse — the count depends on rotation, not a fixed 4.
- **Discs:** Thunder Metal 4 + Freedom Blues 2 (Prydwen line). Alts: Freedom Blues 4 + Thunder 2; Chaos Jazz 4 (off-field rotations).
- **Mains:** P4 Anomaly Proficiency · P5 Electric DMG · P6 Anomaly Mastery.
- **Subs & targets:** AP **350–400+**, AM **150–190+** [Prydwen-line single evidence] > ATK% > PEN.
- **W-Engines:** Fusion Compiler > Electro Lip Gloss > Weeping Gemini (F2P) > Rainforest Gourmet.
- **Skills:** Special = Core > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 fine; M1 Shock uptime; M2 damage; PV (2.5) first.
- **Teams:** Anton + Rina (Plugboo); Qingyi + Anton (Plugboo); Jane + Seth.
- **Max-out:** Special/Core 12 → Thunder mains → AP/AM targets → PV.
- **Mistakes:** On-field Grace rotations (she is an applier); CRIT subs.

#### Jane Doe — Physical Anomaly (S, CISRT, 1.1)
- **Role:** Physical Assault DPS with crit-converted Passion. Core F: Passion Assault base CRIT Rate 40%, CRIT DMG 50%; +0.16% CR per AP point; Passion: +25% Physical Anomaly Buildup, ATK +2 per AP over 120, cap 600 [AP 420 cap-point inference]. Additional: +20% Physical Anomaly Buildup, +15% more vs afflicted. Potential Vision (3.1): Lethal Dance Assault CD +10→30% by level (80% total max).
- **Discs:** Fanged Metal 4 + Freedom Blues 2. Alt: Physical rainbow (Fanged 2 + Freedom 2 + Woodpecker 2) transitional.
- **Mains:** P4 Anomaly Proficiency · P5 Physical DMG · P6 Anomaly Mastery.
- **Subs & targets:** AP **375** [inference: 40 + 0.16×375 = 100% Passion CRIT Rate] to **420** [cap-point inference: 120 + 600/2] > ATK% > PEN. AM floor **192** [floor value: Core F base AM 148 ×1.3 with P6 AM = 192.4 — an equipment floor, not a threshold]. CRIT subs feed Passion crit only via AP conversion — AP first.
- **W-Engines:** Sharpened Stinger > Fusion Compiler > Electro Lip Gloss > Weeping Gemini (F2P).
- **Skills:** Special = Core > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 complete; M1 Passion uptime; M2 Assault damage; PV (3.1) strong.
- **Teams:** Burnice + Seth (Robin); Vivian + Seth; Yuzuha + Alice.
- **Max-out:** Special/Core 12 → Fanged mains → AP to 420 → PV.
- **Mistakes:** CRIT Rate subs (Passion crit comes from AP); AP past 420 treated as mandatory (cap-point, not floor).

#### Burnice White — Fire Anomaly (S, Sons of Calydon, 1.2)
- **Role:** Fire Afterburn applier; off-field Burn engine. Potential Vision (2.5): at initial Energy Regen ≥1.8, each +0.1 ER adds Anomaly Mastery +1→2.5 and DMG +1→2% (node scaling), capped at AM +25 / DMG +20%; Afterburn interval 1.5s→1.35s. The 300 AP cap is unchanged.
- **Discs:** Chaos Jazz 4 + Freedom Blues 2. Alt: Freedom Blues 4 + Chaos 2 (on-field variants).
- **Mains:** P4 Anomaly Proficiency · P5 Fire DMG · P6 Anomaly Mastery.
- **Subs & targets:** AP to **300** (Afterburn hard cap — settled; AP 350–400 is a reachable value that only feeds Burn/Disorder body damage, not a requirement) > ATK% > PEN. AM floor **153** [floor value: base AM 118 ×1.3 with P6 AM = 153.4].
- **W-Engines:** Flamemaker Shaker > Fusion Compiler > Electro Lip Gloss > Weeping Gemini (F2P).
- **Skills:** Special = Core > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 complete at AP 300; M1 Afterburn comfort; M2 damage; PV first.
- **Teams:** Jane + Lucy (Rocketboo); Soldier 11 + Lucy (Rocketboo); Miyabi + Yanagi.
- **Max-out:** Special/Core 12 → Chaos mains → AP to 300 → PV.
- **Mistakes:** AP past 300 treated as required (300 caps Afterburn); on-field Burnice (Afterburn is off-field value).

#### Tsukishiro Yanagi — Electric Anomaly (S, Section 6, 1.3)
- **Role:** Electric Polarity Disorder DPS. Core F: Disorder DMG multiplier 250% (125→250), Electric DMG +20% 15s after EX. Polarity Disorder: 15% of original Disorder DMG + **725% of AP** (725 constant; GameLeap 730% is rounded/outdated, Lootbar 32% is beta — Fandom preferred). Additional: +45% Electric Anomaly Buildup 8s after stance switch.
- **Discs:** Chaos Jazz 4 + Thunder Metal 2. Alts: Freedom Blues 4 (Disorder support rotations); Feathered Fate 4 (switch-in AP +50 helps reach Timeweaver's 375 — but its +15% Anomaly DMG is Lumiflux-only and the +50 needs switch-in refresh; not a zero-maintenance option).
- **Mains:** P4 Anomaly Proficiency · P5 Electric DMG · P6 Anomaly Mastery.
- **Subs & targets:** AP > ATK% > PEN. Polarity scales off AP — AP is the damage stat. With Timeweaver: AP ≥**375** activates Disorder DMG +25% (R5 35%); in-combat AP counts the Special-hit +75, so panel AP can sit lower.
- **W-Engines:** Timeweaver > Fusion Compiler > Electro Lip Gloss > Weeping Gemini (F2P).
- **Skills:** Special = Core > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 complete; M1 stance comfort; M2 Polarity damage; M6 luxury.
- **Teams:** Miyabi + Soukaku (Agent Gulliver); Rina + Miyabi (Plugboo).
- **Max-out:** Special/Core 12 → Chaos mains → AP rolls.
- **Mistakes:** Quoting 730%/32% Polarity figures; Feathered Fate sold as zero-maintenance (it needs switch-in refresh and its DMG bonus is Lumiflux-only); no Disorder partner (Polarity needs Disorder procs).

#### Hoshimi Miyabi — Frost Anomaly (S, Section 6, 1.4)
- **Role:** Frost crit-Anomaly DPS; Shimotsuki burst. Core F: Frostburn-Break 1500% ATK Frost DMG (750→1500); Frostburn Anomaly Buildup taken +20%; Frost Buildup Rate +100%×CRIT Rate, cap +80%. Additional: Shimotsuki DMG +60%; Disorder → next Shimotsuki ignores 30% Ice RES.
- **Discs:** Branch & Blade Song 4 + Woodpecker Electro 2. The 4pc needs AM ≥115. CJK variant: Puffer 2 + P5 PEN (32% PEN pattern) in ATK-buff-heavy teams [community pattern; Ice DMG remains the default].
- **Mains:** P4 CRIT Rate · P5 Ice DMG (PEN Ratio on the CJK 32% PEN variant) · P6 ATK% (AM% only if AM 115 unmet without it).
- **Subs & targets:** CRIT Rate to **80% panel** (100% in-combat) > CRIT DMG > ATK%. AM ≥115 gate — her base AM is 116, so the gate is met natively before discs. CR converts to buildup — CR is both crit and Anomaly stat here. AP 240 is a guide value with no mechanic basis (Frostburn-Break scales off ATK; base AP is 238) — do not present it as a requirement.
- **W-Engines:** Hailstorm Shrine > Fusion Compiler > Electro Lip Gloss > Weeping Gemini (F2P).
- **Skills:** Basic = Core > Special > Chain > Dodge > Assist.
- **Mindscape:** M0 complete at targets; M1 Fallen Frost comfort; M2 strong; M6 luxury.
- **Teams:** Yanagi + Soukaku (Agent Gulliver); Yuzuha + Nangong Yu (Baddieboo); Vivian + Yuzuha.
- **Max-out:** Core F → Basic 12 → Branch mains → CR 80% + AM 115 → CD rolls.
- **Mistakes:** P6 AM% by default (ATK% once 115 met); panel CR 100% (wastes in-combat sources).

#### Vivian Banshee — Ether Anomaly (S, Mockingbird, 1.7)
- **Role:** Ether Abloom/Prophecy DPS. Core F Abloom (% of original Anomaly DMG per 10 AP): Ether 6.15, Electric 3.2, Fire 8, Physical 0.75, Ice 1.08, Wind 0.32. Prophecy: 55% ATK Ether DMG/0.55s. Additional: Corruption/Disorder DMG +12%. **3.4 Potential Vision enhancement live** (Special Program sourcing; values UNKNOWN — beta numbers rejected).
- **Discs:** Phaethon's Melody 4 + Chaotic Jazz 2 (Game8 current, updated after the 3.4 enhancement). Alts: Shining Aria 4 (pre-3.4 default); Chaos Jazz 4 (off-field rotations).
- **Mains:** P4 Anomaly Proficiency · P5 Ether DMG · P6 Anomaly Mastery.
- **Subs & targets:** AP **380–450** [graduation range; Abloom scales per 10 AP with no cap] > ATK% > PEN. AM floor **198** [floor value: base AM 144 ×1.38 (Phaethon's 2pc 8% + P6 30%) = 198.7].
- **W-Engines:** Flight of Fancy > Fusion Compiler > Electro Lip Gloss > Weeping Gemini (F2P).
- **Skills:** Special = Core > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 complete; M1 Prophecy comfort; M2 Abloom; PV (3.4) pending values.
- **Teams:** Jane + Seth (Robin); Hugo + Lycaon; Miyabi + Yuzuha.
- **Max-out:** Special/Core 12 → Phaethon's mains → AP rolls → PV when values publish.
- **Mistakes:** Quoting beta PV numbers (+21%/+15% — beta-contaminated, §8.4); AP treated as capped (Vivian's Abloom is per-10-AP scaling).

#### Alice Thymefield — Physical Anomaly (S, Spook Shack, 2.1)
- **Role:** Physical Assault DPS; Blade Etiquette states. AM ≥140 converts: +1.6 AP per AM above 140; Disorder during Physical Anomaly +18%/s, max +180%.
- **Discs:** Fanged Metal 4 + Phaethon's Melody 2. Alt: Freedom Blues 4 + Phaethon's 2.
- **Mains:** P4 Anomaly Proficiency · P5 Physical DMG or PEN Ratio · P6 Anomaly Mastery.
- **Subs & targets:** AM to **140** (settled breakpoint; AM past 140 still converts to AP) > AP > ATK% > PEN. AM floor **184** [floor value: base AM 142 ×1.3 with P6 AM = 184.6; with signature, in-combat AM reaches 244].
- **W-Engines:** Practiced Perfection > Fusion Compiler > Electro Lip Gloss > Weeping Gemini (F2P). Signature outvalues Mindscapes.
- **Skills:** Core = Basic > Special > Chain > Dodge > Assist.
- **Mindscape:** M1 DEF −20% 30s; M2 Polarized Assault + 1,000 Decibels start; M6 Victory State 3,300% AP guaranteed CRIT.
- **Teams:** Corin + Nicole (Luckyboo); Velina + Remielle (Ariel); Yuzuha + Vivian (Robin).
- **Max-out:** Core F → Basic 12 → Fanged mains → AM 140 → AP rolls.
- **Mistakes:** AM below 140 with AP stacking (buildup starves); P6 ATK% before AM caps.

#### Aria — Ether Anomaly (S, Angels of Delusion, 2.6)
- **Role:** Ether Abloom DPS (AM-scaled). Core F: AP +90 (45→90 — the +45 figure is Lv.1). Abloom Core F (% per 10 initial AM): Ether 27.5, Electric 14.3, Fire 35.7, Physical 2.5, Ice 3.6, Wind 1.4; +50% vs Stunned. (LDShop's table without Wind is outdated/beta.)
- **Discs:** Shining Aria 4 + Phaethon's Melody 2. Alt: Phaethon's Melody 4 (team Ether).
- **Mains:** P4 Anomaly Proficiency · P5 Ether DMG · P6 Anomaly Mastery.
- **Subs & targets:** AM (Abloom scales per 10 AM) > AP > ATK%. Sheet target UNKNOWN.
- **W-Engines:** Angel in the Shell (AM 12→30%) > Fusion Compiler > Electro Lip Gloss > Weeping Gemini (F2P).
- **Skills:** Special = Core > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 complete; M1 Abloom comfort; M2 damage; M6 luxury.
- **Teams:** Sunna + Nangong Yu (Biggest Fan); Yuzuha + Sunna (Biggest Fan).
- **Max-out:** Special/Core 12 → Shining mains → AM/AP rolls.
- **Mistakes:** Quoting Core AP +45 as final (it is Lv.1); AP-first builds (AM scales her Abloom).

#### Promeia — Ice Anomaly (S, Krampus, 2.8)
- **Role:** Ice Abloom DPS. Initial AM over 150: +1.5 AP/point + squad Abloom DMG +0.35%/point (no cap stated). Presumption of Guilt: squad Abloom ignores 40% DEF. Trial Abloom 330%→635% (Core F).
- **Discs:** Notes From the Chained 4 + Phaethon's Melody 2 (Abloom → AP +48; Freeze → Anomaly/Disorder DMG +16%). Alt: Notes 4 + Freedom Blues 2.
- **Mains:** P4 Anomaly Proficiency · P5 Ice DMG · P6 Anomaly Mastery.
- **Subs & targets:** AM stacking (AM ~236 → +129 AP/+30% squad Abloom [inference; W-Engine AM% contribution UNKNOWN]) > AP > ATK%.
- **W-Engines:** Frostfall Sickle (AM 12→30%) > Fusion Compiler > Electro Lip Gloss > Weeping Gemini (F2P).
- **Skills:** Core = Special > Basic > Chain > Dodge > Assist.
- **Mindscape:** M1 ★5 (DEF ignore →60%); M2 ★4.
- **Teams:** Velina + Yuzuha (Ultra Jake); Nicole + Soukaku (Knightboo, F2P).
- **Max-out:** Core/Special 12 → Notes mains → AM stacking → AP rolls.
- **Mistakes:** CRIT subs; treating her as Ellen (different stat engine); AM 150 treated as a cap (conversion continues).

#### Velina — Wind Anomaly (S, External Strategy Dept., 3.0)
- **Role:** Wind ER-converting Anomaly DPS. ER over 1.2 → +0.21% DMG/0.01 (cap +35%) and +0.5 AM/0.01 (cap +84) [cap-points ER 2.87/2.88 inference]. Vortex +90%→159% (Core F); cyclone Abloom 145/255%; Ult Abloom 680%.
- **Discs:** Wuthering Salon 4 + Swing Jazz 2 (Wind DMG 2pc; EX → AP stacks; Windswept DMG +18%; Swing feeds ER). Alt: Wuthering 4 + Moonlight Lullaby 2.
- **Mains:** P4 Anomaly Proficiency · P5 Wind DMG · P6 Energy Regen.
- **Subs & targets:** AP > ATK%. ER toward ~2.87 [cap-point inference].
- **W-Engines:** Joyau Dore > Flamemaker Shaker > Fusion Compiler > Rainforest Gourmet > Electro Lip Gloss.
- **Skills:** Core = Special > Chain > Assist > Dodge > Basic.
- **Mindscape:** M1 ignores 20% RES ★5; M2 ★4.
- **Teams:** Remielle + Phoenix (Ultra Jake); Nicole + Anby (Knightboo, F2P).
- **Max-out:** Core/Special 12 → Wuthering mains → ER cap-point → AP rolls.
- **Mistakes:** P6 Anomaly Mastery (ER is her conversion stat); P5 Physical DMG (Wind has its own P5).

#### Remielle Dan — Lumiflux Anomaly (S, Covenant of Dayat, 3.1)
- **Role:** Lumiflux triple-Anomaly buffer-DPS; Attribute Flux inherits the following Agent's attribute. ATK 4,000 caps her 40% squad-ATK buff at 1,600. Refringe Coefficient 0.02% of AP (+10% with 3-Anomaly squad); Luminize +0.1%→0.2% of AP (Core F).
- **Discs:** Feathered Fate 4 + Freedom Blues 2 (AP +30 2pc; switch-in AP +50; Lumiflux → Attribute Anomaly DMG +15%). Alt: Feathered Fate 4 + Hormone Punk 2.
- **Mains:** P4 ATK% or Anomaly Proficiency · **P5 ATK%** (no Lumiflux DMG% P5 exists — settled) · P6 ATK%.
- **Subs & targets:** ATK to **4,000** (Game8 explicit) > ATK% > AP > PEN.
- **W-Engines:** Ode of Resurrected Wings > Flamemaker Shaker > Fusion Compiler > Weeping Gemini (F2P).
- **Skills:** Core = Basic = Special > Chain > Dodge > Assist.
- **Mindscape:** M1 ★5; M2 ★5 best stop.
- **Teams:** Phoenix + Velina (Ariel) — triple-Anomaly cores; Flux attribute follows team order.
- **Max-out:** Core/Basic/Special 12 → Feathered mains → ATK 4,000 → AP rolls.
- **Mistakes:** Searching for a Lumiflux P5 (does not exist); P6 Anomaly Mastery (ATK% is her P6); Flux attribute ignored in team order.

#### Phoenix Reffaella — Fire Anomaly (S, Krampus, 3.3)
- **Role:** Fire Anomaly DPS/buffer; AM converts to squad CRIT.
- **Discs:** Chaos Jazz 4 + Freedom Blues 2. Alts: Freedom Blues 4 (AM stacking); Feathered Fate 4 fallback when sub-stats are weak [single-line].
- **Mains:** P4 Anomaly Proficiency · P5 Fire DMG · P6 Anomaly Mastery.
- **Subs & targets:** AM to **255** (= 100% squad CRIT, settled cap-point) > AP > ATK%.
- **W-Engines:** Plume of Rebirth (AM 12→30%) > Fusion Compiler > Electro Lip Gloss > Weeping Gemini (F2P).
- **Skills:** Special = Core > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 complete at AM 255; M1 comfort; M2 damage; M6 luxury.
- **Teams:** Burnice + Lucy (Rocketboo); Miyabi + Yuzuha (crit-fed cores).
- **Max-out:** Special/Core 12 → Chaos mains → AM 255 → AP rolls.
- **Mistakes:** AM past 255 (squad CRIT capped); AP-first before AM caps.

#### Piper Wheel — Physical Anomaly (A, Sons of Calydon, 1.0)
- **Role:** Physical spin-to-win Anomaly DPS.
- **Discs:** Fanged Metal 4 + Freedom Blues 2. Alt: Freedom Blues 4 (support rotations).
- **Mains:** P4 Anomaly Proficiency · P5 Physical DMG · P6 Anomaly Mastery.
- **Subs & targets:** AP > ATK% > PEN. Sheet target UNKNOWN.
- **W-Engines:** Roaring Ride (signature) > Fusion Compiler > Electro Lip Gloss > Weeping Gemini (F2P).
- **Skills:** Special = Core > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 fine; M1 spin comfort; M2 damage; M6 burst.
- **Teams:** Nangong Yu + Nicole (Booressure); Lucy + Burnice (Rocketboo).
- **Max-out:** Special/Core 12 → Fanged mains → AP rolls.
- **Mistakes:** Short spins (Assault buildup needs sustained spin).

### 5.4 Support

#### Alexandrina "Rina" Sebastiane — Electric Support (S, Victoria Housekeeping, 1.0)
- **Role:** PEN buffer. Core F: PEN buff = 25% of PEN Ratio + 12%, cap 30% [cap-point 72% PEN Ratio inference: (30−12)/0.25]. Potential caps 576 ATK / 468 DEF as stated (do not reconcile to one PEN value). Potential Vision (3.1).
- **Discs:** Moonlight Lullaby 4 + Puffer Electro 2. Alt: Swing Jazz 4 + Puffer 2.
- **Mains:** P4 Anomaly Proficiency · P5 PEN Ratio · P6 Anomaly Mastery or Energy Regen.
- **Subs & targets:** AP > PEN > ATK%. PEN Ratio **72%** cap-point [inference], composed as: Core 14.4 + P5 PEN Ratio 24 + Weeping Cradle 24 + Puffer Electro 2pc 8 + Awakening 1.6 (the 1.6% applies in-combat only — the panel shows 70.4%). The +8% PEN 2pc is Puffer Electro; Woodpecker 2pc is CRIT Rate +8% — a common mislabel.
- **W-Engines:** Weeping Cradle (PEN 9.6→24%) > Unfettered Game Ball > Slice of Time > Reverb - Mark II/III (F2P).
- **Skills:** Core = Special > Chain > Basic > Dodge = Assist.
- **Mindscape:** M1 5/5 (Core buff to 130%); M2 2/5 (Game8 duration text internally inconsistent 18s vs 12s — flag, do not quote); M6 4/5 (squad Electric DMG +15%). PV (3.1) first.
- **Teams:** Anby + Billy (Avocaboo); Claret + Norma (Ultra Jake); Miyabi + Yanagi (Plugboo).
- **Max-out:** Core F → Special 12 → Moonlight mains → PEN toward 72% → AP rolls → PV.
- **Mistakes:** ATK stacking (PEN is the buff stat); quoting M2 durations.

#### Astra Yao — Ether Support (S, Stars of Lyra, 1.5)
- **Role:** Premier ATK buffer. Core F: ATK buff 35% of initial ATK, cap 1,200, 20s extendable to 30s [cap-point ≈3,429 ATK inference: 1200/0.35].
- **Discs:** Astral Voice 4 + Swing Jazz 2. Alt: Moonlight Lullaby 4 (ER rotations).
- **Mains:** P4 ATK% · P5 ATK% · P6 Energy Regen (ATK% if cap unmet).
- **Subs & targets:** ATK% > flat ATK > CRIT (minor). ATK **3,429** cap-point [inference: 1,200 ÷ 0.35 = 3,428.6].
- **W-Engines:** Elegant Vanity > Kaboom the Cannon > Slice of Time > Reverb - Mark III (F2P).
- **Skills:** Core = Special > Chain > Assist > Basic > Dodge.
- **Mindscape:** M0 complete; M1 buff comfort; M2 strong; M6 luxury.
- **Teams:** Evelyn + Lighter (Snap); Zhu Yuan + Qingyi (Resonaboo); Ellen + Lycaon (Sharkboo). Fits nearly every Attack core.
- **Max-out:** Core F → Special 12 → Astral mains → ATK to cap-point.
- **Mistakes:** P6 ER before ATK cap-point; Astral 4pc without Quick Assist rotations.

#### Ukinami Yuzuha — Physical Support (S, Spook Shack, 2.1)
- **Role:** Anomaly buffer. Core caps: ATK 3,000 / Anomaly Mastery 200 (settled thresholds).
- **Discs:** Moonlight Lullaby 4 + Freedom Blues 2 (Game8 #1; Prydwen line also Moonlight). Alt: Astral Voice 4 (when Moonlight is occupied by another Support).
- **Mains:** P4 ATK% · P5 ATK% · P6 Anomaly Mastery (ATK% if ATK 3,000 unmet).
- **Subs & targets:** ATK to **3,000** and AM to **200** (both caps) > AP.
- **W-Engines:** Metanukimorphosis > Kaboom the Cannon > Slice of Time > Reverb - Mark III (F2P).
- **Skills:** Core = Special > Assist > Chain > Basic > Dodge.
- **Mindscape:** M0 complete at caps; M1 comfort; M2 Anomaly damage; M6 luxury.
- **Teams:** Miyabi + Vivian; Alice + Vivian (Robin); Aria + Sunna (Biggest Fan).
- **Max-out:** Core F → Special 12 → Moonlight mains → ATK 3,000 + AM 200.
- **Mistakes:** AM below 200 with ATK stacking (both caps gate the buff).

#### Lucia Elowen — Ether Support (S, Spook Shack, 2.3)
- **Role:** HP-scaling Sheer buffer/healer. Core F: Nursery Rhyme +20% DMG (10→20 by Core level — the +10% figure is Lv.1; graduated value +20%), 12s. Darkbreaker: +12 Sheer base, max additional Sheer 900 at EX Lv.12, reached at 24,000 initial Max HP, 20s [per-200-HP rate 7.4 inference]. Harmony additional DMG 70% Max HP at Lv.12. Heal: 1.60% Max HP/s at Ult Lv.12. Additional: Darkbreaker +30% CRIT DMG.
- **Discs:** Moonlight Lullaby 4 + Yunkui Tales 2 (both evidence lines rank Moonlight #1). Alt: Astral Voice 4 (Quick-Assist rotations).
- **Mains:** P4 HP% · P5 HP% · P6 HP% (ER if EX uptime fails).
- **Subs & targets:** HP to **24,000** (Darkbreaker cap) > HP% > flat HP.
- **W-Engines:** Dreamlit Hearth > Kaboom the Cannon > Slice of Time > Reverb - Mark III (F2P).
- **Skills:** Core = Special > Assist > Chain > Basic > Dodge.
- **Mindscape:** M0 complete at HP 24,000; M1 heal comfort; M2 Sheer; M6 luxury.
- **Teams:** Yixuan + Ju Fufu (Belion); Banyue + Dialyn (Birkblick); Starlight Billy + Norma (Miss Esme). Rupture cores.
- **Max-out:** Core F → Special 12 → Moonlight mains → HP 24,000.
- **Mistakes:** Quoting Nursery +10% as final; ATK stacking (HP is the stat).

#### Sunna — Physical Support (S, Angels of Delusion, 2.6)
- **Role:** ATK buffer + Cat's Gaze striker. Core F: ATK buff 30% of initial ATK, cap 1,050 → needs **3,500 initial ATK** (explicit Game8 target). Cat's Gaze (12s): Attack hit 300% of triggerer ATK; Anomaly hit 480%, guaranteed CRIT +150% CD. Ult heal 2,950 HP squad at Lv.12 [non-Fandom corroborated; Fandom placeholder]. Additional: +30% Stun DMG Mult under Ether Veil: Delusion Reprise, 40s.
- **Discs:** Moonlight Lullaby 4 + Astral Voice 2 (Hormone Punk 2 also named top 2pc). Alt: Moonlight 4 + Swing Jazz 2 (if Core ATK cap reached).
- **Mains:** P4 ATK% · P5 ATK% · P6 Energy Regen or ATK%.
- **Subs & targets:** ATK to **3,500** > CRIT Rate > CRIT DMG (Cat's Gaze crits).
- **W-Engines:** Thoughtbop (signature) > Weeping Cradle > Kaboom the Cannon.
- **Skills:** Core = Special > Chain > Assist > Basic = Dodge.
- **Mindscape:** M1 5/5 (best stop; DEF −7% ×3); M2 4/5; M6 4/5 (guaranteed CRIT; CD +0.03% of initial ATK, cap 105%).
- **Teams:** Billy + Anby (Sumoboo); Ye Shunguang + Dialyn (Sprout); Aria + Yuzuha (Biggest Fan).
- **Max-out:** Core F → Special 12 → Moonlight mains → ATK 3,500 → CRIT rolls.
- **Mistakes:** ATK below 3,500 with P6 ER; ignoring Cat's Gaze CRIT value at M6.

#### Nicole Demara — Ether Support (A, Cunning Hares, 1.0)
- **Role:** DEF-shred debuffer. Core F: DEF reduction 40% (20→40), 3.5s. Additional: Ether DMG taken +25% vs debuffed, 3.5s.
- **Discs:** **Contested — present both.** Moonlight Lullaby 4 + Chaotic Metal 2 (Prydwen line #1) vs Swing Jazz 4 + Chaotic Metal 2 (Game8 #1). Alts: Chaotic Metal 4 + Swing 2; Freedom Blues 4 + Hormone Punk 2.
- **Mains:** P4 Anomaly Proficiency · P5 Ether DMG · P6 Energy Regen.
- **Subs & targets:** AP only (Game8). No build target [UNKNOWN]; ER uptime for debuff refresh is the practical goal.
- **W-Engines:** The Vault (signature) > Unfettered Game Ball > Slice of Time > Reverb - Mark II/III (F2P).
- **Skills:** Core = Special > Assist > Chain > Basic = Dodge.
- **Mindscape:** M1 5/5; M2 3/5; M6 5/5 (CR +1.5%/stack, max 10 — Game8 rating text "11.50%" is an arithmetic error; effect value 15%).
- **Teams:** Anby + Billy (Avocaboo); Zhu Yuan + Qingyi (Resonaboo); Pyrois + Roxy (Booressure).
- **Max-out:** Core/Special 12 → Moonlight or Swing mains (by evidence line) → AP rolls → ER check.
- **Mistakes:** Quoting M6 11.50%; ATK stacking (AP/ER are her stats).

#### Luciana "Lucy" de Montefio — Fire Support (A, Sons of Calydon, 1.0)
- **Role:** ATK buffer via Boars. Cheer On! at Special Lv.12: ATK +22.6% of initial ATK + 88 flat, cap 600 [cap-point 2,266 ATK inference: (600−88)/0.226]. Cap-points by skill level: Lv.16 1,923 · Lv.15 2,000 · Lv.12 2,266 · Lv.10 2,477 · Lv.8 2,722 [strict arithmetic]. Game8's 13.8% + 44 is a lower-level figure — use Lv.12 values. Additional: Boars inherit CRIT Rate/DMG.
- **Discs:** **Contested — present both.** Moonlight Lullaby 4 and Astral Voice 4 swap #1/#2 between evidence lines; decide by the team's Quick Assist frequency and whether Moonlight is occupied. 2pc: Swing Jazz / Hormone Punk.
- **Mains:** P4 CRIT Rate/CRIT DMG/ATK% · P5 ATK% · P6 ATK% or Energy Regen.
- **Subs & targets:** CRIT DMG > CRIT Rate > ATK (Boars inherit crit). ATK cap-point by Cheer On! level: 2,266 at Lv.12 [inference]. Impact matters (Boars inherit).
- **W-Engines:** Kaboom the Cannon (signature) > Elegant Vanity > Bashful Demon > Unfettered Game Ball.
- **Skills:** Special = Basic = Core > Assist = Chain > Dodge.
- **Mindscape:** Stops UNKNOWN in gap-fill (429); M1/M2 Boar comfort per main research.
- **Teams:** Burnice + Jane (Rocketboo); Norma + Evelyn (Ultra Jake); Miyabi + Lighter (Rocketboo).
- **Max-out:** Special/Core 12 → Astral mains → ATK cap-point → CRIT rolls (Boars inherit).
- **Mistakes:** Quoting Cheer On! 13.8% (low-level); ignoring Boar crit inheritance.

#### Soukaku — Ice Support (A, Section 6, 1.0)
- **Role:** ATK buffer. Core F: ATK +20%, cap 500; Vortex doubles cap to 1,000; 22s [cap-point 2,500 ATK undoubled inference]. Core scaling by enhancement stage: 10/12.5/15/17/18/19/20% (Base/A–F); the 18% stage's strict cap-point is 2,778 ATK (2,777 falls 0.14 short). Additional: squad Ice DMG +20% 22s.
- **Discs:** Moonlight Lullaby 4 + Hormone Punk 2. Alts: Woodpecker Electro 4 + Swing Jazz 2; Freedom Blues 4 + Swing 2; Swing Jazz 4 allowed if Moonlight weak.
- **Mains:** P4 ATK% · P5 ATK% · P6 ATK% or Energy Regen.
- **Subs & targets:** ATK > CRIT Rate > CRIT DMG. ATK 2,500 cap-point at Core F [inference]; 2,778 at the 18% stage.
- **W-Engines:** Bashful Demon (signature) > Slice of Time > Unfettered Game Ball > Reverb - Mark III (F2P).
- **Skills:** Special = Core > Chain > Basic = Dodge = Assist.
- **Mindscape:** Stops UNKNOWN in gap-fill (429).
- **Teams:** Miyabi + Yanagi (Agent Gulliver); Ellen + Lighter (Sharkboo). (Game8 mislabels Lycaon/Qingyi as "Support Replacement" — both are Stun; ignore that label.)
- **Max-out:** Special/Core 12 → Moonlight mains → ATK cap-point.
- **Mistakes:** Vortex cap ignored (1,000 needs Vortex stacks); non-Ice teams lose the Additional.

### 5.5 Defense

#### Caesar King — Physical Defense (S, Sons of Calydon, 1.2)
- **Role:** Shield + DMG-taken debuffer. Core F: shield = 1400% Base Impact + 1,400 flat; ATK +1,000 flat (NOT %); shield 90s, buffs linger 5s after. Additional: enemies within 7m take +25% DMG, 30s. Stance Switch (Special Lv.12): Impact +20% 3s.
- **Discs:** Proto Punk 4 + Swing Jazz 2 (default; CJK + Game8 consensus). Conditional alts: Astral Voice 4 (Quick-Assist teams), Bunny in Wonderland 4 (newest EN option, HP teams).
- **Mains:** P4 HP% (Impact acceptable) · P5 HP% · P6 Impact (ER if shield uptime fails).
- **Subs & targets:** HP% > Impact-enabling stats > CRIT (minor). Panel Impact **145–170+** [single-source: pity.gg; base Impact 123; 145 = 123×1.18 with P6 Impact, 170+ = 123×1.42 with Shockstar 2pc added — the shield scales off panel Impact]. HP subs feed survivability, Impact feeds shield size.
- **W-Engines:** Tusks of Fury > Spring Embrace > Original Transmorpher > Identity - Base (F2P).
- **Skills:** Core = Special > Assist > Chain > Basic > Dodge.
- **Mindscape:** M0 complete; M1 shield comfort; M2 debuff; M6 luxury.
- **Teams:** Jane + Burnice; Corin + Dialyn (Bangvolver); Miyabi + Yanagi. Universal shield slot.
- **Max-out:** Core F → Special 12 → Proto mains → HP rolls.
- **Mistakes:** Quoting ATK buff as % (it is +1,000 flat); Astral 4pc without Quick Assist rotations.

#### Zhao — Ice Defense (S, Krampus, 2.5)
- **Role:** HP-scaling buffer/healer. Core F: +1.4% CRIT Rate per 1,000 initial Max HP; Wellspring +5% Max HP 40s, +1,000 ATK 50s. Additional: +10% squad DMG in Ether Veil, +1% per 400 HP over 15,000, cap +40% at **27,000 HP** (explicit Game8 target).
- **Discs:** Bunny in Wonderland 4 + Yunkui Tales 2. Alt: Astral Voice 4 + Yunkui 2.
- **Mains:** P4 HP% or CRIT DMG · P5 HP% · P6 HP% or Energy Regen.
- **Subs & targets:** HP to **27,000** > HP% > CRIT DMG.
- **W-Engines:** Half-Sugar Bunny (signature) > Original Transmorpher > Bunny Band.
- **Skills:** Core = Basic = Special > Assist > Chain > Dodge.
- **Mindscape:** Stops UNKNOWN in gap-fill (429).
- **Teams:** Billy + Anby (Sumoboo; Game8 text says Billy+Nicole — table/text conflict flagged); Ye Shunguang + Dialyn (Sprout); Vivian + Alice (Robin).
- **Max-out:** Core/Basic/Special 12 → Bunny mains → HP 27,000.
- **Mistakes:** HP below 27,000 with P6 ER; CRIT DMG P4 before HP caps.

#### Robin — Ether Defense (S, Unknown Realm, 3.4, free)
- **Role:** HP-to-DEF converter shield support. Core: above 16,000 initial Max HP, each +1,000 HP grants +80 DEF to teammates, cap 800 at **26,000 HP**; Buff Enhance cap 1,000. HP past 26,000 still strengthens shields/HP-scaling damage. **Robin does not build DEF** — her DEF grant scales off HP.
- **Discs:** Bunny in Wonderland 4 + Yunkui Tales 2 (**official recommended set**, Steam 3.4 Special Visitor event grants it). Alt: swap 2pc to Swing Jazz (+20% ER) when HP is met and EX consistency is needed.
- **Mains:** P4 HP% · P5 HP% · P6 HP% below 26,000; at/above cap **contested**: Impact (Sportskeeda) vs ER-if-EX-unstable else HP% (UU-TOP/Kardz) — present both.
- **Subs & targets:** HP to **26,000** > HP%. ER numeric target UNKNOWN (conditional need only).
- **W-Engines:** Iridescent Starsong (signature) > Spring Embrace > Original Transmorpher.
- **Skills:** Core = Special > Assist > Chain > Basic > Dodge.
- **Mindscape:** Free Agent — Mindscape via events/shop; M0 complete at HP cap.
- **Teams:** Sunbringer cores; any HP-hungry Attack team. Free 3.4 pickup — build her early.
- **Max-out:** Core F → Special 12 → Bunny/Yunkui mains (event-granted) → HP 26,000 → P6 choice by EX stability.
- **Mistakes:** DEF% mains/subs (dead stats on Robin); pre-launch ER numbers (beta-era, excluded).

#### Ben Bigger — Fire Defense (A, Belobog, 1.0)
- **Role:** DEF-scaling shield/counter. Core F: ATK = 80% DEF; EX follow-up squad shield 30% DEF + 550, 30s. Additional: CRIT Rate +16% while shielded.
- **Discs:** Swing Jazz 4 + Soul Rock 2 (support — the main build). Alt: Thorned Rose 4 + Swing 2 (DPS; CRIT part wasted with Big Cylinder parry crits). A Prydwen-calculated Crit DPS variant (Inferno/Woodpecker/Puffer) exists as a niche calculation (0.02% pick rate) — ATK 2,700–3,600 is sourced for it; its DEF 1,400–2,600 range is UNKNOWN. Do not present the DPS variant as the default.
- **Mains:** P4 DEF% · P5 DEF% · P6 Energy Regen or Impact.
- **Subs & targets:** DEF > CRIT Rate > CRIT DMG. Sheet target UNKNOWN.
- **W-Engines:** Spring Embrace > Original Transmorpher > Big Cylinder (signature) > Identity - Base (F2P).
- **Skills:** Special = Core > Basic = Dodge = Assist = Chain (Game8 Chain wording self-contradictory — flag).
- **Mindscape:** Stops UNKNOWN in gap-fill (429).
- **Teams:** Koleda + Soldier 11 (Rocketboo). Viable mainly with Koleda.
- **Max-out:** Special/Core 12 → Swing mains → DEF rolls.
- **Mistakes:** Mobalytics "LvF" 40% ATK conversion (that is Lv.1; Core F is 80%); HP stacking.

#### Seth Lowell — Electric Defense (A, CISRT, 1.1)
- **Role:** ATK-scaling shield + Anomaly support. Core F: shield 80% initial ATK, cap 3,000, 25s; Anomaly Proficiency +100 flat (NOT %). Additional: Anomaly Buildup RES −20% 20s. [Shield cap-point 3,750 ATK inference.]
- **Discs:** **Contested — present by team.** Proto Punk 4 + Hormone Punk 2 (Game8 ★★★ Best) / Astral Voice 4 + Hormone 2 (Prydwen line #1; strengthens the teammate entering through Seth's Quick Assist) / **Bunny in Wonderland 4** + Proto Punk 2 (Icy Veins lists Bunny first; the in-game recommendation order also places Bunny ahead of Proto — verified 2026-12-03; Game8's page does not list Bunny). Bunny when the team values stacking squad DMG +6%×3 from EX/Assists; Proto when Defensive/Evasive Assist triggers are frequent; Astral when Quick Assist entry value dominates. Alts: Swing Jazz 4 (Game8 ★★☆); Shockstar Disco 4 (Game8 ★☆☆).
- **Mains:** P4 ATK% · P5 ATK% · P6 Energy Regen.
- **Subs & targets:** ATK > AP. ATK 3,750 cap-point [inference]; practical guide range 2,600–3,200+ (3,750 is hard to reach) [guide range].
- **W-Engines:** Peacekeeper - Specialized (signature) > Spring Embrace > Bunny Band > Original Transmorpher.
- **Skills:** Core > Assist = Special = Chain > Basic > Dodge.
- **Mindscape:** DPS locked behind Mindscapes; Basic worth upgrading at M6; M1/M2 stops UNKNOWN.
- **Teams:** Anby + Billy (Sumoboo); Vivian + Jane (Robin; Seth after main Anomaly).
- **Max-out:** Core F → Proto mains → ATK cap-point → AP rolls.
- **Mistakes:** Quoting AP buff as % (flat +100); DEF stacking (ATK scales the shield).

#### Pan Yinhu — Physical Defense (A, Yunkui Summit, 2.0)
- **Role:** Sheer-granting Rupture support. Core F: Sheer Force 18% initial ATK, cap 540, 25s [cap-point 3,000 ATK inference]. Ult (Chain Lv.12): squad heal 820 HP + 1.4% HP/s for 8s. Additional: Depleted Qi +20% DMG taken 10s.
- **Discs:** Astral Voice 4 + Swing Jazz 2. Alt: Swing Jazz 4 + Astral 2.
- **Mains:** P4 ATK% · P5 ATK% · P6 Energy Regen or ATK%.
- **Subs & targets:** ATK to **3,000** [cap-point inference] > CRIT Rate > CRIT DMG.
- **W-Engines:** Tremor Trigram Vessel (signature) > Spring Embrace > Reel Projector > Peacekeeper - Specialized. **No F2P W-Engine options** (Game8 explicit).
- **Skills:** Core = Special > Chain > Assist > Basic = Dodge.
- **Mindscape:** M6: Sheer ratio +6% (18%→24%), cap 720 — the cap-point stays 3,000 ATK, so M6 is a real stop for Rupture teams. Other stops UNKNOWN in gap-fill (429).
- **Teams:** Ju Fufu + Yixuan (Belion; Yixuan before Pan). No viable F2P team per Game8. (Game8 body text names Astra as second Support vs table Ju Fufu — conflict flagged.)
- **Max-out:** Core/Special 12 → Astral mains → ATK cap-point.
- **Mistakes:** Non-Rupture teams (Sheer grant wasted); quoting Ult Lv.16 heal (formula inference, unverified).

### 5.6 Rupture

Sheer Force = 30% ATK + 10% HP (§4.1). HP subs are damage subs. Yunkui Tales is the family set.

#### Yixuan — Auric Ink Rupture (S, Yunkui Summit, 2.0)
- **Role:** Premier Rupture DPS; Adrenaline/Technique states.
- **Discs:** Yunkui Tales 4 + Woodpecker Electro 2. Alt: Branch & Blade Song 2pc swaps for CD.
- **Mains:** P4 CRIT Rate · P5 Ether DMG (Auric Ink takes Ether bonuses) · P6 HP%.
- **Subs & targets:** CRIT Rate to **90–100% in-combat** (signature Qingming Birdcage +20% unconditional, Yunkui 3 stacks +12%; if the signature's CR is already counted in the panel, panel 78–88% suffices) > CRIT DMG > HP% > ATK%. Guide targets: Sheer Force 2,100–2,600, HP 18,000+ [guide targets — arithmetic-consistent, e.g. ATK 1,900 + HP 18,000 → Sheer 2,370; not thresholds].
- **W-Engines:** Qingming Birdcage > Radiowave Journey > Puzzle Sphere > Cauldron of Clarity (F2P).
- **Skills:** Basic = Special = Core > Chain > Assist > Dodge.
- **Mindscape:** M0 complete; M1 state comfort; M2 strong; M6 luxury.
- **Teams:** Ju Fufu + Pan (Belion); Lucia + Dialyn (Birkblick).
- **Max-out:** Core F → Basic/Special 12 → Yunkui mains → CR rolls → HP rolls.
- **Mistakes:** P5 "Auric Ink DMG" (does not exist — Ether DMG); ATK-only subs (HP feeds Sheer).

#### Yidhari Murphy — Ice Rupture (S, Spook Shack, 2.3)
- **Role:** Low-HP Ice Rupture DPS. Core F: HP ≤50% skill DMG up to +100% (50→100; lingers 5s after HP recovers); Sheer +0.1/HP; 10 Decibels per 1% HP lost; +60 Adrenaline on entry. Additional: HP <50% CRIT DMG +30%, DMG taken −25%. (Game8's 90% is the Lv.6 cap; Lv.7 = 100%.)
- **Discs:** Yunkui Tales 4 + Woodpecker Electro 2 (Game8). Alt: Yunkui 4 + Notes From the Chained 2 (Ice DMG 2pc).
- **Mains:** P4 CRIT Rate or CRIT DMG · P5 Ice DMG or HP% · P6 HP%.
- **Subs & targets:** CRIT Rate > CRIT DMG > HP%. In-combat CRIT bonus +32% (signature +20% at HP ≤50% + Yunkui +12%); panel ~58–66% [guide example — precise decimal sources UNKNOWN, do not quote 58.6/65.8]. HP management (≤50%) is the breakpoint. Guide targets: Sheer Force 2,100–2,600, HP 18,000+ [guide targets].
- **W-Engines:** Kraken's Cradle > Radiowave Journey > Puzzle Sphere > Cauldron of Clarity (F2P).
- **Skills:** Basic = Special = Core > Chain > Assist > Dodge.
- **Mindscape:** M0 complete; M1 ignores 20% Ice RES; M2 CRIT DMG +40% (P4 CRIT Rate favored); M6 Sheer DMG +25% + fatal save.
- **Teams:** Lucia + Lycaon (Miss Esme); Zhao + Lucia.
- **Max-out:** Core F → Basic/Special 12 → Yunkui mains → CR rolls → HP rolls.
- **Mistakes:** Healing her to full mid-rotation (kills the ≤50% bonuses); quoting 90% as Core F.

#### Banyue — Fire Rupture (S, Krampus, 2.4)
- **Role:** Fire Rupture DPS. Core F: Sheer +300, Fire DMG +36%, CRIT DMG +36%, 30s (150→300; 18→36). Additional: Vidyaraja Fire DMG +5%/stack, cap 3, 8s. (gamermir 250/30/30 = Lv.5; Gachabase beta 450/40%/8% rejected.)
- **Discs:** Yunkui Tales 4 + Woodpecker Electro 2. Alt: Yunkui 4 + Inferno Metal 2 (Fire 2pc).
- **Mains:** P4 CRIT Rate · P5 Fire DMG · P6 HP%.
- **Subs & targets:** CRIT Rate > CRIT DMG > HP%. Guide targets: Sheer Force 2,100–2,600, HP 18,000+ [guide targets].
- **W-Engines:** Wrathful Vajra > Radiowave Journey > Puzzle Sphere > Cauldron of Clarity (F2P).
- **Skills:** Basic = Special = Core > Chain > Assist > Dodge.
- **Mindscape:** M0 complete; M1 comfort; M2 damage; M6 luxury.
- **Teams:** Lucia + Dialyn (Birkblick); Koleda + Lucia (Rocketboo).
- **Max-out:** Core F → Basic/Special 12 → Yunkui mains → CR rolls.
- **Mistakes:** Beta Core numbers (450/40%); ATK-only subs.

#### Starlight - Billy Kid — Physical Rupture (S, Cunning Hares, 2.8)
- **Role:** Physical Rupture DPS; Determination stacks. Sheer +0.1/HP; Drive Suppression CRIT DMG +90% 45s; Determination cap 120.
- **Discs:** Yunkui Tales 4 + Woodpecker Electro 2. Alt: Yunkui 4 + Branch & Blade Song 2.
- **Mains:** P4 CRIT Rate or CRIT DMG · P5 Physical DMG or HP% · P6 HP%.
- **Subs & targets:** CRIT Rate > CRIT DMG > HP%. Guide targets: Sheer Force 2,100–2,600, HP 18,000+ [guide targets].
- **W-Engines:** Starlight Rider Faceplate (signature) > Cauldron of Clarity > Radiowave Journey > Puzzle Sphere.
- **Skills:** Core = Basic = Special > Chain > Dodge = Assist.
- **Mindscape:** Stops UNKNOWN in gap-fill (429).
- **Teams:** Norma + Lucia (Bangvolver); Anby + Nicole (Amillion).
- **Max-out:** Core/Basic/Special 12 → Yunkui mains → CR rolls → HP rolls.
- **Mistakes:** Confusing with A-Rank Billy Kid (different Agent/build); P6 ATK% (HP% feeds Sheer).

#### Komano Manato — Fire Rupture (A, Spook Shack, 2.3)
- **Role:** Fire HP-consume Rupture DPS. Core F: Fire DMG +20%, CRIT Rate +10%; HP-consuming attacks CRIT DMG +50%, Adrenaline Gen +100%; Sheer +0.1/HP.
- **Discs:** Yunkui Tales 4 + Inferno Metal 2. Alt: Yunkui 4 + Woodpecker Electro 2 (CRIT-starved rolls).
- **Mains:** P4 CRIT Rate · P5 Fire DMG · P6 HP%.
- **Subs & targets:** CRIT Rate > CRIT DMG > HP%. Guide targets: Sheer Force 2,100–2,600, HP 18,000+ [guide targets].
- **W-Engines:** Grill O'Wisp (signature) > Radiowave Journey > Puzzle Sphere > Cauldron of Clarity (F2P).
- **Skills:** Basic = Special = Core > Chain > Assist > Dodge.
- **Mindscape:** M0 fine; M1 HP comfort; M2 damage; M6 burst.
- **Teams:** Lucia + Yuzuha; Zhao + Lucia.
- **Max-out:** Core/Basic/Special 12 → Yunkui mains → CR rolls.
- **Mistakes:** HP-consume without a healer/shield partner; ATK-only subs.

### 5.7 Armorer

Sharp DMG scales off DEF. DEF% mains and DEF subs are damage stats. Monument of the Star (20% DEF-ignore, release value) is the endgame 4pc; Thorned Rose CRIT tiers sit at initial DEF ≥1,000 (+8%) / ≥1,800 (+16%).

#### Claret Flint — Electric Armorer (S, Flint Workshop, 3.2)
- **Role:** Electric Sharp DPS; Crimson Inscription/Gash/Maim. Core F: in Inscription (or Chain/Ult/Counter Assist/Assist Follow-Up) CRIT Rate +30% (15→30), Gash Buildup Rate +50% (20→50); CD→CR conversion 0.35% CR per 1% initial CD. Maim multiplier 1,625.6% at Lv.12 (Sharp, DEF-scaled). Gash cap 3 stacks; Maim consumes 1. Additional: Remnant Edge Laceration DMG +25% 40s on Maim. (zzz-build 15%/20% = Lv.1; beta 3.2.1 superseded.)
- **Discs:** Thorned Rose 4 + Woodpecker Electro 2. Alts: Thorned Rose 4 + Soul Rock 2; Monument of the Star 4 as a **CR-value alternative only** (its 20% DEF-ignore is Fire Sharp — it does not apply to Claret's Electric Sharp; only the +12% CRIT Rate transfers).
- **Mains:** P4 CRIT Rate · P5 Electric DMG or PEN Ratio · P6 DEF%.
- **Subs & targets:** CRIT Rate > DEF% > flat DEF. CR >100% triggers a second Laceration check on the excess; 200% in-combat CR guarantees it. Bookkeeping: guaranteed second check needs initial CR **170%** (200 − 30 Inscription state) [inference]; practical in-combat range 120–150% [guide range]. DEF **2,300–2,600+** [guide range — DEF has no cap; the only hard gate is Thorned Rose's 1,800 tier (+16%; +8% at 1,000)].
- **W-Engines:** Crimson Thirst (signature; CR +25%, Electric DMG +15%, Electric Sharp DMG +10% 40s [Game8 non-Fandom]) > Bloodmarrow Coffer (BP; +24% DMG cap at 150% CR is a W-Engine number, not a build target) > Catty Luck > Lunar - Semiluna.
- **Skills:** Core = Special > Basic = Chain > Dodge > Assist.
- **Mindscape:** Stops UNKNOWN in gap-fill (429).
- **Teams:** Norma + Rina (Ultra Jake; Koleda equally effective with Potential Vision 2); Anby + Nicole (Booressure).
- **Max-out:** Core/Special 12 → Thorned mains → CR rolls → DEF 1,800 (gate) → DEF toward 2,300–2,600 [guide range].
- **Mistakes:** ATK stacking (DEF scales Sharp); quoting Lv.1 Core values; Bloodmarrow 150% CR treated as a target.

#### Sunbringer — Genesis Flare Armorer (S, Roscaelifer, 3.4)
- **Role:** Genesis Flare (Fire subtype) Armorer DPS; Eternal Day state (+40% CRIT Rate in-combat). Core converts initial CRIT DMG → CRIT Rate at 0.35% per 1%.
- **Discs:** Monument of the Star 4 (release: 2pc DEF +16%; 4pc CRIT Rate +12%, Fire Sharp DMG ignores **20%** DEF) + Inferno Metal 2 (endgame) / Woodpecker Electro 2 (transitional, until CR target met) / Thorned Rose 2 (if DEF short). Alt route: Thorned Rose 4 + Puffer Electro 2 + P5 PEN + Rina (variant for finished Thorned sets; PEN noted weaker). 2pc ordering: Sportskeeda lists Woodpecker only — partial disagreement flagged.
- **Mains:** P4 CRIT Rate · P5 Fire DMG (DEF% acceptable alternative) · P6 DEF%.
- **Subs & targets:** Initial (panel) CRIT Rate by W-Engine, anchored to the 128% guide value: **128%** with signature Dragonfire Mirage (+20% in-combat) · **123%** with Crimson Thirst (+25%) · **148%** with a no-CRIT W-Engine [relative values: 148 = 128+20, 123 = 128−5; compare on the same buff basis, before Eternal Day's +40%]. Note 128+40 = 168 does **not** cap: the 200% Laceration guarantee needs initial CR **160%** (200 − 40). The Bloodmarrow Coffer 128% figure's basis is UNKNOWN. DEF **≥2,600** (2,700+ endgame) [precise DEF/CR numbers rest on commercial sources — re-verify when Game8/Icy Veins/Prydwen tables publish]; CRIT DMG ≥110% [single-source]. DEF 1,800 is only Thorned Rose's top CRIT tier gate (+16%; +8% at 1,000), NOT a graduation target.
- **W-Engines:** Dragonfire Mirage (signature) > Crimson Thirst > Bloodmarrow Coffer > Lunar - Semiluna.
- **Skills:** Core = Special > Basic > Chain > Dodge > Assist.
- **Mindscape:** M0 complete at targets; M1 Eternal Day comfort; M2 damage; M6 luxury.
- **Teams:** Robin + Roxy (Armorer core); Rina + Norma (Ultra Jake).
- **Max-out:** Core F → Special 12 → Monument mains → CR to the W-Engine anchor (128/123/148) → DEF 2,600 → CD rolls.
- **Mistakes:** Monument 16% (beta — release is 20%); DEF 1,800 as a target; P5 PEN on the Monument build; pre-launch guides (Icy Veins/Game8 3.4 pages are beta-era for Sunbringer).

---

## 6. New-Pull Playbook

### 6.1 Day 1 (the day you pull)

1. Level to 60 + promotions (800,000 Dennies). If Dennies are short, stop at 50 and farm Dennies first — Core F matters more than the last 10 levels.
2. Core to F (405,000 Dennies). This unlocks the thresholds in §5 — check them before touching discs.
3. Equip any correct-mains 4+2 (even A-Rank discs) → instant Usable skeleton.
4. W-Engine: signature if pulled; else the §5 F2P/craftable pick at Lv.60.

### 6.2 Week 1

1. Key skills to 12 (§5 priority; Dodge stays 1–3).
2. Farm the 4pc set's P4/P5/P6 with correct mains (Area Patrol stage in §3.4). Use one Tuning Calibrator on the single mains-gate piece (e.g., P4 CRIT Rate) if it blocks the breakpoint.
3. Hit the §4.2 breakpoint for the Agent (CR cap, AM gate, HP cap, ATK cap). Breakpoint first, generic rolls second.
4. Slot the Agent into a §7 archetype team; build the Stun/Support partner next (team quality is a build stat for Hugo, Ye Shunguang, Anomaly pairs).

### 6.3 Graduation checklist (per Agent)

- [ ] Lv.60, promotions done · [ ] Core F · [ ] Key skills 12 · [ ] W-Engine 60
- [ ] Correct 4+2, mains correct, all Lv.15
- [ ] §5 numeric targets met (breakpoints hit)
- [ ] ≥6 useful rolls on P4–P6 pieces
- [ ] Team archetype complete (§7); Bangboo matched
- [ ] Potential Vision funded (if the Agent has it) — after the above

### 6.4 When to stop farming discs

Stop at Graduated (§4.7) unless the Agent is a main for score content. Perfect rolls cost multiples of the Graduated farm for single-digit-percent gains. Redirect Battery to: the next Agent's Core/skills, Potential Vision (6,000 Daily Performance per Agent), or W-Engine refinements. Dismantle only with the in-game preview open — refund percentages are UNKNOWN (§3.4), never assume 80%.

### 6.5 Specialty quick notes

- **Attack:** CR cap first (count in-combat sources), then CD. Check the set's uptime condition before farming it.
- **Stun:** CR ≥50% decides King vs Shockstar (§5.2 rule). Impact comes from P6/W-Engine.
- **Anomaly:** AP vs AM per Agent (Jane/Phoenix/Alice/Aria differ — §5). CRIT subs are dead except Miyabi/Jane conversions.
- **Support:** buff stat caps are the build (Astra 3,429 [inference], Sunna 3,500, Lucia HP 24,000, Rina PEN 72% [inference]).
- **Defense:** HP (Zhao 27,000 / Robin 26,000), ATK (Seth/Pan shields), DEF (Ben) — never mix.
- **Rupture:** HP subs are damage (Sheer). P6 HP% default.
- **Armorer:** DEF is damage. Monument 20% (not 16%). CR past 100% still works (Laceration).

---

## 7. Teams & Endgame

### 7.1 Team archetypes

- **Attack core:** Attack + Stun + Support (Astra/Lucy/Soukaku). The Stun partner's window quality is part of the Attack Agent's build (Hugo Totalize, Zhu Yuan +40% vs Stunned).
- **Anomaly/Disorder core:** Anomaly + Anomaly + Support/Defense (Seth/Yuzuha). Disorder needs two Anomaly gauges interacting; specials (Frost/Auric Ink/Honed Edge/Genesis Flare) Disorder with their base attribute. Named variants: **Abloom family** (Vivian/Aria/Promeia/Nangong Yu; PV Grace/Burnice), **Vortex team** (Velina + Phoenix + Remielle), **Polarity Disorder** (Yanagi/Nangong Yu).
- **Aftershock core:** Soldier 0 - Anby / Seed / Orphie + Trigger/Pulchra + Astra. Shadow Harmony value exists only here.
- **Rupture core:** Rupture + Lucia/Pan (Sheer grants) + Stun (Dialyn/Ju Fufu). Sheer Force = 30% ATK + 10% HP — HP investment is shared across the team.
- **Ether Veil core:** Ye Shunguang + Dialyn + Sunna/Zhao. Veil uptime gates White Water Ballad.
- **Armorer core:** Sunbringer/Claret + Roxy (Armorer Laceration conversion) + Rina/Norma. Roxy's CR→Laceration conversion is Armorer-specific value.
- **F2P cores:** Pyrois/Nicole/Anby, Billy/Nicole/Anby, Anton/Anby/Nicole — all buildable without limited Agents (Game8 F2P teams in §5).

### 7.2 Additional Ability & pairing rules

- Additional Abilities trigger on faction/attribute/specialty pairing — check §5 team notes; a "best team" that breaks the Additional trigger loses to a slightly weaker pairing that keeps it.
- Special sub-Attributes count as their base attribute for Additional Abilities and DMG bonuses, but keep separate Anomaly gauges.
- Bangboo: match the team's attribute/mechanic (Plugboo Electric, Rocketboo Fire, Sharkboo Ice, Knightboo Aftershock, Sprout Veil, Ultra Jake Armorer, Belion Rupture, Biggest Fan Angels). §5 lists per-Agent Bangboo from sourced teams.

### 7.3 Endgame by tier

- **Usable:** story, Hollow Zero, Shiyu Frontiers 1–3.
- **Graduated:** Shiyu Frontier 5 full clear (780 Polychrome/cycle), Deadly Assault 9 stars (300 Polychrome/cycle). Score thresholds (in-game, community-recorded): Deadly Assault 3★ = 20,000 pts per stage （滿星）; Shiyu (2.5+) S-rank = 25,000 pts per stage. The three Deadly Assault boss rooms and Shiyu Frontier 5's three nodes are called 上／中／下路 (top/mid/bottom lanes).
- **Perfect:** score/speed chasing; Deadly Assault Adversity cosmetics.
- Cycle rhythm: Shiyu Critical Node and Deadly Assault alternate ~every 14 days (Fridays). Plan disc farms around the cycle the Agent must clear.

---

## 8. Source Ledger

### 8.1 Counting rules & totals

- **Domains (websites):** two independent domain maps (CJK: 63 language entries → 58 hosts; EN/global: 47 verified hosts from ~90 candidates) merged to **~98 distinct verified hosts** after dedupe (7 overlaps). ~189 candidate hosts examined; **77 rejected rows** across both maps. Quality ZZZ build knowledge concentrates in ~12–15 domains; 500 quality ZZZ domains do not exist — breadth is measured by page depth and independent evidence lines, not domain count.
- **Pages:** main deep research consulted **210+ distinct pages across 16 domains** (Fandom harvest 64/64 Agents; Game8 All Builds + 19 Agent pages; sets zh-TW 32/32). Gap-fill B opened **75 pages** (Game8 21 + Fandom 54) plus 4 search-extract-only Agents. Gap-fills A (CJK cross-check) and C (14 systems questions) added further pages per their ledgers. Main + B alone = **285+ pages opened**; the full audit trail (per-pass ledgers with verbatim URLs and dates) is retained with this file's research records.
- **Evidence lines:** Prydwen-importing sites (zzz-build.com, timesaver.gg, genshin.gg) count as ONE line with Prydwen (LvlUrArti ShiyuStats → Prydwen pipeline). Key claims required ≥2 independent lines or carry a [single-source]/[contested] flag in §5.
- **Beta exclusion:** Monument of the Star 16% DEF-ignore = beta tell (release 20%). Pre-2026-12-02 Sunbringer/Robin guides, beta kit numbers (gamemir), and beta Core scalings (Norma 3.0.1/3.0.3, Claret 3.2.1, Banyue 2.4.1) are quarantined in §8.4, never used as data.
- **Merge audit (2026-12-03, preskills.md):** a three-way audit of a second AI-built knowledge base added verified pages on top of the totals above (original counting basis unchanged): systems audit opened 5 Fandom system pages in full plus 8 search-verification topics; agent audit verified per-Agent claims across Fandom/Game8/Icy Veins/Prydwen pages in four batches; links/terms audit spot-opened 25+ of preskills' 151 URLs and verified 75 W-Engine zh-TW names item-by-item. Adjudications are recorded in the research records (merge-audit-A/B/C); only verified content was merged.

### 8.2 Key used sources

| # | Source | Supports |
|---|---|---|
| 1 | HoYoverse official news 2026-11-20 (hoyoverse.com/en-us/news/167445) | 3.4 launch date, banners |
| 2 | Steam 3.4 announcement (steamcommunity.com/games/4162040/announcements/detail/667252863011917056) | Version dates, stage 16 name/sets, Robin official set, Kafka W-Engine |
| 3 | HoYoverse Benefits Express (zenless.hoyoverse.com news 167400) | 3.4 event sources (seed text) |
| 4 | Fandom Playable Agents (crawled 2026-12-02) | 64 roster, promotion Dennies (spot-checked by main agent) |
| 5 | Fandom Drive Disc / Drive Discs | Partitions, mains, sub rolls, costs, 32 set effects, B minima/"?" maxima |
| 6 | Fandom Agent + skill subpages (54 opened in gap-fill B) | Core F values (108 settled), Additional Abilities, Mindscape text |
| 7 | Fandom official-name tables (zh-TW) | §9 names: Agents 64/64, sets 32/32, 異常掌控 |
| 8 | Game8 All Builds + 44 Agent pages (19 main + 25 gap-fill B) | Sets/mains/teams/Mindscape ratings; Game8 positions per §5 |
| 9 | Game8 item/system pages (460209, 574362, 594714, 457183, 489103, 638583…) | Calibrator/Core sources, Shiyu 780, Deadly Assault totals, 3.4 livestream summary |
| 10 | Prydwen (prydwen.gg/zenless, updated 2026-12-02) | Roster cross-check, mechanics; "Storyteller 3.x" placeholder identity |
| 11 | Icy Veins guides | Core corroboration, Serpentine Seeker values, Anton F2P explicit |
| 12 | Kaption (kaption.one, 2026-11-17/29) | Disc system, dismantling qualitative, endgame totals |
| 13 | SenseOS (senseos.gg, 3.3-checked) | Potential Vision 11-Agent list, Master Copy crafting |
| 14 | Theria Games / Mobalytics | Craft 3:1 rule, Lumiflux P5 absence, Remielle P5 |
| 15 | pity.gg | P5 pool enumeration, Serpentine Seeker R1 |
| 16 | Sportskeeda / LDShop / GamsGo / UU-TOP (post-launch 2026-12-02) | Sunbringer/Robin targets [commercial-source annotation] |
| 17 | Game8 + GameDaily + Dot Esports 3.4 Special Program reports | Vivian/Ju Fufu Potential Vision enhancement exists |
| 18 | Bahamut GNN 2026-11-23 + JP media | Vivian/Ju Fufu enhancement (CJK line) |
| 19 | mintparm (JP, post-launch) | Sunbringer CR 128% (with LDShop) |
| 20 | CJK sources (wikiwiki.jp, Bahamut, CN/JP/KO guides via gap-fill A) | Zhu Yuan Chaotic lean, King consensus, Evelyn Woodpecker, zh-TW terms |
| 21 | GamesPress 2026-11-20 zh-TW release (gamespress.com/zh-TW/Zenless-Zone-Zero-Version-34-The-Finality-of-the-Day-Launches-December) | 菲林 (Polychrome), 長日終盡， 銳能， 十方鍛星， 蜃炎夢火， 蛛蛻遺歌 official zh-TW |
| 22 | CJK build-pattern sources (2026-12-03): Moegirl ZZZ glossary （用語與梗）; LDShop Ye Shunguang guide; HoYoLAB Sigrid guide | 32% PEN （32穿） pattern definition and application (Attack direct-damage Agents, Miyabi); Ye/Sigrid 32% PEN lines — pattern existence corroborated across sources, damage margins single-source [guide calcs] |
| 23 | Community-slang & gacha audit (2026-12-03): Moegirl ZZZ glossary （用語與梗， updated 2026-12-01, full text read); official Signal Search Details rates via Mythossian guide + ONE Esports + MMO Culture (three lines agree) | §9.6 slang glossary and Agent nicknames; §1.4 Signal Search rates/guarantees (90/50-50, 80/75-25, A-floor 10, Stable 300 selector, beginner 50); soft-pity ramps are community-tracked, labeled as such; Deadly Assault 20,000 / Shiyu 25,000 score thresholds (in-game, community-recorded) |
| 22 | zenless.gg official mirrors (City Fund, Filmgoer, Store) | 3.4 Calibrator/Core limited sources |
| 23 | Fandom Logistics Shop / City Fund seasons / Hollow Zero licenses | Calibrator/Core permanent sources |
| 24 | HoYoWiki agent list (wiki.hoyolab.com/pc/zzz/aggregate/8?lang=zh-tw) | Official zh-TW display names (full + short); 賽維里安； Kafka placeholder row |
| 25 | HoYoWiki Drive Disc list (wiki.hoyolab.com/pc/zzz/aggregate/12?lang=zh-tw) | Official zh-TW set/system names （囚徒手記， 追加攻擊， 以太帷幕）; note: 3.4 sets 星之碑/赤翼夜曲 not yet listed |
| 26 | HoYoWiki Aria entry (wiki.hoyolab.com/pc/zzz/entry/998?lang=zh-tw) | Full zh-TW skill text; 殼中之靈， 意象影畫， 核心技 |
| 27 | Bahamut repost of official 3.4 announcement (forum.gamer.com.tw/C.php?bsn=74860&snA=11338) | Readable full official zh-TW text: 存取器， 以太， 高傳真母碟， 塑化/晶質鍍劑， 調律校音器， 區域巡防， 實戰模擬室， 貫穿傷害， 銳化傷害， 星韻流彩 |
| 28 | HoYoverse official zh-TW announcements (zenless.hoyoverse.com/m/zh-tw/news/167559 et al.) | Official record; text fetch timed out 2026-12-03 — use row 27 repost as the readable substitute |
| 29 | GachaFans Drive Disc guide (gachafans.com, updated 2026-12-02) | Current 3.4 secondary source; Monument 20% release value |
| 30 | LDShop zh-TW Sunbringer guide (ldshop.gg/tw/blog/zenless-zone-zero/sunbringer-build-guide.html) | [T3 commercial] zh-TW in-game text transcription only （銳能/銳暴傷害/殘痕/毀傷/號位）; not a numeric authority |
| 31 | Fandom system pages re-opened in merge audit (Drive_Disc, Area_Patrol, Music_Store, Resonating_Core, Notes_From_the_Chained) | Substat start counts 3–4, Area Patrol unlock/rewards, Bardic Needle tiers, 囚徒手記 |

### 8.3 Rejected sources (selection; full rows in research records)

| Source | Reason |
|---|---|
| tech.hdswll.com, ybbxdr.cn, 168gougou.com, hngameguide.com | AI-hallucination content farms |
| hdjzwk.com Zhu Yuan guide | AI-hallucinated mechanics/sets/W-Engines |
| BitTopup guides | AI-SEO; wrong Tuning costs, invented dismantle refunds |
| manabuy / hadelea 3.4 guides | Top-up SEO |
| Game8 All Drive Discs (446608) Monument text | Beta 16% (release 20%) |
| Game8 Critical Node (460702) totals | Internally inconsistent (rows 840 vs printed 740); pre-2.5 prose |
| Icy Veins Sunbringer (2026-11-04), Game8 3.4 kit pages | Pre-launch beta data (16% tell) |
| zzz-build / timesaver / genshin.gg as independent corroboration | Prydwen importers = one evidence line |
| zzz.gachabase.net build data | Mixes beta data (Exclusive labels used only with SenseOS corroboration) |
| zzz.hakush.in | Beta-data site; never a release authority |
| wiki.kanotype.net | AI-editor signatures; T3 corroboration only |
| PCGamesN base-stat table | 880 days old; conflicts with Fandom minima |
| LootBar Cissia "30% ignore" | Outlier vs 3 settled lines (28%) |
| GameLeap Yanagi 730% / Lootbar 32% | Rounded/outdated; beta |
| ONE Esports Anton talents | Incoherent vs Fandom/Game8 |
| gamemir Vivian/Ju Fufu numbers | Explicitly 3.4 beta |
| gamersky (stops 2.5/2.6), BWIKI version table (stops 3.2) | Outdated for 3.4 |
| Machine-translation SEO mirrors | No independent evidence value |

**preskills.md §6 link audit (2026-12-03):** its "151 verified links" claim does not hold. The 151 URLs span 18 domains, but Prydwen alone is 70 (46%) = one evidence line, not 70 sources. Spot-opening 25+ links found beta/placeholder pages presented as verified (LDShop Kafka page states it is based on test-server data; Prydwen Kafka page is an empty placeholder), a HoYoWiki zh-tw page rendering Japanese (Velina), a Chinese Wikipedia list frozen at 2.2 (40 Agents), simplified-Chinese BWIKI pages, and the already-rejected BitTopup claims. Only the 8 links in §8.2 rows 21/24–30 were adopted into this ledger. Not adopted: Prydwen Kafka placeholder, LDShop Kafka (beta), BitTopup Bardic Needle page, EnjoyGM, BWIKI (simplified), Chinese Wikipedia (outdated), Reddit 2024 thread, baike.mihoyo.com (simplified JS shell).

### 8.4 Conflicts & unknowns register

**Resolved during audit (value in §5):** Monument 20% (not 16%) · Lucia Nursery +20% Core F (+10% is Lv.1) · Aria Core AP +90 (+45 is Lv.1) · Severian M6 +350% exists · Pulchra Binding Trap 30% (Game8 15% wrong) · Lucy Cheer On! Lv.12 22.6%+88 · Caesar ATK +1,000 flat, Seth AP +100 flat · Core A→F 405,000 Dennies (Game8 400,000 arithmetic error) · Shiyu 780 (740/720 superseded; 3,000 = Stable Node) · Potential Vision 13 Agents (11 = pre-3.4) · Storyteller = unreleased placeholder · No Lumiflux/Genesis Flare P5 · Stage 16 "Attendant and Bodyguard" · 異常掌控 / 愛芮 / 千夏 zh-TW settled · Zhu Yuan set contested-by-condition (both presented) · King/Shockstar by CR+Daze profile.

**Merge adjudications (2026-12-03, preskills.md audit):** Game8's Monument of the Star set page currently shows 16% DEF-ignore — recorded as a source conflict; the release value stays **20%** (multi-line settled; 16% is the beta tell) and is not reversed. Dismantle "80% EXP/Dennies refund" — verified-blocked (sole source is one hedged forum post; no authoritative percentage exists; UNKNOWN stands). Vivian/Ju Fufu Potential Vision numbers (+21%/+15%) — beta-contaminated (the reporting source admits pre-release data; a second beta version disagrees) — blocked, values stay UNKNOWN. Dialyn "+1.4 Impact per 1% CR" — corrected: 1.4 is the Core Lv.1 value (F = 2.0; §5). Roxy caps 1,152/77 — corrected to 960/76.8 (the 1,152 figure traces to a rejected pre-live source). Seth Bunny in Wonderland 4pc — verified 2026-12-03 (Icy Veins + in-game recommendation order; absent from Game8's page) and entered as a conditional option (§5). Pyrois Radiowave Journey listing — removed (Rupture engine; dead passive on Attack).

**Post-merge addition (2026-12-03, user-flagged gap):** the CJK community build pattern "32% PEN （32穿）" — Puffer Electro 2pc (+8%) + P5 PEN Ratio (+24%) — was present only as separate components; the named pattern, its pairing rule, and its per-Agent application (Ye Shunguang, Sigrid, Severian, Miyabi) are now entered in §3.6, §4.1, and §5 (ledger row 22). The original research was English-guide-driven and missed the CJK shorthand; component numbers were already correct.

**Remaining UNKNOWN (do not estimate):**
- B-Rank main-stat maxima (13 of 14 stats; CRIT DMG 16% single-source)
- Dismantle refund percentages (all); Master Copy craft Dennies fee; Drive Tuning Supply bundle price
- Vivian/Ju Fufu 3.4 Potential Vision effect values (enhancement exists; numbers pending official text)
- Robin ER numeric target; Robin P6 post-cap (Impact vs ER — contested)
- Sunbringer DEF ≥2,600 and the 128% CR anchor rest on commercial/guide sources (re-verify when Game8/Icy Veins/Prydwen tables publish); CRIT DMG ≥110% single-source; Bloodmarrow Coffer 128% basis UNKNOWN
- Sheet targets remain UNKNOWN where §5 gives only priorities or guide ranges (Anton, Billy, Corin, Pulchra, Pan, Ben, Norma, Manato, Nekomata, Soldier 11, Seed, Velina, Promeia, Piper); guide ranges and cap-points elsewhere are labeled [guide range]/[inference] in §5 and are not sourced sheet targets
- Mindscape stops for 12 Game8 Part1-B Agents (HTTP 429 gap); Koleda/Lycaon/Pulchra/Anby M6 exact numbers
- Nangong Yu Additional "Angel Captain" full text (summary-level only)
- Shiyu companion rewards (Merits/Dennies) and Deadly Assault Certificate per-star split — contested
- Storyteller playability; Potential Vision screen Inter-Knot/story gate
- W-Engine zh-TW names: 30 of 107 still UNVERIFIED (§9.5); Potential Awakening zh-TW UNVERIFIED (§9.4) — (Molded/Crystallized full names 塑化鍍劑/晶質鍍劑 and 銳化傷害 were resolved in the 2026-12-03 merge audit)

---

## 9. EN ↔ zh-TW Lookup (bidirectional name/term table)

Use this table to convert names and terms between English and Traditional Chinese, answering in whichever language the user wrote in (the table works both ways: EN→zh-TW and zh-TW→EN). Names verified from Fandom Other Languages / official-name tables (read 2026-12-03) and CJK cross-checks. Rows marked UNVERIFIED must not be presented as official translations — keep the English term and note the translation is unverified.

### 9.1 Agents (64/64 verified)

| EN | zh-TW | EN | zh-TW |
|---|---|---|---|
| Sunbringer | 挽晝 | Robin | 知更鳥 |
| Claret Flint | 克拉蕾・弗林特 | Roxy Ifrita Pryce | 洛克茜・伊芙莉塔・普萊斯 |
| Pyrois | 佩洛伊斯 | Phoenix Reffaella | 菲歐妮・蕾法愛菈 |
| Severian Lowell | 賽維里安・洛威爾 | Sigrid de l'Azur | 希格莉德・德拉敘爾 |
| Remielle Dan | 蕾米埃爾・丹 | Alice Thymefield | 愛麗絲・泰姆菲爾德 |
| Hoshimi Miyabi | 星見雅 | Astra Yao | 耀嘉音 |
| Yixuan | 儀玄 | Jane Doe | 簡・杜 |
| Burnice White | 柏妮思・懷特 | Tsukishiro Yanagi | 月城柳 |
| Evelyn Chevalier | 伊芙琳・舒瓦利耶 | Zhu Yuan | 朱鳶 |
| Caesar King | 凱撒・金 | Ellen Joe | 艾蓮・喬 |
| Lighter | 萊特 | Soldier 0 - Anby | 零號・安比 |
| Vivian Banshee | 薇薇安・班希 | Trigger | 「扳機」 |
| Ju Fufu | 橘福福 | Ukinami Yuzuha | 浮波柚葉 |
| Dialyn | 琉音 | Banyue | 般岳 |
| Ye Shunguang | 葉瞬光 | Yidhari Murphy | 伊德海莉・墨菲 |
| Zhao | 照 | Lucia Elowen | 盧西婭・艾洛溫 |
| Komano Manato | 狛野真斗 | Seed | 「席德」 |
| Orphie Magnusson & Magus | 奧菲絲・馬格努森＆「鬼火」 | Hugo Vlad | 雨果・維拉德 |
| Asaba Harumasa | 淺羽悠真 | Von Lycaon | 馮・萊卡恩 |
| Qingyi | 青衣 | Koleda Belobog | 珂蕾妲・貝洛伯格 |
| Grace Howard | 格莉絲・霍華德 | Alexandrina Sebastiane | 亞歷山德麗娜・莎芭絲緹安 |
| Nekomiya Mana | 貓宮又奈 | Soldier 11 | 「11號」 |
| Anby Demara | 安比・德瑪拉 | Anton Ivanov | 安東・伊萬諾夫 |
| Billy Kid | 比利・奇德 | Nicole Demara | 妮可・德瑪拉 |
| Corin Wickes | 可琳・威克斯 | Ben Bigger | 本・比格 |
| Soukaku | 蒼角 | Luciana de Montefio | 露西亞娜・奧克希斯・提奧多・德・蒙特夫 |
| Piper Wheel | 派派・韋爾 | Pulchra Fellini | 波可娜・費雷尼 |
| Seth Lowell | 賽斯・洛威爾 | Pan Yinhu | 潘引壺 |
| Aria | 愛芮 | Cissia | 希希芙 |
| Nangong Yu | 南宮羽 | Norma Hollowell | 諾姆・霍洛維爾 |
| Promeia | 普羅米婭 | Starlight - Billy Kid | 星徽・比利・奇德 |
| Sunna | 千夏 | Velina | 維琳娜・艾嘉德 |

Aria = 愛芮 and Sunna = 千夏 are settled (official-name table + official site title for 千夏； 艾莉亞/蘇娜 have zero attestation). Faction Angels of Delusion = 虛妄天使 [single-source zh, T3 — flag if used].

**Display short names** (in-game/HoYoWiki display aliases; full names above remain primary): Hugo Vlad 雨果 · Lucia Elowen 盧西婭 · Norma Hollowell 諾姆 · Yidhari Murphy 伊德海莉 · Alexandrina Sebastiane 麗娜 · Luciana de Montefio 露西 · Orphie Magnusson & Magus 奧菲絲&「鬼火」 · Starlight - Billy Kid 星徽・比利 · Nekomiya Mana 貓宮又奈（貓又）. Severian = 賽維里安 (HoYoWiki + official 3.4 announcement; Fandom's 賽維裡安 is a community-edit outlier). Pulchra = 波可娜・費雷尼 (費里尼 is wrong). Kafka 卡芙卡 is named but unreleased (2027-01-01) — not in the live 64 (§1.3).

### 9.2 Drive Disc sets (32/32 verified)

| EN | zh-TW | EN | zh-TW |
|---|---|---|---|
| Monument of the Star | 星之碑 | Bloodwing Nocturne | 赤翼夜曲 |
| Astral Voice | 靜聽嘉音 | Branch & Blade Song | 折枝劍歌 |
| Bunny in Wonderland | 雪兔夢遊仙境 | Chaos Jazz | 混沌爵士 |
| Chaotic Metal | 混沌重金屬 | Dawn's Bloom | 拂曉生花 |
| Fanged Metal | 獠牙重金屬 | Feathered Fate | 讖羽之誓 |
| Freedom Blues | 自由藍調 | Hormone Punk | 激素龐克 |
| Inferno Metal | 炎獄重金屬 | King of the Summit | 山大王 |
| Moonlight Lullaby | 月光騎士頌 | Notes From the Chained | 囚徒手記 |
| Phaethon's Melody | 法厄同之歌 | Polar Metal | 極地重金屬 |
| Proto Punk | 原始龐克 | Puffer Electro | 河豚電音 |
| Shadow Harmony | 如影相隨 | Shining Aria | 流光詠嘆 |
| Shockstar Disco | 震星迪斯可 | Soul Rock | 靈魂搖滾 |
| Swing Jazz | 搖擺爵士 | The Sky Ablaze | 拂曉行紀 |
| Thorned Rose | 荊棘玫瑰 | Thunder Metal | 雷暴重金屬 |
| White Water Ballad | 滄浪行歌 | Woodpecker Electro | 啄木鳥電音 |
| Wuthering Salon | 呼嘯沙龍 | Yunkui Tales | 雲巋如我 |

### 9.3 Stats, specialties, attributes (verified unless marked)

| EN | zh-TW | EN | zh-TW |
|---|---|---|---|
| HP | 生命值 | ATK | 攻擊力 |
| DEF | 防禦力 | CRIT Rate | 暴擊率 |
| CRIT DMG | 暴擊傷害 | Impact | 衝擊力 |
| Anomaly Proficiency | 異常精通 | Anomaly Mastery | 異常掌控 |
| Energy Regen | 能量自動回復 | PEN Ratio | 穿透率 |
| PEN (flat) | 穿透值 | Daze | 失衡值 |
| Stun | 失衡 | Sheer Force | 貫穿力 |
| Sharp DMG | 銳化傷害 | Armorer resource | 銳能 |
| Sheer DMG | 貫穿傷害 | Disorder | 紊亂 |
| Abloom | 異放 | Vortex | 亂流 [community transcription] |
| Aftershock | 追加攻擊 | Adrenaline | 閃能 |
| Ether Veil | 以太帷幕 | Sharp Crit DMG | 銳暴傷害 [community transcription] |
| Laceration (stacks) | 殘痕 / 殘痕值 | Maim (trigger) | 毀傷 [community transcription] |
| Attack | 強攻 | Stun (specialty) | 擊破 |
| Anomaly | 異常 | Support | 支援 |
| Defense | 防護 | Rupture | 命破 |
| Armorer | 鋒御 | Enchainer (term) | 結使 |
| Physical | 物理 | Fire | 火 |
| Ice | 冰 | Electric | 電 |
| Ether | 以太 | Wind | 風 |
| Lumiflux | 流明 | Frost | 烈霜 |
| Auric Ink | 玄墨 | Honed Edge | 凜刃 |
| Genesis Flare | 燎源 | | |

異常掌控 is the zh-TW term for Anomaly Mastery (異常掌握 is Japanese). 鋒御 is zh-TW for Armorer (Japanese uses 鋭御 — do not import). 烈霜 character order differs from Japanese 霜烈.

### 9.4 Systems, materials, modes

| EN | zh-TW | Status |
|---|---|---|
| Zenless Zone Zero | 絕區零 | verified |
| Drive Disc | 驅動光碟 | verified |
| Agent | 代理人 | verified |
| W-Engine | 音擎 | verified |
| Bangboo | 邦布 | verified |
| Denny | 丁尼 | verified |
| Polychrome | 菲林 | verified (official zh-TW release) |
| Mindscape Cinema | 意象影畫 | verified (full official name; 影畫 is a short form) |
| Signal Search | 調頻 | verified |
| Master Copy | 母碟 | verified |
| Hi-Fi Master Copy | 高傳真母碟 | verified |
| Noise Reduction Master Copy | 降噪處理母碟 | verified |
| Audio Booster Master Copy | 音質增強母碟 | verified |
| Plating Agent | 鍍劑 | verified |
| Ether Plating Agent | 以太鍍劑 | verified |
| Molded Plating Agent | 塑化鍍劑 | verified |
| Crystallized Plating Agent | 晶質鍍劑 | verified |
| Battery | 電量 | verified |
| Bardic Needle | 唱片行「吟遊唱針」 | verified |
| Hamster Cage Pass | 「倉鼠籠」存取器 | verified |
| Proxy | 繩匠 | verified |
| Shiyu Defense | 式輿防衛戰 | verified |
| Deadly Assault | 危局強襲戰 | verified |
| Hollow Zero | 零號空洞 | verified |
| Potential Vision | 潛能影像 | verified (official zh-TW preview 2026-12-01; 潛能視界/潛能覺醒 are both wrong) |
| Potential Awakening (per-Agent title) | — | UNVERIFIED (do not confuse with the Potential Vision system name) |
| Tuning Calibrator | 調律校音器 | verified |
| Resonating Core | 諧振核心儀 | verified |
| Daily Performance | 日常業績 | verified |
| Area Patrol | 區域巡防 | verified (renamed from 定期清剿 in 2.4) |
| Combat Simulation | 實戰模擬室 | verified |
| Ether Battery | 以太電池 | verified |
| Partition (disc slot) | 號位 / 部位 | community transcription （分區 unattested) |
| Version 3.4 title | 長日終盡 | verified (official zh-TW release) |

Combat & skill terms (verified from official zh-TW skill text unless marked): Basic Attack 普通攻擊 · Dodge 閃避 · Assist 支援技 · Special Attack 特殊技 · EX Special Attack 強化特殊技 · Chain Attack 連攜技 · Ultimate 終結技 · Core Skill 核心技 · Quick Assist 快速支援 · Defensive Assist 招架支援 · Evasive Assist 回避支援 · Dodge Counter 閃避反擊 · Assist Follow-Up 支援突擊 [community transcription] · Dash Attack 衝刺攻擊 [community transcription] · Perfect Dodge 極限閃避 [community transcription] · Counter Assist 反制支援 [community transcription].

### 9.5 W-Engines (77 verified of 107)

Each name below was verified item-by-item against the Fandom Other Languages Traditional-Chinese column (2026-12-03; 75 names from the preskills.md audit subset, with Housekeeper and Iridescent Starsong corrected to the official names, plus Big Cylinder and Thoughtbop from this file's earlier verification).

| EN | zh-TW | EN | zh-TW |
|---|---|---|---|
| Angel in the Shell | 殼中之靈 | Marcato Desire | 強音熱望 |
| Bashful Demon | 含羞惡面 | Myriad Eclipse | 千面日隕 |
| Bellicose Blaze | 囂槍喧焰 | Neon Fantasies | 霓虹妄想 |
| Blazing Laurel | 焰心桂冠 | Ode of Resurrected Wings | 空羽復歸之詩 |
| Box Cutter | 裁紙刀 | Original Transmorpher | 正版變身器 |
| Cauldron of Clarity | 青漪靈鼎 | Peacekeeper - Specialized | 維序者-特化型 |
| Chief Sidekick | 首席跟班 | Plume of Rebirth | 涅槃初翎 |
| Cloudcleave Radiance | 雲霓孤光 | Practiced Perfection | 十方鍛星 |
| Cordis Germina | 機巧心種 | Precious Fossilized Core | 貴重骨核 |
| Crimson Moon Casket | 緋月銀棺 | Puzzle Sphere | 幻變魔方 |
| Crimson Thirst | 猩紅渴望 | Qingming Birdcage | 青溟籠舍 |
| Deep Sea Visitor | 深海訪客 | Radiowave Journey | 電波漫步 |
| Demara Battery Mark II | 德瑪拉電池Ⅱ型 | Rainforest Gourmet | 雨林饕客 |
| Dragonfire Mirage | 蜃炎夢火 | Requiem Araneae | 蛛蛻遺歌 |
| Drill Rig - Red Axis | 旋鑽機-赤軸 | Riot Suppressor Mark VI | 防暴者Ⅵ型 |
| Electro-Lip Gloss | 觸電唇彩 | Roaring Fur-nace | 福虓爐爐 |
| Elegant Vanity | 玲瓏妝匣 | Roaring Ride | 轟鳴座駕 |
| Flamemaker Shaker | 灼心搖壺 | Serpentine Seeker | 鱗齒尋蹤 |
| Flight of Fancy | 飛鳥星夢 | Severed Innocence | 犧牲潔純 |
| Frostfall Sickle | 朔月裁霜 | Sharpened Stinger | 淬鋒鉗刺 |
| Fusion Compiler | 嵌合編譯器 | Slice of Time | 時光切片 |
| Gilded Blossom | 鎏金花信 | Sol Exuvia | 日冕遺蛻 |
| Grill O'Wisp | 燔火朧夜 | Spectral Gaze | 索魂影眸 |
| Hailstorm Shrine | 霰落星殿 | Spring Embrace | 春日融融 |
| Heartstring Nocturne | 心弦夜響 | Starlight Engine | 星徽引擎 |
| Starlight Engine Replica | 仿製星徽引擎 | Hellfire Gears | 燃獄齒輪 |
| Starlight Rider Faceplate | 輝騎面鎧 | Housekeeper | 居家服務員 |
| Steam Oven | 人為刀俎 | Ice-Jade Teapot | 玉壺青冰 |
| Steel Cushion | 鋼鐵肉墊 | Incarcerating Grip | 禁罪囚籠 |
| Street Superstar | 街頭巨星 | Iridescent Starsong | 星韻流彩 |
| The Brimstone | 硫磺石 | Joyau Dore | 琳琅鎏心 |
| The Restrained | 拘縛者 | Kaboom the Cannon | 好鬥的阿炮 |
| The Vault | 聚寶箱 | Knight's Extolment | 驍騎禮讚 |
| Timeweaver | 時流賢者 | Kraken's Cradle | 海妖搖籃 |
| Tremor Trigram Vessel | 震元奇樞 | Tusks of Fury | 奔襲獠牙 |
| Weeping Cradle | 啜泣搖籃 | Weeping Gemini | 雙生泣星 |
| Wrathful Vajra | 怒目金剛 | Yesterday Calls | 昨夜來電 |
| Zanshin Herb Case | 殘心青囊 | Big Cylinder | 比格氣缸 |
| Thoughtbop | 思緒跳動 | | |

**Coverage gap:** the full W-Engine roster is 107; **30 names remain UNVERIFIED** (mostly B-Rank series — Lunar, Magnetic Storm, Identity, Vortex, Reverb — and A-Ranks incl. Cannon Rotor, Boisterous Echoes, Bunny Band, Reel Projector, Half-Sugar Bunny, The Simmering Pot, Six Shooter, Unfettered Game Ball, Metanukimorphosis, Dreamlit Hearth, Catty Luck, Bloodmarrow Coffer, Candlelit Scheme, (Cinder) Cobalt). The audited 75-name subset must not be presented as the full table. For unverified engines keep the English name in zh-TW answers (e.g., "Bloodmarrow Coffer（挽晝音擎）") rather than inventing a translation.

### 9.6 Community slang (CJK player terms → meaning → KB anchor)

Players often ask using community shorthand. Resolve the term here, then answer from the anchored section. Source: Moegirl ZZZ glossary （用語與梗， updated 2026-12-01; ledger row 23). Terms are CN-community forms; zh-TW players use largely the same slang.

**Gacha （調頻）** — mechanics in §1.4.
- 卡池／池 = a Signal Search banner/channel. 抽卡 = to pull. 金／紫／藍 = S/A/B rarity (gold/purple/blue).
- 小保底 = the next S-Rank within 90 (Agent) / 80 (W-Engine) searches, which may miss the featured item. 大保底 = the guaranteed featured S-Rank (worst case 180 / 160 searches; Bangboo 80).
- 歪 = losing the 50/50 (or 75/25) to an off-banner S; also used for disc rolls landing on unwanted substats （歪詞條）.
- 墊池子／墊 = pulling on a banner you do not want (usually to fish for a featured A-Rank, 撈A級） to build pity for a later banner; risks an early featured S wasting the guarantee.
- 不歪池 （八折不歪池） = Rescreening/Reverberation channels: first S guaranteed to be your pick, first 10-search at 8 tapes (§1.4).
- 十連雙黃 = two S-Ranks in one 10-search. 出貨／出金 = pulling the featured S (or any S). 648 = spending money (top-up slang). 專武 = signature W-Engine. 衛星角色 = story NPC expected to become playable later (cf. §1.3). box = the player's owned roster ("deep box" = many Agents, flexible teams).

**Investment & build**
- 0+1 / 6+5 = Mindscape level + signature W-Engine refinement (0+1 = M0 + signature R1; trailing 0 = no signature). X影／X命 = Mindscape X.
- 畢業 = graduated (§4.7); 小畢業 ≈ Usable→Graduated, 大畢業 ≈ Perfect; 武備無缺 = the in-game "build complete" indicator. 練度 = investment level. 面板 = sheet stats; 局外 = sheet (pre-combat) values, 局內 = in-combat values after buffs.
- 詞條 = disc stats （主詞條 main / 副詞條 sub). 有效詞條 = useful rolls (§4.7). 雙暴 = CRIT Rate + CRIT DMG together. 大攻擊／小攻擊 = ATK% / flat ATK substats (likewise 大防禦／小防禦， 大生命／小生命）.
- 某某2／某某4 = wearing 2pc/4pc of set 某某 (set short name; e.g. 4雷暴 = Thunder Metal 4pc). 32穿 = 32% PEN pattern (§3.6). 堆／凹 = stacking a stat as high as possible / grinding for rolls. 歪詞條 = rolls landing on useless substats.
- 狗糧 = cheap enhancement fodder (here: Combat Simulation materials; 狗糧本 = Combat Simulation). 體力／電池 = Battery. 驅動本 = Area Patrol (disc farming). 材料本 = Combat Simulation / Expert Challenge. 周本 = Notorious Hunt (weekly boss materials). 武器 = W-Engine. 聖遺物／遺器 = Drive Discs (borrowed from Genshin/HSR).

**Combat & roles**
- 主C = main carry (the team's primary damage dealer). 輔助 = support (any Agent raising the carry's output or survival). 拐 = a buffer, or the act of buffing the carry. 直傷 = direct damage (non-Anomaly damage dealers; Miyabi counts as direct-damage style despite being Anomaly).
- 站場 = on-field carry play; 速切 = quick-swap play (short on-field bursts, off-field damage continues). 合軸 = a long skill keeps executing after swapping out. 後台 = off-field.
- A（平A) = Basic Attack. E = Special Attack. 強E／強特 = EX Special Attack. Q／大招 = Ultimate. 閃反 = Dodge Counter. 振刀／彈刀 = Defensive Assist (parry). 拼刀 = Armorer Counter Assist against control attacks (Defense Agents later gained it too).
- 紅光 = an enemy attack that can only be Perfect Dodged. 金光／黃光 = an attack that can be Defensive-Assisted. 彩光 = a heavy enemy attack. 紫光 = an enemy control attack (telegraphed purple).
- 無敵幀 = invincibility frames (most EX Specials, Chain Attacks, Ultimates). 爆發 = burst (damage concentrated in the Stun window); 核爆 = extreme burst. 乘區 = damage zones (§4.1). 倍率 = skill multiplier. 手部乘區 = "the hands zone" — execution skill as a damage factor.
- 減防 = DEF reduction (only Nicole applies it as an Agent debuff). 韌性／失衡條 = Daze gauge. 異常條 = Anomaly buildup gauge. 異常條污染 = gauge dilution by a low-AP same-attribute teammate (§4.1). 鎖條 = gauge lock (§4.1). 暴擊率溢出 = CRIT Rate overcap past 100% in-combat (§4.1).
- 雙反 = triggering Dodge Counter + Defensive Assist on the same attack (officially 支援反擊 since 2.1). 雙連攜 = cancelling a Chain Attack to re-trigger the carry's Chain. 瞬大 = frame-tight Ultimate cancel into the Stun window. 聚怪 = grouping enemies. 豆 = an Agent's stack resource (e.g. Ellen's charges, Miyabi's Fallen Frost). 三蓄 = three-stage charged Basic Attack. 刮痧 = negligible damage. 喝湯 = benefiting from content added for another Agent. 售後／補強 = a later Agent who upgrades an earlier one's team/value. 倉管 = a powercrept, unused Agent ("warehouse manager").

**Endgame**
- 深淵 = Shiyu Defense + Deadly Assault (the recurring endgame). 滿星 = Deadly Assault 3★ (20,000 pts/stage). 凹分 = score-pushing past clear thresholds. 水溫 = a cycle's overall difficulty (enemy HP/ATK/DEF/aggression). 環境 = the cycle's enemy weaknesses, stage mechanics and buffs. 專怪 = an enemy tailored to favor one specific Agent. 上／中／下路 = the three boss lanes (§7.3). 爬塔 = Simulated Battle Trial (tower mode). 周常 = weekly commission (Hollow Zero; Maze mode since 3.1). 搜打撤 = Maze （迷宮詭域） extraction mode (3.1+).

**Agent nicknames** （通稱）: 狼叔 = Von Lycaon · 鯊魚妹 = Ellen Joe · 女僕長 = Rina · 小女僕 = Corin · 火刀妹／瑪卡巴卡 = Soldier 11 · 熊哥 = Ben Bigger · 社長 = Koleda · 電鑽哥 = Anton · 貓貓 = Pulchra · 嘉音／大明星 = Astra Yao · 大安比／SP安比 = Soldier 0 - Anby · vva = Vivian · 師父 = Yixuan · 小老虎／大師姐 = Ju Fufu · 章魚妹 = Yidhari · 電話妹 = Dialyn · 小照 = Zhao · 小光／二師姐 = Ye Shunguang · 傻子蛇 = Cissia · SP比利 = Starlight - Billy Kid · 佩佩 = Pyrois · 蕾米 = Remielle · 馬娘 = Sigrid · 督查 = Severian · 御三家 = Billy + Nicole + Anby · 雅南柚 = Miyabi + Nangong Yu + Yuzuha · 三小隻 = the Angels of Delusion trio (Sunna, Nangong Yu, Aria).

---

*End of knowledge base. Version 3.4 · Data date 2026-12-03 · 64 Agents · 32 sets · Sources §8 · UNKNOWN discipline §8.4.*
