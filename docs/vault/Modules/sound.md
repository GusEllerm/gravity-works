---
livedocs: module
tags: [module, sound]
---
# Modules/sound

> [!abstract] Role
> Stage 5: synthesised sound and mix with a mute (brief §8 "Sound"). All audio is synthesized from code —
> zero assets, nothing licensed. Owner: Technical Artist.

## What it does

`src/sound/` is four files and a firewall: the three here, and the page-facing `mount.ts` (see SOUND AT
THE DOOR). `src/sound/voices.ts` holds every voice as a pure scheduling
function over a `BaseAudioContext`: `VOICE_GAIN` (the per-voice design ceiling table, nothing above 0.5),
`VOICE_NAMES`, the seeded PRNG `mulberry32` behind every noise buffer (so offline renders repeat), and the
voice functions — `launch` click, the sustained `startRoll` noise voice, piece `snap`, loop `ring` ping, cup
`cup` thud+bell, the fail trio (`whoosh` / `hum` / `hazard`), `chime` (1–3 star bells; its note count rides
on the function), the new-best-only `victory` arpeggio, `blipPlace` / `blipUndo`, and the bed voices
(`tick`, `bird`, `startRoomBed`). `src/sound/bus.ts` builds the master chain — `MASTER_CEILING` (-12 dBFS)
into a gentle `DynamicsCompressor` limiter, plus the convolver-free room in `makeRoom` (two damped combs →
two allpasses → tone) — and the loudness harness `renderVoice` / `renderAllVoices`, which render any voice
offline THROUGH that same chain and return measured peak and DC. `src/sound/sound.ts` is `SoundEngine`
(factory `createSound`): the AudioContext is constructed ONLY inside `unlock()`, which `mountSound` calls from the
first real gesture (autoplay policy); before that every method is a no-op, and a context that refuses to
start makes the engine `deaf`, never a crash. Mute and volume persist as `settings.sound`
(`SoundSettings` in `src/save/save.ts`) — an optional settings key, no schema bump, no migrade, the same
technique `calloutsSeen` used. Since the stage-7 program (engineering R8) the WRITE SHAPE of that
persistence is the build autosave's: `setVolume` (the slider's `input` storm — dozens of full
load-merge-writes per second at the old code) schedules a TRAILING write, one per drag burst
(`SOUND.VOLUME_PERSIST_MS` = 350, injectable `clock` in `SoundOptions` exactly like
`createBuildAutosave`'s), and `flushPersist()` rides the same lifecycle edges — mute (a discrete verb,
still an immediate persist that carries any pending volume in its envelope), `dispose`, and the
`pagehide` / visibility-hidden listeners `createSound` registers on itself (the module owns its own
durability; boot stays out of it). The persist goes through `saveSave`, so a volume write is a MERGING
write (R9): it can never clobber a build another tab just placed.

THE DETERMINISM FIREWALL (the stage-5 rule): nothing under `src/world`, `src/physics`, `src/render` or
`src/camera` imports `src/sound`, and nothing there is imported BY it — the import graph is hard-asserted
in `tests/unit/sound.test.ts`, so there is no call path from `World.step` into an audio node. Every sound
enters through a call at a boot/UI hook: the launch button, an edit burst edge in `builder.onChange`, the
Place/Remove buttons, and the terminal edge, `onRunEnd` in `src/pages/runEnd.ts` (which hands `finishRun` exactly the
fields the result panel prints — status, stars, new-best, hazard tally). The two continuous sounds read
only what the SCREEN renders: the car mesh's own on-screen speed (position delta / wall dt, fed to the roll
at ≤ 20 Hz by the engine's throttle — `SOUND.ROLL_UPDATE_HZ`, never per frame, never per step) and the
car's visibly inverted pose (`upAxisYOfQuat` < `SOUND.INVERTED_UP_Y`, one `ring` ping per loop edge, ≥
`SOUND.RING_MIN_GAP_MS` apart). `engine.frame` is called from the render loop AFTER the stepping block and
pulls nothing.

THE T1.1 VOICE MAP (stage-7 feel package) extends the same doctrine to the two silence holes the design
evaluation named: (a) the LANDING. `land` is a `cup`-family thud WITHOUT the bell, voiced per surface
(`LAND_SHAPE` in `voices.ts`: tile / porcelain / wood / concrete, plus wet / oil when the car lands INSIDE
a zone); the shell fires `SoundEngine.land(impulseNs, surface)` from the JuiceFeed's `landingSquash` hook
in `src/juice/layer.ts` — the impulse rides the event, the surface comes cheaply from the set id
(`surfaceForSet`) overridden by the zone the landing sits in (`surfaceForContact` + the wheel-line
`zoneAt` probe, since the zone boxes are deck-space bands 41 mm under the chassis centre). (b) MID-RUN
HAZARD CONTACT. The four contact ticks `splash` / `oil` / `magnet` / `whirl` fire on the RISING EDGE of
the grip dip the HUD's `hazardsTouched` tally already counts — `hazardContactVoice(zoneId)` classifies
the authored zone id in plain data (splash-patch-film-sprawl→splash, oil-stain-shop→oil, magnet→magnet,
whirl→whirl; the magnet/whirlpool slots ship loudness-ratified for zones the Level Designer has not
authored yet), so rolling through the splash no longer mutes exactly as the visual goes wet. The roll
voice is finally SURFACE-HONEST at its cheapest: `SoundEngine.setSurface(setId)` (called beside
`setBed`: at mount, and in the house whenever the room changes) scales the two roll cutoffs once per room (`ROLL_TONE` — porcelain hisses brighter than
concrete), never per frame. All five voices are event voices under the same `RUN_VOICE_CAP` guard; the
landing THUD survives reduced motion (a thud is not a motion).

REPETITION is guarded, not hoped for: `RUN_VOICE_CAP` counts event voices per run and DROPS (and counts in
`rejected`, and warns) any voice that fires more than 12 times in one run — voices attach to distinct
events by design, so the guard stays silent in play and red in test. The ambience beds (kitchen clock
`tick`, garden `bird`, the `room` tone bed, chosen by `setBed` from the level's set id) are spaced by their
scheduler's minimum gaps (`TICK_MIN_MS`, `BIRD_MIN_MS`), stop on mute, and pause while the tab hides.

## Measured loudness (Chromium OfflineAudioContext, the same chain the game runs — e2e asserts it)

Every voice peaks under the -12 dBFS ceiling with DC under 2e-4: launch -26.6, snap -20.1, ring -21.5, cup
-20.0, whoosh -22.0, hum -16.3, hazard -20.4, chime(3★) -15.5, victory -16.2, blips -25/-27, tick -36.9,
bird -24.5, room bed -42.2, roll -29.6 dBFS; and since the stage-7 feel package, land -20.8 (the harness
renders every surface and reports the WORST peak), splash -31.8, oil -33.6, magnet -22.7, whirl -31.8
The loudness assertion lives in `tests/e2e/sound.spec.ts`
because vitest's `node` environment has no WebAudio; `tests/unit/sound.test.ts` carries the in-process
halves (design-gain table, autoplay gate, repetition guard, 20 Hz throttle, bed spacing, mute persistence,
firewall).

## Guarded by

`tests/unit/sound.test.ts` (18 tests: the import-graph firewall, gain tables, no-context-before-gesture,
the repetition cap + reset-per-run, outcome→voice mapping, ≤20 Hz roll updates, one ring ping per loop,
kitchen bed spacing under a pinned rng + fake timers, mute/volume persist, deaf fallback, the
`settings.sound` save round-trip at v2, and since the stage-7 program the R8 burst proofs — 50
`setVolume` calls under a fake clock cost exactly ONE persist, `flushPersist` lands a pending drag
exactly once and the dead timer writes nothing, and through a real store a 20-event drag writes the
envelope once) and `tests/e2e/sound.spec.ts` (autoplay gate on trusted gestures;
every voice rendered offline under 0.2512 peak with |DC| < 0.005; a `?build=par` sound-on run that throws
nothing and trips no guard; mute honored across reload through localStorage) and
`tests/e2e/save-volume.spec.ts` (a keyboard drag then an INSTANT reload lands the value — the flush
rides the pagehide edge exactly like the build autosave).

## SOUND AT THE DOOR — the engine reaches the bare house (H2 program, 2026-10-13)

**The sound firewall is now a HOUSING law, not a boot law: nothing outside `src/sound/` may import
anything sim-touching, and the sim stays sound-free.** `src/sound/mount.ts` is the one page-facing
module — it owns the AudioContext unlock gesture (`window` pointer/key capture, the
`#gw-sound` wrap, the visibility auto-pause, the `window.__gwSound` seam) and BOTH mounts call it:
`bootGame` exactly where the inline block used to sit, `bootHouse` beside its camera. A static test
walks the RESOLVED import graph of every `src/sound/*.ts` — every page-layer import must land inside
the folder — which `src/boot.ts` alone could not see while `house.ts` pulled sim paths (mutation-
proved: one injected `import … from '../physics/sim.ts'` in `mount.ts` turns
`tests/unit/sound.test.ts` red). The sim never imports sound anywhere: the house's `soundFrame` only
READS the car's position and quaternion (`upAxisYOfQuat`) and hands numbers to `SoundEngine`.

**Where the sound comes from at the door (all of it in `src/pages/house.ts`):** `launchRun` fires the
LAUNCH VOICE and `beginRun`, and opens on the garage's bed and surface. The ROLL VOICE follows the car:
`screenSpeed` from its position delta (≤ 20 Hz, a pure read of drawn state) and `upY` from its own up
axis. Room beds switch where parcels CROSS: each approval in `probeStep` sets that room's bed and roll
surface. The terminal edge calls `finishRun` with the outcome fields only and hands the bed back to the
open window's room, or else to the idle bed: the deep-linked room, `kitchen` on the home route, `porch`
on the addressed house page. Opening a window while idle moves the bed there too. `setBed` stops only the
bed voice (`stopBedVoices`, the sibling of `stopBed`) so a room crossing MID-RUN never cuts the roll
voice. `state()` now reports `bed` (the silent-voice law says a resting room bed is audible NOWHERE —
the e2e test reads the name, never a volume).

**The premise beat is the one silence, and it unlocks the room.** `?boot=house&premise=1&sound=on`
holds the engine out of the scene — nothing is constructed, the chip sleeps — AND swallows the unlock
gesture (an autoplay-blocked context created inside the beat would start the whole film with sound,
which is the silence's own spec). When the beat ENDS on the player's own gesture, `mountTheDoorSound`
mounts the engine and replays that gesture into `unlock()` (a beat that ends by itself leaves the unlock to the next gesture): the same pointer path `unlock()` takes from a real click, so the film's
one click is what opens the room — and exactly one AudioContext is ever constructed (the tour hand-off
proves it: the premise page builds its sound once, and `?boot=house` alone never double-unlocks).

## Depends on / used by

`src/save` (settings persistence only). Used by `src/boot.ts` and `src/pages/house.ts`, both through
`src/sound/mount.ts` — the page wrapper the firewall test walks (see SOUND AT THE DOOR).
