# Stack & Breach (破城疊羅漢) — Game Design Document (GDD)

* **Version:** 1.0 (Publish-Ready 5-Fortress World Campaign)
* **Date:** December 13, 2026
* **Genre:** 2-Button Context-Aware Siege Arcade / Eye-Hand Coordination Tactics
* **Companion Title:** Offensive counterpart to *Riot Defender* (flipped perspective: 2D side-view assault on a central fortress)
* **Platform & Packaging:** Single self-contained HTML5 Canvas + Web Audio API build (`stack_and_breach.html`, zero external runtime dependencies, desktop keyboard + mobile touch)
* **Languages:** English (`EN`) and Traditional Chinese (`繁體中文 / TC`), switchable live with `localStorage` persistence

## 1. High Concept & Design Pillars

### Elevator Pitch

Command two flanking siege armies assaulting a central fortress using only two context-aware keys (`Z` for Left, `/` for Right). Combining the tactile 2-button simplicity of a Water Ring Toss handheld with the living human-pyramid climbs of *World War Z*, every key press is a Commander's war-cry that adapts to the battlefield in real time: dodge incoming boulders, stack full rows upward to breach the battlements, or misfire early and pull your rally back by 3 troop lengths.

### Core Design Pillars

1. **Strict 2-Button Purity:** No extra ability hotkeys or UI clutter. All tactical depth comes from split-attention visual reads across both flanks and crisp timing on `Z` and `/`.
2. **Context-Aware Agency Over RNG:** Every fortress defense has a readable, skill-based counter (boulders are dodged on sight; burning oil forces a flank pivot; archers create steady attrition pressure).
3. **Spatial Readability:** Braced foundation rows, active climbing rows, and surplus staging queues are strictly separated in position and color tint so tier counts are legible at a glance.
4. **Cultural Escalation:** Five distinct historical/mythic fortresses, each introducing one signature mechanical twist layered onto the shared 2-button loop.

## 2. Core Gameplay Loop & Control Specification

### Input Mapping

| Action | Keyboard | Mouse / Touch |
| :--- | :--- | :--- |
| Left Flank War-Cry | `Z` or `ArrowLeft` | Left HUD Pad or tap left half of canvas |
| Right Flank War-Cry | `/` (Firefox Quick Find prevented) or `ArrowRight` | Right HUD Pad or tap right half of canvas |
| Pause / Resume | `P` or `Escape` (auto-pauses on tab blur) | Top-bar `PAUSE` / `暫停` button |
| Start / Advance Stage | `Space` or `Enter` (when overlay is open) | Primary plaque CTA button |
| Campaign / Utility | — | Top-bar `MAP`, `繁中/EN`, `SFX ON/OFF`, `RESET` |

### 3-State Context-Aware Priority Order

Every press of `Z` (left) or `/` (right) evaluates the targeted flank in strict priority order:

1. **Priority 1 — Boulder Present (Active, Undodged):** All troops on that flank perform an immediate crouch/sidestep evade animation (`dodgeTimer = 0.65s`). The incoming boulder's reticle turns cyan and shatters harmlessly on impact (0 casualties). Increments `bouldersDodged` and `cleanStreak`.
2. **Priority 2 — Burning Oil Wall Guard (Stages II & V):** If boiling oil is currently pouring down that wall (`oilState === 'pour'`), stacking is blocked (plays `sfxFireHiss` + `WALL BURNING!` callout) without retreating troops, forcing the player to pivot to the opposite flank.
3. **Priority 3 — Full Tier in Breaching Area (`count >= required`):**
   * **Non-Apex Tier:** Locks the front `required` troops into a braced overhead-shield foundation row (`lockedRows`), increments `activeTier`, and boosts queued troop speed by `+24 px/s` (capped at `220 px/s`). Increments `perfectCheers` and `cleanStreak`.
   * **Apex Tier:** The top wave vaults over the battlements into the keep, dealing Castle HP damage, rallying `+7` morale reserves, and collapsing the pyramid by 1 tier so the assault continues smoothly.
4. **Priority 4 — Premature / Early Cheer (`count < required`, no boulder):** Resets `cleanStreak` to `0`, plays a discordant muted horn (`sfxCheerFail`), and pushes all active/marching troops on that flank backward by exactly **3 troop lengths** (`3 * troopSpacing`) with a `0.34s` stagger.

## 3. Combat Math, Scoring & Progression Systems

### Win & Loss Conditions

* **Victory:** Reduce Central Keep HP to `0`. Marks the fortress cleared (`★`), saves best completion time, unlocks/advances to the next fortress, and exposes a bilingual **Copy Result / 複製戰績** clipboard button.
* **Defeat:** `reserves <= 0` AND total living troops across both flanks (active + locked foundation rows) drop below `5` while `castleHp > 0`.

### Damage & Momentum Modifiers

| Mechanic | Trigger Condition | Effect |
| :--- | :--- | :--- |
| Standard Apex Breach | Apex tier cheered cleanly | `-35 HP` to Keep, `+7` Reserves |
| Pincer Breach | Opposite flank breaches within `4.0s` of previous breach | `-55 HP` to Keep, `+7` Reserves (`PINCER BONUS!` cue) |
| Powder-Keg Sapper Breach | At least 1 Sapper in the vaulting wave (Stages IV & V) | `1.85x` damage multiplier (`~65 HP` standard / `~102 HP` Pincer) |
| War Fever Streak | `3+` consecutive clean stacks or dodges (zero early retreats) | Displays `WAR FEVER ×N` pill and grants `+14%` troop march speed (`1.14x`) |

### Anti-Overlap Troop Staging Geometry

* **Breaching Area:** Distance `<= breachDepth` from the castle wall, marked by a glowing ground gradient and vertical dashed stake.
* **Active Climbing Slots (`idx < cap`):** Pack at distance `18 + idx * troopSpacing` from the wall and smoothly elevate to `groundY - activeTier * tierHeight`.
* **Surplus Staging Queue (`idx >= cap`):** Hold at `groundY` outside the dashed stake (`breachDepth + 20 + (idx - cap) * troopSpacing`) in muted bronze tint with a `+N READY` / `+N 待命` counter—preventing overlap with braced foundation rows.
* **Flank Cap:** Maximum `11` non-vaulting active troops per flank.

## 4. 5-Fortress World Campaign Specification

| Stage | Fortress (EN / 繁中) | Keep HP | Reserves | Tier Caps | Spawn / Arrow / Boulder | Wall X (L/R) & Battlement / Ground Y | Signature Mechanic |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **I** | Medieval Stone Keep / 歐洲石堡 | 200 | 120 | `5→4→3→2` | `0.62s` / `1.00s` / `5.0s` (`1.45s` flight) | `432 / 848` · `Y: 294 / 608` | Core loop: random-flank arrows (1 kill) & single boulders (5 kills) |
| **II** | Feudal Japanese Castle / 和風天守閣 | 220 | 130 | `5→4→3→2` | `0.60s` / `0.98s` / `5.4s` (`1.45s` flight) | `332 / 948` · `Y: 404 / 614` | **Boiling Oil Wall** every `8.2s` (`1.65s` warn + `2.5s` burn; blocks stacking & scalds exposed troops) |
| **III** | Egyptian Sun Pylon / 埃及太陽堡 | 250 | 148 | `5→5→4→3→2` | `0.56s` / `0.86s` / `5.2s` (`1.42s` flight) | `282 / 998` · `Y: 292 / 628` | **Taller 5-Tier Wall** + **Smart Sun-Guard Archers** (`72%` bias toward taller flank) |
| **IV** | Imperial Mountain Pass / 烽火雄關 | 280 | 155 | `5→4→3→2` | `0.56s` / `1.05s` / `5.0s` (`1.40s` flight) | `326 / 954` · `Y: 412 / 612` | **Powder-Keg Sappers** (`24%` spawn; `1.85x` breach dmg, explodes killing 1 neighbor if shot in zone) + **Twin Crossbows** (`40%` dual-flank volley) |
| **V** | Imperial Obsidian Citadel / 黑曜帝都 | 320 | 180 | `5→5→4→3→2` | `0.52s` / `0.90s` / `4.8s` (`1.42s` flight) | `382 / 898` · `Y: 356 / 614` | **Final Boss:** Oil (`9.5s`) + Smart Archers + Sappers + **50% Double Boulders** (synchronized `Z + /` dodge) |

## 5. Visual Direction, HUD & Feedback Systems

* **Logical Canvas & Scaling:** `1280×720` (16:9) high-DPI scaled Canvas (capped at `2x` DPR), centered in a `100dvh` responsive viewport with mobile breakpoints (`<= 760px` and `<= 580px` hiding secondary pills so controls remain clear on narrow screens).
* **Art & Silhouettes:** Five custom-painted 2D orthographic dusk/twilight fortress backdrops (`1024×576` JPEGs embedded as base64) with rising fire embers, animated Left/Right Commanders who thrust banners skyward with sweeping shockwaves, and distinct unit silhouettes (dark-iron braced base with gold-trimmed overhead shields, bright crimson active climbers, muted bronze surplus queue, and red-barrel Powder-Keg Sappers).
* **Progressive Castle Damage:** Stone wall cracks appear below `72%` HP, flickering rooftop siege fires ignite below `55%` HP (expanding to 3 fires below `30%` HP), and twin crimson siege banners rise atop the battlements upon victory.
* **Performance Guardrails:** Delta-time clamped to `dt <= 0.033s`; particle pool capped at `140` active particles.

## 6. Procedural Audio Architecture (Web Audio API)

All audio is synthesized procedurally on first user gesture (zero external audio assets) and routed through a `DynamicsCompressorNode` (`-14 dB` threshold, `4:1` ratio) plus a `0.65s` procedural outdoor convolution reverb tail (`28%` wet mix).

| Sound Function | Event | Synthesis Design |
| :--- | :--- | :--- |
| `sfxCheerSuccess` | Valid stack cheer | Deep Taiko drum + detuned unison/fifth brass war-horn rising by tier (`D3–B3`) + bandpass crowd roar |
| `sfxCheerFail` | Early retreat (`-3` troops) | Muted low brass drop + dull footstep stumble |
| `sfxArrowHit` | Arrow strikes soldier | High-bandpass air zip + armor thud |
| `sfxBreach` | Apex breach / Sapper / Pincer | Siege-ram sub-boom + cascading stone-crumble noise + triumphant brass fifth |
| `sfxWarn` | Boulder / Oil warning | Double kettle-drum tap + wooden catapult creak |
| `sfxCrash` | Boulder impact / Keg blast | Heavy sub-bass impact + dual-band rock/gravel shatter |
| `sfxFireHiss` | Oil pour / Burning wall block | Bandpass filtered flame whoosh |
| `sfxDodge` | Successful boulder evade | Upward bandpass wind swoosh + twin-sine metallic shield chime (`880 Hz` + `1320 Hz`) |
| `sfxVictory` / `sfxDefeat` | Stage clear / Fail | Rising 3-note brass fanfare vs. descending minor horn cadence |

## 7. Technical Architecture, Persistence & Publishing

* **Build Output:** `stack_and_breach.html` (single self-contained HTML file with inline CSS, JS, and 5 base64 backdrops: `stage1_eu.jpg` through `stage5_boss.jpg`).
* **Persistence (`localStorage`, guarded by `try/catch`):**
  * `stack_breach_lang`: `'en'` or `'tc'`
  * `stack_breach_cleared`: JSON object mapping cleared stage indices (`0`–`4`) to `true`
  * `stack_breach_best`: JSON object mapping stage indices (`0`–`4`) to fastest clear time in seconds
* **Social Sharing & Metadata:** Includes Open Graph tags (`og:title`, `og:description`, `og:type`), `meta description`, and a Victory **Copy Result / 複製戰績** button using `navigator.clipboard.writeText` with a `document.execCommand('copy')` fallback.

## 8. Post-v1.0 Expansion Roadmap

* **Endless Siege Mode:** Infinite scaling fortresses with 1-of-2 Command Decrees between keeps (e.g., *Reinforced Shields*, *Forced March*, *Wide Breach Zone*, *Sapper Squads*).
* **Additional Cultural Fortresses:** Greek Acropolis, Mayan Step Pyramid, Viking Timber Fort, or Arabian Desert Citadel.
* **Desktop / Steam Packaging:** Electron or Tauri wrapper with gamepad trigger bindings (`LT` / `RT`), Steam Achievements (*Zero Early Retreats*, *5/5 World Conqueror*, *Double-Boulder Master*), and speedrun leaderboards.
* **Riot Defender Crossover:** Unlockable flip-side mode or modern-day skin tying *Stack & Breach* directly into *Riot Defender*.