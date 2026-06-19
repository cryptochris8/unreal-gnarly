# NEXT_STEPS — Milestone roadmap (blueprint-driven)

Build the **full core game** from the proven Hytopia + Roblox models (see `Docs/GAME_BLUEPRINT.md`),
in broad **playable milestones**; **defer the live-service meta**. Work in big batches, check in at
milestone boundaries (not every tweak). Refine by playtest.

> **Scope decision (2026-06-18):** "Full core game, defer the meta." Supersedes the old Phase 0–9
> smallest-slice plan. Tuning values come from `Docs/GAME_BLUEPRINT.md` (translated from the two prior games).

> **Current state:** UE 5.8 + MCP connected (whole build pipeline incl. input proven via MCP).
> Playable now: move → controlled dribble → press-to-shoot (near-ball gate). 9 commits.

---

## M0 — Foundation ✅ DONE
- [x] UE 5.8 + MCP connected; capability model corrected (MCP can build the world, incl. Blueprint logic + input).
- [x] `LVL_TestArena` greybox (turf, 4 walls, goal); content folder structure.
- [x] `BP_SoccerBall` (sphere + physics) + `ResetBall` (teleport + zero velocity, OOB safety).
- [x] `BP_GN_PlayerCharacter` (child of ThirdPerson char); game mode repointed.
- [x] Controlled dribble (`DribbleControl`, feedforward + P-control; playtested/tuned).
- [x] Press-to-shoot (`ShootBall`, ~12 m/s forward, near-ball gate; playtested).

## M1 — Full open-play match loop 👉 NEXT
- [ ] **Ball tune:** diameter ~50 cm, linear damping ~0.25 (more roll), friction 0.4 / restitution 0.5.
- [ ] **Dribble upgrade:** gain ~10, sprint knock-on (+~60 cm lead when sprinting), leash release (~350 cm), claim-speed gate.
- [x] **Sprint + stamina** — Left Shift sprint 750 (1.5×); Stamina 100, drain 25/s / regen 15/s, gassed→walk; HUD stamina bar. *(Playtest the feel.)*
- [x] **Hold-to-charge shot** — LMB hold scales power (tap ≈3000 → 1.5 s hold ≈5000 cm/s) + arc; near-ball gate. *(Distance shaping / aim-assist / overcharge = later polish.)*
- [↦] **Pass** — *moved to M2* (needs AI teammates to target): power-by-distance, ~10% arc, lead the receiver, auto-pick best teammate.
- [x] **Goal scoring** — point-in-box on ball Tick at the +X goal → "GOAL!" + `ResetBall`. *(Real score # + celebration come with the HUD.)*
- [x] **Match clock** — HUD `TIME` countdown = `floor(180 − GameTime)`. *(Full match flow: halves/halftime/whistle/end-game later.)*
- [x] **HUD** (Canvas `BP_GN_HUD`) — **charge meter** + live **score** built & playtested. *(Clock/stamina readouts come with the match-clock + sprint features. Empty UMG `WBP_GN_HUD` kept for richer UI later.)*
- → *Playable: dribble, pass, charge-shoot, SCORE, see score+clock, reset.*

## M2 — Opponents & strategy
- [x] `BP_DefenderAI`: one defender (chase + tackle). *(Chase done; tackle/steal done — playtest the feel.)*
- [x] **Tackle/steal** — defender within ~200 cm of the ball + player also dribbling it → pokes ball ~1100 cm/s off the player's facing + stuns player **1.5 s** (frozen, can't re-claim), **2 s cooldown**. *(Player-side tackle deferred until the defender can carry the ball.)*
- [ ] Expand to 6-role AI table (GK / L+R back / 2 mids / striker): formation, pursuit distance, discipline, repulsion, possession state machine.
- [ ] Difficulty tiers (AMATEUR→… scaling reaction/speed/accuracy/keeper reach); start AMATEUR.
- → *Playable: beat a defender to score; difficulty scales.*

## M3 — Nutmeg, skills & set pieces
- [ ] **Nutmeg:** defender ~200 cm ahead (60° cone) → poke ball ~2000 cm/s through, stun 0.9 s, player burst ×1.35 for 1.1 s, cooldown 2.5 s + **GNARLY! style points + VFX**.
- [ ] 1–2 skill moves (e.g. Elastico dash, Fake shot). Header.
- [ ] Out-of-bounds → throw-in / corner / goal-kick. **Penalty** mini-mode (`WBP_Penalty`).
- → *Playable: the signature nutmeg + set pieces.*

## M4 — Presentation & juice
- [ ] Dynamic camera (follow play, goal punch-in, brief slow-mo).
- [ ] Turf material + line markings + stands/crowd placeholders + lighting pass.
- [ ] SFX (kick/whistle/crowd/goal) + event commentary — **needs audio import (ask-before)** since project has no audio assets.
- [ ] Title/round UI; GNARLY!/GOAL! popups polish.
- [ ] Record a 15–30 s clip → `Docs/MARKETING_CLIPS.md`.
- → *Trailer-quality vertical slice.*

---

## DEFERRED — live-service meta (build LAST, per `CLAUDE.md` guardrails; designed in `GAME_BLUEPRINT.md`)
Leaderboards · tournaments · league progression · cosmetics/kits · badges · quests · accounts/save ·
photo mode · online/multiplayer/replication · monetization · analytics · full roster/nations content · mobile/touch UI.

---

**Definition of done (core game):** open `LVL_TestArena`, press Play, and play a full arcade-soccer
moment — sprint-dribble past a defender, nutmeg, charge-shoot, score with feedback + clock + HUD, reset —
and record a clip. Then decide whether to layer on any deferred meta.
