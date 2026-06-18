# GAME_BLUEPRINT — Gnarly Nutmeg (Unreal), designed from the proven Hytopia + Roblox builds

This is the master design reference for the **whole core game**, synthesized from Chris's two shipped,
proven-fun versions:
- **Hytopia** (`C:\Users\chris\Hytopia-games\Gnarley`, TypeScript) — original; units = meters, gravity −32 m/s² (~3.3× Earth).
- **Roblox** (`C:\Users\chris\Roblox-gnarly-nutmeg`, Luau) — cleaner rebuild; units = studs (~0.28 m), gravity 196.2 studs/s² (~5.6× Earth). **Primary reference** (more recent, velocity-model like ours).

> **Scope decision (2026-06-18):** build the **full core match** from these models in playable milestones;
> **defer the live-service meta** (see §"Deferred"). Refine by playtest as we go. This supersedes the old
> "smallest fun moment" framing in `CLAUDE.md`.

> **Both games are ARCADE, not sim:** heavy gravity, oversized ball (~30–50% of player height), fast flat
> shots, tight "ball-glued-ahead" dribble, charge-and-release shooting. Preserve that feel.

---

## Unit conversion (→ Unreal cm / Chaos)
- Hytopia meters → **× 100** (5.5 m/s → 550 cm/s; goal 10×4 m → 1000×400 cm).
- Roblox studs → **× 28** (32 studs/s → 896 cm/s; ball 2.5 studs → 70 cm).
- **Use the velocity model, not forces:** both ship by setting velocity directly (Roblox) / impulse on ~1 kg bodies (Hytopia). In UE: `SetPhysicsLinearVelocity` / `AddImpulse(bVelChange)`. (This is already how our ball/dribble/shot work.)
- **Gravity:** to keep snappy arcade flight either raise UE gravity to ~1.5–2× (~1500–2000 cm/s²) OR keep 980 and use low launch arcs. **To test.**
- Status legend: ✅ done · 🔨 build now (core) · ⏸ deferred (meta)

---

## CORE SYSTEMS

### 1. Player movement ✅(base) 🔨(sprint/stamina)
- **Proven:** Hytopia walk 3.5 / run 5.5 m/s (1.57×); Roblox walk 22 / sprint 32 studs/s (1.45×). Stamina gates sprint; gassed ≈ 0.4× / 14 studs/s. Jump ≈ 2 m. Facing snaps to movement (arcade).
- **UE target:** walk **500 cm/s**, sprint **750 cm/s** (1.5×), low-stamina ~350. Stamina 0–100, drain ~20/s sprint, regen ~18/s. `CharacterMovementComponent` (high accel, fast `RotationRate`).
- **Have:** ThirdPerson char @ 500 cm/s. **Add:** sprint + stamina.

### 2. Ball physics ✅(needs tune)
- **Proven:** oversized ball (Hytopia 40 cm dia / Roblox 70 cm), friction 0.35–0.4, restitution 0.5–0.6, **low linear damping (0.2–0.25 → rolls)**, low/zero angular damping (spin set cosmetically).
- **UE target:** diameter **~50 cm**, mass ~1–2 kg, friction 0.4, restitution 0.5, **linear damping ~0.25** (ours is 0.5 — lower it for roll), low angular damping.
- **Have:** `BP_SoccerBall` 36 cm, damping 0.5. **Tune:** size up, damping down.

### 3. Dribble / ball-carry ✅ (validated!)
- **Proven (Roblox `BallCarry.steer`):** `ballVel = carrierVel + (leadPointAhead − ballPos) × gain` — **feedforward + P-control** (exactly what we built). Offset **112 cm** ahead, gain **12**, max steer 1400 cm/s, **leash 390 cm** (auto-lose), **sprint knock-on +70 cm**. Lead clamped inside field. Hytopia uses a hard 70 cm teleport-stick.
- **UE target:** offset **~85 cm** (Chris likes tight), gain **~10**, feedforward ✅, add **sprint knock-on +~60 cm**, add **leash release ~350 cm**. Pickup radius ~250 cm; reception assist ×1.6 for intended pass target; can't claim a ball faster than ~1100 cm/s unless receiver/keeper.
- **Have:** `DribbleControl` (feedforward, offset 80, gain 6, gate). **Upgrade:** gain→10, sprint knock-on, leash/pickup, claim-speed gate.

### 4. Shooting (charge-and-release) 🔨 **biggest current gap**
- **Proven:** hold **1.5 s** to charge. Roblox speed **110→200 studs/s (≈6× sprint)**, arc 0.18; Hytopia impulse 1.5→5.0, vertical = power×0.4. **Distance shaping** (close = finesse pop-up ×1.25 arc; far = driven ×0.7 arc). **Overcharge penalty** > 0.85 (arc balloons + spread). **Aim assist:** snap to where facing crosses goal line, clamp inside posts, +10% pull to center. Optional curl on placed shots.
- **UE target:** charge 1.5 s; speed **min ~1500 → max ~4000 cm/s** (full ≈ 5–6× sprint — **way up from our fixed 1200**); upward arc ~15% of speed; distance shaping + light aim-assist to posts; overcharge spread.
- **Have:** fixed 1200 cm/s press-to-shoot, near-ball gate. **Build:** hold-to-charge + power curve + arc + assist.

### 5. Passing 🔨
- **Proven:** power by distance (Roblox `clamp(dist×1.3, 70, 130)` studs/s, arc 0.10, max range 110); **lead targeting** (aim where receiver will be: `receiverPos + receiverVel × (t×0.9)`); assisted target = best teammate by forward-progress/openness/facing.
- **UE target:** pass speed `clamp(dist×~3.6, 1000, 2500) cm/s`, arc ~10%, lead the receiver, auto-pick best teammate. (Left-click = pass, right/charge = shoot — like Hytopia.)

### 6. Tackle 🔨
- **Proven:** range ~200 cm, requires facing (dot > 0.2), knockback ~1000 cm/s + up, **victim stun 1.5 s**, attacker dash on tackle, ~2 s cooldown, i-frames while dodging.
- **UE target:** match the above; steals possession on success.

### 7. Header 🔨(later)
- **Proven (Roblox):** aerial balls above ~90 cm headed at ~2200 cm/s; flat attacking arc near goal, high clearance arc otherwise.

### 8. Nutmeg + skill moves 🔨 (we finally have a real spec)
- **Nutmeg (Roblox):** defender within **~200 cm** and **ahead (~60° cone, dot>0.45)** → poke ball through legs at **~2000 cm/s**, **stun defender 0.9 s**, dribbler **burst ×1.35 for 1.1 s**, **cooldown 2.5 s**, stamina 10. No defender → 1250 cm/s knock-and-run. **Add the GNARLY! style-point + VFX neither prior game had.**
- **Hytopia juke alt:** lateral dodge impulse (forward + sideways) with i-frames + dodge anim.
- **Skill moves (Roblox, unlockable — build a couple):** Elastico dash, Roulette (tackle-immune spin), Rainbow flick, Chop cut, Fake shot (stuns nearby defender).

### 9. AI players — movement & strategy 🔨
- **Proven:** role-based state machine on top of `MoveTo`/velocity. Roles: **GK, L/R back, 2 mids, striker** (6v6). Each role has formation position (fraction of pitch), **pursuit distance** (GK 6 → striker 26 studs), **pursuit probability** (0.12 → 0.42), **discipline** (0.95 → 0.62), teammate **repulsion** (spacing). State priority: stunned → keeper logic → has-ball (shoot if in range, pass if pressured, else dribble with a time budget) → opponent-has-ball (nearest presses+tackles, others drop home) → loose ball (nearest chases) → support. Keeper reacts ~3× faster.
- **UE target:** start with **one defender** (the MVP "cone/dummy") using chase+tackle, then expand to the 6-role table. Decision tick ~0.3–0.5 s. Pursuit/discipline per role as above.
- **Difficulty tiers (Roblox 5 leagues AMATEUR→LEGEND):** scale decision speed, run speed (0.92→1.10×), shot accuracy, keeper reach. **Start at AMATEUR.** (League *progression* is deferred; the difficulty *scaling* is core.)

### 10. Match flow & game clock 🔨
- **Proven:** halves (Hytopia 2×3 min, 2 min halftime), kickoff from center with a ~3.5 s exclusive first-touch, **golden-goal** option, restart from center after goals (conceding team). 6 v 6.
- **UE target:** GameState with match timer, halves, halftime, kickoff, score. Start with a single short period; add halves/halftime.

### 11. Goals, scoring & celebration ✅(reset) 🔨(detect/score)
- **Proven:** **sensor / point-in-box** on the ball at the goal mouth; **only a loose ball scores** (no own-goals via carry); debounce (~2 s); score++, credit last carrier; **celebration 1.5–6 s**; reset ball to center (our `ResetBall`); momentum/streak tracking (logged).
- **Have:** `ResetBall` API. **Build:** goal trigger volume → score → celebrate → ResetBall.

### 12. Set pieces & penalties 🔨
- **Proven (Roblox, full FIFA):** whole-ball-crosses-line detection → **throw-in** (touchline), **corner** (defender last touch on goal line), **goal kick** (attacker last touch); dead-ball freeze ~1.5 s + exclusive restart; **penalty** flow with `PenaltyUI`. Safety-net teleport if ball escapes/NaN.
- **UE target:** OOB detection on arena bounds → restart types; penalty mini-mode (aim + charge vs keeper). Build after the open-play loop.

### 13. Camera 🔨
- **Proven (Roblox `CameraDirector`):** dynamic soccer camera (follows play/ball, goal moments). Hytopia: "stronger camera feel" is a stated UE goal.
- **UE target:** start with the third-person camera (have it), then a director that frames player+ball and punches in on goals.

### 14. HUD & UI 🔨
- **Proven:** HUD (score, clock, stamina, **shot charge meter**), menus, set-piece UIs (penalty/corner), goal popups. Hytopia shows a charge meter filling over 1.5 s.
- **UE target (UMG):** `WBP_GN_HUD` — score, match clock, stamina bar, charge meter, **GNARLY!/GOAL! popups**. Build alongside the mechanics that need them.

### 15. Stadium & field 🔨
- **Proven:** built from code at runtime — pitch + **FIFA-proportioned markings** (penalty box, goal box, center circle, spots as fractions of length/width), boundary walls, goals, stands, **crowd**. Roblox 240×150 studs (67×42 m), goal 20×7 studs (5.6×2 m); Hytopia 89×59 m, goal 10×4 m.
- **UE target:** our `LVL_TestArena` is 50×30 m, goal ~12×6 m (a bit large — trim toward **~8×3 m**; field could grow to ~60×40 m). Add green turf + line markings + stands/crowd placeholders + better lighting. (We have greybox.)

### 16. Commentary & audio 🔨(later in presentation)
- **Proven (Roblox):** `AudioService` + crowd chants + **ElevenLabs TTS commentary** (`eleven_uploaded.json`) + goal SFX. Hytopia: kick/whistle/crowd SFX.
- **UE target:** kick/whistle/crowd/goal SFX + event-driven commentary lines. **Note:** project currently has **zero audio assets** — sourcing/importing audio is the one place we'll need to import (ask-before) or generate. Presentation milestone.

### 17. Powerups (arcade mode) ⏸/🔨-optional
- **Proven:** Speed (×1.4, 6 s), Mega Kick (×1.5–2, 8 s), Freeze, Shield, etc. Arcade-mode only; FIFA mode off.
- **UE target:** optional flavor; build only after the straight match is fun. Low priority.

---

## DEFERRED (the live-service meta — design noted, build LAST, per CLAUDE.md guardrails)
The Roblox build is 40+ scripts; most of this is meta. Do **not** build until the core match is fun:
- ⏸ Leaderboards · Tournaments · League promotion/relegation progression
- ⏸ Cosmetics store / kits / colorways · Badges/achievements · Quests/dailies
- ⏸ Player data persistence / accounts/save · Photo mode
- ⏸ Online / multiplayer / replication · Monetization · Analytics · Audio upload pipelines
- ⏸ Full 6v6 roster management, nations/leagues content, mobile/touch UI

---

## MILESTONE ROADMAP (broad, playable, blueprint-driven)
Each milestone ends playable + committed. Build in big batches; check in at milestone boundaries.

**M0 — Foundation ✅ DONE:** UE+MCP verified, arena greybox, `BP_SoccerBall` (physics + reset), controlled dribble, press-to-shoot (near-ball gate). 9 commits.

**M1 — Full open-play match loop 🔨 NEXT:**
- Tune ball (size ~50 cm, damping ~0.25) + dribble (gain 10, sprint knock-on, leash).
- Sprint + stamina. **Hold-to-charge shot** (power curve → ~4000 cm/s, arc, assist). Pass.
- **Goal trigger → score → celebration → ResetBall.** Match clock + kickoff + a short period. `WBP_GN_HUD` (score, clock, stamina, charge).
- → *Playable: dribble, pass, charge-shoot, score, see score/clock, reset.*

**M2 — Opponents & strategy 🔨:**
- One defender (chase + tackle) → expand to the 6-role AI table + formations + pursuit/discipline.
- Difficulty tiers (start AMATEUR). Tackle/steal, possession battles.
- → *Playable: beat a defender to score; difficulty scales.*

**M3 — Nutmeg, skills & set pieces 🔨:**
- **Nutmeg** (poke + stun + burst + GNARLY! style points/VFX). A couple of skill moves. Header.
- Out-of-bounds → throw-in/corner/goal-kick. **Penalty** mini-mode.
- → *Playable: the signature nutmeg + set pieces.*

**M4 — Presentation & juice 🔨:**
- Dynamic camera (goal punch-ins, slow-mo). Turf/markings/stands/crowd + lighting. SFX + commentary (needs audio import). Title/round UI. Capture a clip.
- → *Trailer-quality vertical slice.*

**Then:** revisit the Deferred list only if/when we want a live-service layer.

---

## UE asset plan (naming per CLAUDE.md §8)
- Blueprints: `BP_GN_PlayerCharacter` ✅, `BP_SoccerBall` ✅, `BP_GoalTrigger`, `BP_DefenderAI`, `BP_ArenaBoundary`.
- GameMode/State: `GM_GnarlyNutmeg`, `GS_Match` (clock/score). Currently using repointed `BP_ThirdPersonGameMode`.
- Widgets: `WBP_GN_HUD`, `WBP_Penalty`, `WBP_Popup`.
- Input: `IA_Shoot` ✅(asset), `IA_Sprint`, `IA_Pass`, `IA_Nutmeg`, `IA_Tackle`, `IA_ResetBall` (input wired via low-level node API — IMC editing not available through MCP).
- Materials: `M_Turf`, `MI_Turf_Green`, `M_Line`, etc. (use `M_FlatCol` from LevelPrototyping).
- Data: `DA_Difficulty` (tiers), `DA_AIRole` (role table) — once we move tuning into data assets.

## Key cross-project feel ratios to preserve
- Full shot ≈ **6× sprint speed** (shots outrun players). *(We're at ~1.5× — must raise.)*
- Dribble lead ≈ **2% of field length** (very tight). ✅ matched.
- Ball ≈ **30–50% of player height** (oversized/cartoony). *(Ours ~20% — size up.)*
- Gravity **heavy** (3–5× Earth) so flight is fast/flat, not floaty.
- Sprint ≈ **1.5×** walk; stamina-gated.
