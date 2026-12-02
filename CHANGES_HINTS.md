# CHANGES — Hint Logic (Review -1)

Source: **“Hindi Matra Train Activity (उ / ऊ): Hint Logic”**, Google Doc `13WqhpliETy…`,
read 2026-09-28. A verbatim copy is kept at [`1_SPEC/HINT_LOGIC_REVIEW1.md`](1_SPEC/HINT_LOGIC_REVIEW1.md).

This is the contract for the round **and** the scorecard it was checked against — the same
document on purpose. It does not supersede `CHANGES.md` (round 3); it sits on top of it, and
where the two disagree **this file wins**, because it is the later SME document.

**Status: 30 rows implemented and proved · 0 pending · 8 flagged for the SME · 2 VO clashes found and fixed.**

---

## Slide map

The doc numbers its own eleven screens. They are the eleven **test** screens of the build, in
order, and the word sets match item for item — nothing had to be interpreted to line them up.

| doc | build | module | correct answer |
|---|---|---|---|
| 1 | `G1` | TRAIN_TAP | पुल |
| 2 | `G2` | TRAIN_TAP | फूल |
| 3 | `G3` | TRAIN_TAP | सुई |
| 4 | `G4` | TRAIN_SORT · word | सुई, गुड़ → उ · सूरज, आलू → ऊ |
| 5 | `G5` | TRAIN_SORT · matra | ु → उ · ू → ऊ |
| 6 | `P1` | WORD_BUILD | पु→\_ल · फू→\_ल · सु→\_ई · पा = distractor |
| 7 | `P2` | TRAIN_SORT · picture | मुकुट, पुल → उ · कबूतर, तरबूज → ऊ |
| 8 | `P3` | SENTENCE_COMPLETE | खुश |
| 9 | `P4` | SENTENCE_COMPLETE | सुबह |
| 10 | `P5` | SENTENCE_COMPLETE | फूल |
| 11 | `P6` | SENTENCE_COMPLETE | तरबूज |

---

## What the three rungs now are

The shipped ladder was two rungs of the same kind — a sentence, then the same sentence with a
hand on the answer. Review-1 makes them three different **kinds** of help, and that, not the
extra clip, is the substance of this round:

| rung | kind | what happens |
|---|---|---|
| 1 | refocus | the wrong thing shakes, one line is spoken. **Nothing is marked and no hand appears.** |
| 2 | demonstrate | the screen *shows* — words read out with their matras lit, coach labels read with their marks conjured beside them, picture names read with their blanks blinking, the sentence read three times over with each option standing in the blank. Still no hand. |
| 3 | guide | the answer is named, it glows, the hand goes to it, and **everything else stops accepting the item.** |

---

## Common rules

| # | change | evidence |
|---|---|---|
| C1 | Hint 1 after the 1st wrong, Hint 2 after the 2nd, **Hint 3 after the 3rd** | ✅ driven wrong→wrong→wrong on all 11 screens: rung 1 emits no `hint_shown`, rung 2 emits level 2, rung 3 emits level 3, every screen |
| C2 | On drag screens the attempt count is **per item** and resets for the next | ✅ measured on `G4`: after one card was walked to rung 3, the next card played `vo_g4_h1` with no `hint_shown` and no lock |
| C3 | Nothing is tappable or draggable while any VO is playing | ✅ **three gaps found and closed** — (i) the tap coaches computed `pointer-events:auto` under `body.vo-lock`, held only by their own JS check; now named in the CSS gate (6 screens × every grabbable element = `none`, 0 leaks). (ii) the gaps *between* the clips of a rung-2 chain left the screen live. (iii) the tap coaches were live before their prompt had spoken. See **Two VO clashes** below |
| C4 | **After Hint 3 only the correct answer can be selected or placed** | ✅ measured on `G4`: a 4th drop on the wrong coach does not land, does not increment `state.attempts` (3→3) and emits nothing, while the right coach still accepts it. Tap screens retire both wrong coaches; sentence screens lock both wrong words |

## Screens 1–3 · `G1` `G2` `G3` — TRAIN_TAP

| # | change | evidence |
|---|---|---|
| 1a | Hint 1 VO → “फिर से पढ़िए। जिस शब्द में {छोटी उ/बड़ी ऊ} की मात्रा आ रही है, उस पर टैप कीजिए।” | ✅ `vo_tap_h1_u` · `vo_tap_h1_uu` |
| 1b | Hint 1 UI: soft shake on the wrong coach, **no** correct-answer highlight | ✅ rung 1 shows `is-out=0 hand=0 nudge=0` on all three |
| 1c | Hint 2 UI: read the three words **one by one**, glowing each word’s own matra | ✅ three name clips in order + `.is-read` + `.mh-ov`; मुकुट’s **two** ु are both marked (the ink mask covers every occurrence) |
| 1d | Hint 2 VO → “जिस शब्द में {…} की मात्रा है, उस पर टैप कीजिए।” | ✅ `vo_tap_h2_u` · `vo_tap_h2_uu` |
| 1e | Hint 3 UI: soft glow + hand on the correct coach; **the other two lock** | ✅ `is-out=2`, `nudge=1`, `hand=1` — see `_review_shots/hints/G1_rung3.png` |
| 1f | Hint 3 VO → “देखिए, ‘पुल’ में छोटी ‘उ’ की मात्रा है। ‘पुल’ पर टैप कीजिए।” | ✅ `vo_g1_h3` · `vo_g2_h3` · `vo_g3_h3` |

## Screen 4 · `G4` — TRAIN_SORT (word → matra coach)

| # | change | evidence |
|---|---|---|
| 4a | Hint 1 VO → “फिर से पढ़िए। शब्द में कौन-सी मात्रा है, देखिए और उसे उसी मात्रा वाले डिब्बे में डालिए।” | ✅ `vo_g4_h1` |
| 4b | Hint 1 UI: the mis-dropped **card** shakes on its way home | ✅ `.tr-cshake` — the coach already shook; makeDraggable clears the card’s transform before the module is called, so the card had no gesture at all |
| 4c | Hint 2 UI: read the mis-dropped word + glow its matra, then read **both** coach labels उ · ऊ | ✅ word clip + `.mh-ov`, then `vo_letter_u` + `vo_letter_uu` with `.tr-lblread` |
| 4d | Hint 2 VO, per word (4 clips) | ✅ `vo_g4_h2_{aaloo,sooraj,sui,gud}` |
| 4e | Hint 3 UI: glow the right coach, hand drags card→coach, **the other coach locks** | ✅ `hand=1`, `.is-nudge`, card bound to bin 1 |
| 4f | Hint 3 VO, per word (4 clips) | ✅ `vo_g4_h3_{aaloo,sooraj,sui,gud}` |

## Screen 5 · `G5` — TRAIN_SORT (matra → letter coach)

| # | change | evidence |
|---|---|---|
| 5a | Hint 1 VO → “फिर से देखिए। मात्रा को ध्यान से देखिए और उसे सही डिब्बे में डालिए।” | ✅ `vo_g5_h1` |
| 5b | Hint 2 UI: read उ then ऊ, and beside each **show and glow its matra** for a beat | ✅ `.tr-lblmatra.in` — see `_review_shots/hints/G5_rung2.png`, ◌ू lit beside ऊ |
| 5c | Hint 2 VO → “‘उ’ की मात्रा ‘ु’ है और ‘ऊ’ की मात्रा ‘ू’ है। …” | ✅ `vo_g5_h2` — **but see F6** |
| 5d | Hint 3: glow + drag-hand, other coach locks, per-matra VO | ✅ `vo_g5_h3_u` · `vo_g5_h3_uu` |

## Screen 6 · `P1` — WORD_BUILD

| # | change | evidence |
|---|---|---|
| 6a | Hint 1 VO → “फिर से देखिए। चित्र का नाम सोचिए और …” | ✅ `vo_p1_h1` |
| 6b | Hint 2 UI: read the three picture names in turn; the picture glows and **its blank blinks** | ✅ `.wb-read` + `.wb-blink` with `vo_name_{pul,phool,sui}` in order; a coach already filled is skipped |
| 6c | Hint 2 VO → “नाम ध्यान से सुनिए। …” | ✅ `vo_p1_h2` |
| 6d | Hint 3: glow the right blank, hand drags letter→blank, **the letter goes nowhere else** | ✅ `.wb-pulse` + `hand=1` + `vo_p1_h3_{pul,phool,sui}` |
| 6e | The **पा** distractor: at Hint 3 nudge the correct letter for the **next empty** blank | ✅ dropped पा three times → **पु** is called out, blank 0 pulses, the hand travels पु→blank 0, VO `vo_p1_h3_pul`. See `_review_shots/hints/` and the note below |

## Screen 7 · `P2` — TRAIN_SORT (picture → matra bogie)

| # | change | evidence |
|---|---|---|
| 7a | Hint 1 VO → “फिर से सुनिए। चित्र का नाम ध्यान से सुनिए और …” | ✅ `vo_p2_h1` |
| 7b | Hint 2 UI: say the picture’s name, **briefly show the word under it** and glow its matra | ✅ `.tr-revealword.in` + `.mh-ov`, removed again when the rung ends — **see F3** |
| 7c | Hint 2 VO, per picture (4 clips) | ✅ `vo_p2_h2_{mukut,pul,tarbooj,kabootar}` |
| 7d | Hint 3: glow the right bogie, drag-hand, other bogie locks | ✅ `vo_p2_h3_{…}` + `hand=1` + `.is-nudge` |

## Screens 8–11 · `P3`–`P6` — SENTENCE_COMPLETE

| # | change | evidence |
|---|---|---|
| 8a | Hint 1 VO, per screen — each asks its own question of the picture | ✅ `vo_p3_h1` … `vo_p6_h1` |
| 8b | Hint 2 UI: put **each** of the three words in the blank in turn and read the whole sentence | ✅ `.sc-blank.sc-try` + `.sc-opt.sc-trying` + `vo_pN_try_*` ×3 per screen (12 clips) |
| 8c | Hint 2 UI: soft glow on the named part of the scene | ✅ placed from fractions of the **artwork** and mapped through `object-fit:cover` in JS. Measured: P4 carries **two** regions (the sunrise and the clock), as the doc asks. See `_review_shots/hints/P*_rung2.png` — **and F8** |
| 8d | Hint 2 VO → “जो वाक्य सही लग रहा है, वही शब्द चुनिए।” | ✅ `vo_sc_h2`, shared |
| 8e | Hint 3: glow + hand on the right word, **other two lock** | ✅ `.sc-locked` + `hand=1` + `vo_pN_h3` |

---

## Flagged — decisions taken, for the SME to overturn if they disagree

| # | | |
|---|---|---|
| **F1** | **The hand moves from rung 2 to rung 3.** The shipped ladder puts the hand on the 2nd wrong (round-3 deck: “Hint VO should play. Show hand nudge on the correct answer.”). This doc makes rung 2 a demonstration and gives the hand to rung 3. | doc wins — it is the later document |
| **F2** | **The hand on practice screens.** Ruling [28f] (Yasir 2026-07-28, re-confirmed 2026-09-23) allows the hand in tutorial and guided and **never in practice**. Doc screens 6–11 are all practice and all ask for a Hint-3 hand. | **implemented per the doc.** [28f] is not edited — it is enforced at `pointNudgeAt`, the single choke point, and `withHand3()` widens the phase set around that one synchronous call. Set `scaffold_rules.hand_on_hint3` to `false` and [28f] applies exactly as before, with the glow carrying rung 3 alone |
| **F3** | **The word on the picture round.** The round-3 deck: on `P2` “the word should not be displayed at any point.” This doc’s Hint 2 shows it briefly under the picture. | doc wins; shown only for that one beat, then removed |
| **F4** | **Retiring the last-tapped coach.** [r20] (Yasir: “disable only the cart on which we tap on last”) was written when the 2nd wrong was the **last** rung. Under the new ladder it greyed out one of the three words rung 2 is about to read aloud — measured on `G2`: गुड़ sat at `grayscale(.5) opacity(.45)` while its own clip played. | **moved to rung 3**, where the doc asks for it anyway and asks for all of it. r20’s concern — that the child must still have a choice — is what rungs 1 and 2 now protect: nothing is taken away until the answer is being named outright |
| **F5** | **“Correct on the 3rd attempt → no praise VO.”** With a third rung a child can now reach a 4th attempt. | unchanged: any item missed twice or more is still won silently |
| **F6** | **`vo_g5_h2` contains two bare combining marks.** The doc writes “‘उ’ की मात्रा ‘ु’ है और ‘ऊ’ की मात्रा ‘ू’ है” — and a synthesiser has nothing to say for a mark with no consonant under it, so the clip may read as the same sentence twice. | shipped **as written** (this build does not rewrite the SME’s Hindi to dodge a TTS limit) and flagged instead. The **visual** half of that rung shows ु beside उ and ू beside ऊ and carries the distinction on its own. ⚑ wants an ear |
| **F7** | **The order the three sentences are read in.** The doc lists them in a different order on each of the four screens (correct last on 8 and 11, first on 9 and 10). The options are shuffled per run. | read **left to right as they stand on screen** — the only order the child can follow |
| **F8** | **The scene glow is a ring, not added light.** The first cut used `mix-blend-mode:screen`; measured, it moved the panel by under 2 grey levels, because all four regions are already bright — a sunrise, a white clock face, a lit cheek, a bed of yellow flowers. | redrawn as a soft amber ring with a wash inside it. Measured after: 11–12 grey levels inside the ring against 1.7–5 over the panel |

---

## Two VO clashes, found by measuring

The house rule is that two clips never sound at once, and nothing in the bundle enforces it —
every clip exists, is the right length, and plays. Running the overlap instrument over the **hint**
chains (the shipped one only walks each screen's arrival) found two:

**A demonstration is a chain, and its gaps unlock the screen.** Between the clips of a rung-2
chain `isPlaying` is false, so `body.vo-lock` comes off and the screen is live again for a few
hundred milliseconds at a time. A child who acts in one of those gaps starts rung 3 on top of the
rest of rung 2. Measured on `P2`: `vo_p2_h2_kabootar` and `vo_p2_h3_kabootar` overlapped by
**3.9 seconds**. **Mine** — the old ladder's rungs were single clips with no gaps to fall into.
A demonstration now holds the screen for its whole length: `state.revealing` (which `makeDraggable`
already honours, so a drag cannot even start) plus a `hintBusy` flag on every tap path, cleared
together when the chain ends and reset by `newVoEpoch()` on every mount.

**The tap carts were live before the question was asked.** On `G1`–`G3` the coaches are tappable
from the moment they mount, but the prompt is not spoken until the train finishes arriving. Tap in
that window — while the words are still held at `opacity:0` — and the hint plays to a child who has
not been asked anything yet, and then the prompt starts on top of it. Measured: **2.5–3.2 s** of
two voices on all three. **Pre-existing**, nothing to do with this round, but it is in the code
this round edits. The carts now arm in the same tick the prompt starts.

Re-measured after both: **0 clashes** across all eleven screens' hint chains, and 0 across the
entry chains (`_verify_vo_overlap.py`, unchanged).

---

## Voice-over

**58 new clips**, Gemini TTS, voice **Leda**, `--ext ogg`. The builder deleted the 13 clips whose
text this round changed or whose id is gone, so exactly what moved was re-recorded and every
unchanged take was left alone.

`_verify_assets.py`: **0 FAIL · 1 WARN** (the WARN is the standing `vo_pair_*` em-dash risk from
round 3, not new). Two clips were re-recorded after the first pass measured them short —
`vo_p3_h3` (1.01 s → 3.25 s) and `vo_g1_h3` (2.25 s → 4.13 s, against siblings at 3.89 s and
4.29 s).

⚑ **EAR-CHECK** — eight clips came back on a fallback voice or through a style wrapper, so their
timbre may not match Leda: `vo_g4_h3_sooraj` (Kore), `vo_p2_h2_tarbooj` (Aoede), and
`vo_g5_h3_u`, `vo_p2_h2_mukut`, `vo_p2_h2_pul`, `vo_p2_h2_kabootar`, `vo_letter_u`,
`vo_letter_uu` (wrapped/Despina). The two `vo_letter_*` clips are single letters — “उ” and “ऊ” —
which the model refused outright on the primary voice; `vo_letter_uu` took three attempts.

---

## How this was checked

Not by reading the diff. Three harnesses, all in the session scratchpad:

- **`drive_ladder.py`** — mounts each of the eleven test screens, gets it wrong three times, and
  records the clips spoken in order, the `hint_shown` levels emitted, and every hint state that
  appeared *at any point* (sampled on a 40 ms timer, because a rung-2 state lives exactly as long
  as the clip it accompanies and is gone before an after-the-fact query can run).
- **`verify_extras.py`** — the four things a straight run cannot reach: the per-item reset, the
  post-rung-3 lock (including that refusing is **not** counted as another attempt), the VO gate,
  and the पा distractor path.
- **`glowpx.py`** — shoots the scene panel with the glow up and again with it removed and reports
  the mean absolute difference inside each region against the rest of the panel. This is what
  caught F8; the ring passed where the blend had not.
- **`happy.py`** — the path that matters most, and the one a hint round is most likely to break:
  answer **correctly, first time**, on all eleven screens. Three of the four modules had a lock
  check added ahead of their judgement this round, so this proves a child who is simply right
  still finishes. All eleven fire their own first-try signal; the eight drag and sentence screens
  go on to `slide_completed`, and the three tap screens unlock आगे and wait for it, which is what
  `finishSlide` has always done.

Three harness faults were found and fixed before any of the above could be trusted, and each one
had been reading as an engine fault: a synthetic tap that fired the decision **twice** on the
sentence screens; `idle()` reading `window.state` when `state` is a top-level `let` and so lives
in the global *lexical* environment, not on `window`; and treating “nothing is playing” as “the
screen is ready”, which let the harness act while the train was still sliding in — on `P1` the
drop landed on the **correct** blank and the first “wrong” attempt was a win.


---

# r65 — eight notes, 2026-09-28 (afternoon)

| # | ask | what was done | evidence |
|---|---|---|---|
| 1 | inverted commas on the letter in the tap-screen headings (pages 6–8) | `छोटी “उ” की मात्रा …` / `बड़ी “ऊ” की मात्रा …` — on screen only; the recordings say the same words, so no clip moved | heading read back from the DOM |
| 2 | **the matra highlight is misaligned**, in coaches and on option cards alike | Your diagnosis was exact. [r13] cut a mask on a *canvas* (its own font string, its own hinting) and laid it over the page's glyph — two renderers, two shapes. The mask is retired; the overlay is now the page's **own text drawn again in orange**, clipped to the band under the baseline of the cluster carrying the mark, so it cannot be out of register with itself. A second fault sat underneath: the 100 px strut that measured the baseline **wrapped to a second line** inside a 22 px-wide card label, so on every snapped card the orange landed a full line off. Zero-width strut now. | measured: coach word पुल — orange bbox `1007..1026 × 379..391` on navy mark `1008..1025 × 380..391`, **0 navy px left** under the baseline; card label सूरज (snapped, scaled) — exact, see `r65_align_card_zoom.png` |
| 3 | no `sfx_train_arrive` anywhere | the call in `buildTrain` is gone and so is its helper; the file stays on disk in `COPY_AUDIO` | 0 occurrences in the served page; never in any play log |
| 4 | page 10's shown matra is red; make it the highlight orange | `.tr-lblmatra` → `var(--matra-hi)` | computed `rgb(255,138,0)` |
| 5 | page 12: the lent word falls out of the option box | the picture lifts 15 px while the word is lent and the word sits inside the card's foot; both return when the beat ends | word box `623..652` inside card `548..660`, below the picture's foot |
| 6 | pages 13–16: drag-and-drop only; a tap must not answer | a tap now only **speaks** the word (the SME's "when an option is tapped, play the word VO"); the judgement lives in the drop handler alone | tapping the correct word on P3 and P6: not answered, not locked, only `vo_name_*` played |
| 7 | the new seeking-and-speaking Swifty on the transition, synced to VO | the GIF (9.7 MB, 1500², bird in 58 % of the frame) is cropped to the bird and re-encoded as **animated WebP, 2.86 MB** — a transparent sprite cannot frame-difference as GIF (the re-encode came out *larger*); source kept in `1_SPEC/game_art_src/gate/`. Frame-timed: she rises, peeks, rises again, and her mouth first moves at **3.82 s**; the gate now holds the VO until then (`CARD.gate.talk_at_ms`). The engine's own slide-up is off for her (the rise is in the art) and the height clamp applies to the bird, not an empty square. Additive: a card without `CARD.gate` gets the stock bird and timing | measured VO start **3 825 ms** after the gate opened; `r65_gate_1_seek / 2_peek / 3_speak.png` |
| 8 | the new play button | `play_btn.svg` replaces the pill, `play_btn_disabled.svg` while the greeting is still speaking; the earned idle pulse is kept; the pill's 186 px min-width removed so the disc is a true 116 px circle | computed: 116×116, correct SVG in both states, no `::after` glyph |

**Harnesses** (`drive_ladder.py`, `happy.py`, `overlap_hints.py`) now *drag* on screens 13–16, because tapping no longer answers there.


## r66 — the gate lag

Yasir: "slight delay in playing swifty gif and its VO in transition screen". Measured at a
tablet-like 8 Mbit/s: the bird was still downloading when the child pressed play, so the gate
opened on an empty frame, she appeared **4.7 s late**, and the VO then played **~3 s before her
mouth moved** (its clock ran from the gate opening, not from her). Three fixes:
the art is fetched at high priority **as soon as the card is parsed** (not after every other
asset); it is re-encoded at 440 px tall (**2.86 MB → 1.54 MB** — it renders at ≤ 290 CSS px); and
the talk clock starts **when the image has loaded**, with a 4 s cap after which the line plays at
once. Re-measured twice on the same link: bird ready at the instant the gate opens, VO
**3 822 / 3 829 ms** after it — on her first mouth movement.


## r67 — a still side painting for the runner: tried and REVERTED

Tried: one static jungle painting down both sides (Temple Run framing), a road a third broader,
the scrolling grass and streaming roadside objects removed, the camera held still. Yasir: "it
looks like the character is running on the treadmill" — with nothing beside the road moving, the
eye has no second speed to measure the run against, so the paving slides under Swifty while the
world holds still. Reverted: the game source is restored from commit `3473794`, the painting is
out of the bundle (kept as `1_SPEC/game_art_src/side/bg_side_keyed.webp`), and the runner is back
to the committed frame. r66 (the gate fix) is kept.

Found on the way: `4_ENGINE/inject_train.py` left the padding of its previous injection behind on
every run, so each rebuild added blank lines to the engine. It now removes the block together
with its padding; three consecutive injects leave the engine byte-identical.


## r68 — the valley bridge

Yasir supplied a valley video (only the waterfalls move) and a painting of the bridge.

**Background:** the video, drawn into the canvas every frame, muted, looping. Re-cut by
`1_SPEC/prepare_bridge.py`: audio dropped, the last second cross-faded into the first so the 9 s
loop has no seam (1.8 grey levels, i.e. compression noise), **4.7 MB -> 1.5 MB**. Its sun is pinned
to the game's vanishing point (measured: centre 0.525 of the width, horizon 0.40 of the height),
so the bridge runs into the sun. A poster frame shows until the video can play, and the video is
paused with the music when the lesson leaves the screen. Verified playing: with the world frozen,
the waterfall's pixels still change.

**The bridge is built, not pasted.** Drawn as a still, his painting would be r67's treadmill again;
scrolled as a floor, its upright posts grow ~2x too fast on the way in. So it is the style
reference for three parts (`1_SPEC/gen_bridge_parts.py`): a top-down slab tile (mirrored down so its
rows meet), one post, and one parapet section (keyed, cropped to its solid rows, mirrored across so
its ends meet). The game lays the deck in perspective as the road was, draws the parapet's inner
face in thin upright slices clipped to its exact outline, and stands the posts at a steady beat
along both edges - the posts streaming past are what says "travelling". The camera sway stays: the
valley is at infinity and does not shift, the bridge does. Deck is 1.22 lane-widths either side
(was 1.08) - a little broader, with room between the portals and the walls.

The grass, scattered trees/bushes/pillars, hedge and railing are off while the bridge is on; with
the bridge files absent the game is what it was. Frame cost: overdraw **2.28x** (committed game
6.38x), 271 draw calls. Full playthrough reaches the level card.

Also fixed: `embed_matra_runner.py` wrote its outputs with Windows line endings, so every rebuild
showed ~14,000 changed lines in `train_modules.js` / `train_styles.css`. It writes LF now.
Sources (video, bridge painting, generated candidates) are in `1_SPEC/game_art_src/bridge/`, not the bundle.


## r69 — the parapet redrawn; pillars removed

Yasir: "remove the pillars and why this railing looks distorted and low quality".

- **Pillars off** (`SHOW_POSTS = false`; the code stays). The wall's blocks and carved panels scroll
  past along both edges at the deck's speed, which is the near motion the posts were carrying.
- **Why it stepped:** the wall's inner face was drawn in upright slices scaled straight up and down,
  so inside each slice every stone course was LEVEL while on the face it slopes to the vanishing
  point - a staircase. Each slice is now sheared by an affine transform to the face's mid-height
  slope, so a course leaves one slice where the next picks it up (leftover under a pixel at 5 px
  slices). Composed with the current transform, so the walls still shake with the frame.
- **Why it was soft:** the texture had been shrunk to 240 px and the nearest wall is ~500 device px
  tall. It ships at its painted height (3168x384) now, with two pre-shrunk copies so the far wall
  does not shimmer (canvas has no mipmaps).
- **Blue hairline at the wall's foot:** deck and wall both had soft clip edges on the same line, so
  the lake showed through. The deck now runs 3 % under the wall.
- **The deck, same class of fault:** it was rendered at CSS resolution and stretched 2x on a 2x
  screen, with 4-row bands that drew each diagonal slab joint as a staircase. Device resolution,
  1-row bands now. (A variable-name collision in `bands()` was caught by the fill measurement on
  the way: the new scale parameter shared the name of the tile-wrap offset.)

Cost per frame: sprite overdraw 2.03x, fill overdraw 1.81x. Full playthrough reaches the level card.


## r70 — new background music

Yasir: "generate a better bgm for the game just like subway surfer, kid friendly and not dull".

An **original** piece in that spirit (nothing taken from Subway Surfers, which is copyrighted),
composed and rendered in code by `1_SPEC/gen_bgm.py`: 112 BPM, C major over C-G-Am-F; punchy kick,
clap on 2 and 4, busy hats and shaker, a bouncing octave bass and off-beat chord stabs pumped by the
kick, a bright singable pulse lead with a dotted-eighth echo, bells answering it. 32 bars (68.6 s)
in four sections - groove + tune, hook, a breakdown that builds back up, everything - ending on a
drum fill into bar 1. Rendered twice end to end and the second pass kept, so the file is circular
to the sample; the browser decodes it to exactly 68.571 s, i.e. no encoder padding and no gap.
Measured: RMS -14.3 dBFS, crest 13.3 dB, 0 clipped samples, the breakdown 4 dB down. 978 KB (Vorbis).

It plays through the existing music bus, looped on the audio clock (an `<audio loop>` leaves a gap
at the wrap), so it still fades up, ducks under every spoken word (bus 0.28 -> 0.07) and stops
with the lesson. Until the file decodes, or if it ever fails, the old synthesised bed plays, so the
game is never silent. Verified in the browser: decoded, stereo, playing, ducked under the opening
instruction and up to full level after it.


## r71 — Yasir's music at 60 %, ducking under every voice and effect, cartoon hit/fall

**The music.** His `game_bgm1.mp3` is 11 min 15 s and 11.6 MB - two pieces joined by a gap at 1:34 -
mastered loud (-12.6 LUFS) with peaks over full scale. A level lasts a couple of minutes and a
file that long cannot loop cleanly, so the game plays a **seamless loop cut from it**
(`1_SPEC/prepare_bgm_loop.py`): tempo measured at ~94 BPM, and out of every start and whole-bar
length in the steady stretch 1:40-3:52 the pair whose seam sounds most alike was taken -
**1:52.1 -> 3:44.5, exactly 44 bars (112.3 s)**, 0.966 similarity, aligned to the sample and joined
with a 0.4 s equal-power crossfade. **1.87 MB** instead of 11.6. His mastering is untouched; the
60 % is a gain in the game. The full file is in `1_SPEC/game_art_src/bgm/`.

**Levels, from one controller.** Every source claims the duck under its own name, so one ending
cannot lift the music while another is still going: someone speaking -> 0.15 (a quarter of 0.6);
a sound effect -> 0.30 for its length; neither -> 0.60. Speech covers the game's own voice lines
AND the lesson's instruction that opens the game - which was never ducked before. That one is
watched off the engine's own "a clip is playing" flag every frame, not off a timer: measured, the
instruction can start seconds after the game mounts, and a timer had already released the duck.
Measured in the browser: 0.15 for the whole of the instruction (vo-lock on 11.5-15.2 s), back to
0.6 after it, 0.15 under the voice lines after each hit, 0.30 through the fall's effects.

**Hit and fall.** Every wrong-portal hit gets a cartoon **bonk** (a hollow wooden knock). The fall
that ends a run adds a **slide whistle** falling 2.5 octaves while she tumbles and a **boing** as she
lands on her seat, timed to the fall sheet; her "try again" line now waits 1.35 s for them instead
of being talked over. All synthesised in WebAudio - no files.


## r72 — music to 80 %

Yasir: "60% isn't enough make it 80%". Bus level 0.60 -> **0.80**; the ducks keep their proportions: a quarter under speech (0.20), half under an effect (0.40). Peak headroom at 80 %: -2.9 dBFS after the master gain.


## r73 — cover title image, smoke off the title, speaker disabled during VO, new feedback sounds

- **Cover title:** `title.png` (trimmed to its ink, 1200x341) replaces the text title; original kept
  in `1_SPEC/game_art_src/cover/`.
- **Smoke:** the steam rose 0.62 of the train's height - on the cover, straight into the title.
  On the cover only it now rises 0.38 of that with slightly smaller puffs, and the title sits above
  the train (z 6). Measured over 40 samples of the arrival: 0 visible puffs over the title.
- **Speaker buttons** (header chip, tutorial-card chip, cover chip): no pointer events and dimmed
  (opacity .45, greyed) while any clip plays, driven off the engine's `vo-lock`; back to normal the
  moment it ends. Measured on the cover and on a lesson screen, during and after VO.
- **Feedback sounds:** the lesson never played its sfx_correct/sfx_wrong files - right and wrong
  answers went through two synthesised tones. Yasir's `correct.mp3` / `incorrect.mp3` replace them on
  every screen (7 + 7 call sites in the train module set) and in the runner (decoded buffers through
  the effects bus, so they duck the music). Levelled first: correct was -8 LUFS with peaks over full
  scale and incorrect -14.2, so both are now -15 LUFS (`sfx_fb_correct.ogg`, `sfx_fb_incorrect.ogg`,
  declared in the card so they preload). The synthesised tones stay as the fallback. Verified: a
  wrong tap plays sfx_fb_incorrect, the right one sfx_fb_correct; the runner fetches both.


## r74 — text title back, cover train lifted

Yasir: remove the title image and bring back the original text; move the train a little up.
The image injection is gone and the text title is back (the image is kept in
`1_SPEC/game_art_src/cover/`). The cover train is lifted 22 px (`position:relative`, so nothing
else on the cover moves). The title stays layered above the train, and because the chimney is
now closer to it the plume is shorter again (0.26 of its activity-screen rise).


## r75 — cover steam out of the chimney's mouth

Measured with the plume frozen: the puffs were born 6 px down inside the yellow chimney cap and,
with the short rise, sat on it like a blob. On the cover they now start at the rim (7 px higher),
climb a little further (0.36 of the activity-screen rise) and lean 14 px back-left - away from the
title, which begins just right of the chimney. The faintest top puffs reach the empty lower-left
corner of the title's layout box but stay clear of the letters, and the title is layered above them.


## r76 — the runner speaks in the lesson's voice

Yasir: the runner's TTS "does not feel good and appealing" - generate Indian Hindi TTS.

**Why it sounded robotic:** none of the runner's 54 lines (8 game lines + 46 words) had ever been
recorded. Every one fell through to the device's built-in speech synthesiser.

**Recorded:** all 54 with Gemini TTS in **Leda**, the lesson's own narrator, so the game sounds like
the rest of the lesson. The first pass put 13 clips on fallback voices (Kore / Despina) and refused
one (मधु) - a game that changes narrator word to word sounds broken - so those were re-taken in
Leda only, with small punctuation variants, until each landed (मधु on the 6th try). Then every clip
had its dead air trimmed (16.6 s in total), was levelled to the lesson's VO loudness (-16 LUFS) and
encoded mono Vorbis: 54 files, 512 KB, in `assets/MatraRunner/voice/`. No take is truncated
(fastest 0.060 s/char against the lesson's 0.069 norm). Recording card kept in
`1_SPEC/game_art_src/runner_voice/runner_voice_card.json` - `gen_tts.py <card> --voice Leda --ext ogg`.

**Register:** the game's lines were तुम-form (चुनो / देखो / कोशिश करो). The SME's round-3 rule is आप
throughout, and the lesson build fails any clip with a तुम form - these only escaped because they had
never been recorded. They are recorded, and shown, as चुनिए / देखिए / कीजिए.

**The player, fixed twice over:** it created each clip on first use and gave up after 700 ms,
falling back to device speech and marking the word missing for good (five words did in one run);
warming 54 `<audio>` elements instead did not work either (the browser fetched 33). The clips are
now decoded into memory at boot and played through the game's audio engine, like the music and
effects. A line cut short can no longer start the next one on top of a new line. Verified in two
full runs: 54/54 fetched, **0 device-speech fallbacks**, no console errors.

## r77 — menu jumps go quiet, no first-draft flash, no panels in the game, one word spoken

**1. Skipping pages with the menu.** Nothing on the jump path stopped sound: the page left behind
kept talking (up to 3.4 s into the next page), the cover greeting ran on over page 1, and the
train's chug / whistle carried over. Now arriving on any page stops the engine's voice and every
train sound still playing (`mountSlide` → `stopAudio()` + `__stopLessonSfx()`; train sounds are
tracked while they play). A jump also cancels a phase transition in flight, which would otherwise
mount the page it was heading for on top of the chosen one. The normal flow is unchanged.
Also: the engine's 7 s "idle" reminder replayed the game page's instruction over the running game
(the child steers with keys/swipes the engine never sees) — the game page is now excluded, like
the celebration. Verified with real playback over 3 jump runs: zero clips from a page left behind.

**2. The first-draft game on entry.** On a first visit the runner drew its code-only fallback
(night sky, flat road, placeholder tiger) for ~0.8 s while its art downloaded. A curtain in the
valley's colours now covers the game until the first frame's art is in (capped at 3.5 s), then
fades; and 10 s after the lesson opens, the game's art, music and video are fetched quietly into
the cache so on a normal run the curtain barely shows. Cold load (cache off): curtain only, then
the real bridge — no first-draft frame.

**3. No instruction panels.** At the end of a level the screen blurs and dims and only the voice
plays: «वाह! अब इस लेवल को पार कीजिए।» + the next goal, then the next level starts. The fall
and the end of the game veil the same way; no card is shown anywhere (the win screen element is
kept, hidden, because the lesson listens for it to move on). New clip `level_next.ogg`.

**4. The voice.** Goals are now «छोटी उ की मात्रा वाले शब्द पकड़िए।» / «बड़ी ऊ की मात्रा वाले शब्द
पकड़िए।» (re-recorded in Leda, -16 LUFS). At each pair of portals only the TARGET word — the one to
catch — is spoken. The first goal waits for the lesson's own instruction to finish instead of
speaking over it.

## r78 — the game's voice plays, every target word is heard, one portal colour, wider spacing

**Why no VO played.** Two causes. (a) Opened as a file (double-clicked, `file://`), the browser
refuses `fetch()` of local files, and the game loaded its voice, music and feedback sounds only
that way: the voice fell to the device's TTS, which has no Hindi voice on Windows (silence), the
music to the synthesised bed, the feedback to synthesised tones. They now play through `<audio>`
elements there, as the lesson's own voice always has. The music keeps its 80 % level and its duck
under voice/effects (its volume follows the music bus). (b) Even on a server, each target word was
spoken while the previous pair was still ahead, and passing that pair stopped the voice for its
feedback - cutting the word off. From the second pair on, no word was heard.

**Now:** the word to catch is spoken only for the next pair, after the previous pair's feedback.
If it has not been heard to the end by the time its pair is two-thirds of the way in, the run
eases to a fifth of its speed until it has (at most 7 s). Verified, file:// and http, 9 pairs
each including two wrong answers: every word heard, 4.0-5.4 s before its pair arrived.

**Portals:** both the same (the golden variant is no longer used); only the words differ.

**Spacing:** pairs are 1.05 of the road apart instead of 0.52 - about 6.5 s from one pair to the
next. A level no longer makes one spare pair at its end. After the veil, the next level's first
pair starts nearer, so its word follows the goal by about two to three seconds.

## r79 — the level transition's voice gets the stage; the target word plays at the portal

**The transition.** «वाह! अब इस लेवल को पार कीजिए।» started in the same instant as the level-up
chime, while the last «शाबाश!» was being cut off, and the music rose in the gap between the two
lines. Now: «शाबाश!» is heard out, then the screen veils and the chime plays, and a second later
the two lines are spoken with the music held down (0.18) for the whole transition.

**The target word** is spoken as its pair comes near (0.62 of the road - about 3.5 s before it
arrives, the word ending ~3.3 s before), only after 0.7 s of quiet, and never over the lesson's
voice. After a wrong answer the feedback ends on the missed pair's right word («सही शब्द है
सूरज»); the next target used to follow within 0.3 s - two words back to back - and now waits
1.5 s of quiet (measured 1.7-1.8 s). If its word is late the run slows until it has been heard.
After the transition, level 2's first pair starts nearer so its word follows the goal sooner.
Verified in a visible Chrome with real clicks and key presses (normal autoplay rules), opened as a
file and from a server: every line played, no refused play, 8/8 target words heard 3.0-3.7 s
before their pair.

## r80 — why the voice worked here and not in manual testing; the game's sounds cache-busted

**Cause.** Manual testing is on the Vercel deployment (hi-02-h11-l02-s02-dev-handoff.vercel.app),
which deploys from GitHub - and r77-r79 were never committed. Checked on 2026-09-29: the live
page is the r76 build (speaks both portal words, no level transition line), `level_next.ogg` is
404, and `goal_u.ogg` is the old take (22 KB against 26 KB here).

**Second trap.** vercel.json serves `/assets/` as `immutable` for a year. The lesson's own clips
carry `?v=<hash of the audio folder>` (r17) so a re-recording reaches the browser; the game's did
not, so even after a deploy a browser that had the old goal_u / goal_uu would keep them. The game's
voice clips, music and feedback sounds now carry `?v=` too, stamped by the build from their content
(`__MR_AUDIO_V_STAMP__`).

**To go live:** commit and push r77-r80, including the new `level_next.ogg`.

## r81 — the runner game speaks with the new recorded VO

The 55 WAVs supplied in `assets/MatraRunner/voice/voiceovers/` (one per clip, same Audio IDs) now
replace the Gemini TTS takes. As delivered they carried ~0.5 s of silence at each end and ranged
from -14 to -23.5 LUFS, so `1_SPEC/prepare_runner_voice.py` trims the dead air (30 ms kept before
the voice, 90 ms after), levels each clip to -16 LUFS behind a -3 dBFS peak limiter (Vorbis
overshoots sharp consonants), and encodes mono Vorbis 24 kHz. Result: -17.8 to -15.6 LUFS, highest
peak -1.3 dBFS, 55/55. The runner audio stamp moved (ac8f414d709c -> 4a03b8fa4403), so browsers
fetch the new takes. Played through: every line and target word plays; words end ~3 s before their
pair. Sources copied to `1_SPEC/game_art_src/runner_voice/source_wav/`; the previous takes kept in
`runner_voice/takes_gemini_leda_r79/`; the `voiceovers/` folder is excluded from the deploy.

## r82 — the celebration button of HI02H11_L01_S01; the transition Swifty trimmed

**Celebration button.** Matched to github.com/khugshalharshvardhan/HI02H11_L01_S01 (r5n there):
`#endBtn` is the arrow alone, with «आगे बढ़ें» kept as its `aria-label`. Everything else about it
(yellow pill, white 4.5 px border, shadows, 52 px arrow, position) was already identical. Measured
side by side at 1382x850: both **133.6 x 88 px at (620, 485)**, text empty, `::after` "→" 52 px.

**Transition Swifty.** She used to rise, peek, blink and glance around for 1.4 s, rise again and pause
half a second before her first word at 3.82 s. The blink-and-look-around (frames 20-35) is cut - frame
19 and frame 35 are the same picture, so the seek runs straight into the rise with no jump - and the
pause before she speaks is 150 ms instead of 490. 84 -> 68 frames, 9.7 -> 7.9 s, 1.3 MB.
`assets/UI/swifty_gate_seek.webp` (a new name: the deployment caches assets/ as immutable, so the
old name would keep serving the long version), `CARD.gate.talk_at_ms` 3820 -> **1960**. Measured: the
transition VO starts **1 962 ms** after the gate opens (was 3 825), on her speaking frames.
`assets/UI/swifty_gate.webp` is no longer used.

## r83 — matra highlight reaches the whole ू; a watch-only sort page; fresh shuffles; the third gate moved

**1. The ू highlight (कबूतर, दूध).** The orange band below the baseline reached a fixed 18 % past
the consonant; ू under ब and द curls further, so its right-hand end stayed navy (330 px of navy
measured on दूध). Each cluster's mark is now drawn off-screen with and without the matra in the
element's own font at 4x, and the band reaches the mark's real left/right edges (+1.5 px). Only the
extent comes from the canvas - the orange is still the page's own text. The widened part starts
4 % of the font size lower, so the neighbours' one-pixel dip under the baseline (त's bowl) is not
caught. Measured: दूध, कबूतर, पुल, गुड़, फूल and the demo's पुल/फूल - 0 navy px left, 0 stray orange.

**2. Page 9 is new: a watch-only copy of the sort screen** (old page 9 is now page 10). Same
coaches, two cards - पुल and फूल (not two of page 9's own words, which would hand the child half
its answers). The cards are read out, then a hand lands on each card (its name again), carries it
into its coach and lets go; the drop is the real one, then «पुल में छोटी उ की मात्रा है, इसलिए पुल उ
वाले डिब्बे में गया।» / the फूल line, and «अब आप भी ऐसे ही करके देखिए।». The cards cannot be
touched; the page finishes and moves on by itself (≈29 s). `TRAIN_SORT data.demo`; new clips
`vo_g4d_prompt / _pul / _phool / _end` (Gemini Leda, -16 LUFS).

**3. Options shuffle on every visit - and never repeat the last visit's order.** They already
shuffled, but a fair shuffle repeats by chance (every other visit on a two-card screen). Each
screen now remembers its last deal for the session. 6 visits x 12 option pages: 0 back-to-back
repeats.

**4. «अब आपकी बारी!» plays after page 17, just before the runner game**, not before page 12
(the first practice page). `CARD.gate.at = {"round3": "MG1"}` pins a round's gate to a slide - the
practice pages keep their phase, so their hint and hand rules are unchanged. Checked: page 5 -> 6
«चलिए, साथ में करें!», page 11 -> 12 no transition, page 17 -> 18 «अब आपकी बारी!».

## r84 — sounds for the play button and the next arrow

Yasir's `swiftpal_sfx_3_play_button.wav` / `swiftpal_sfx_4_next_button.wav` are now
`assets/Audio/sfx_play_button.ogg` / `sfx_next_button.ogg` (Vorbis, levels as supplied: -24 / -28.6
LUFS, the same level as the existing tap sound). The WAVs moved to `1_SPEC/game_art_src/sfx/`.
`CARD.ui_sfx` names them; declared in COPY_AUDIO.
- **Play** (landing `#sgBtn`): once per start, after the double-tap guard.
- **Next** (`#navBtn` and the celebration's `#endBtn`): a listener on the button itself, since
  every mechanic re-assigns `navBtn.onclick`. It answers a real press only - a disabled arrow is
  silent, and pages that advance by themselves (auto-advance calls onclick() directly) are silent.
Verified with real clicks, as a file and over http: play double-clicked -> 1 sound; next arrow ->
sound and the page moves on; disabled arrow -> nothing; page 9 moving itself on -> nothing;
celebration arrow -> sound.

## r85 — the lip-synced Swiftie on the celebration screen (celebration_kit/)

Followed `celebration_kit/README.md`. The line already starts with «शाबाश!» (`vo_cel_prompt`:
«शाबाश! आज हमने सीखा, …»), so no wording changed.
- **Sheets** `cel_shabaash / cel_talk / cel_idle.webp` and `cel_meta.json` used unchanged; the build
  copies the sheets into `assets/UI/celebration/` (byte-identical check) on every build.
- **Track** measured by the kit's `make_lipsync.py` from `vo_cel_prompt.ogg` on every build (7 971 ms,
  318 steps), so a re-recorded VO re-syncs. Meta + track ride on the card as `CARD.end_anim`.
- **Player** `swiftie_celebration.js/.css` injected after the engine with the README's wrapper of
  `SlideModules.CELEBRATION.mount` - the engine file is not edited. The stock `.end-mascot` is hidden
  and a 300-wide host takes its place at the stock mascot's own height (357.72 px, not the kit's 358 -
  0.28 px was a screen pixel of arrow at 1920x1080). Arrow: identical to 0.01 px at 4 window sizes.
- **Clock.** Passed as the kit's `audio` (paused / ended / currentTime): how long the clip has really
  been audible - the Web Audio source's start + the context's output latency when served, the
  element's `playing` event timestamp when opened as a file. The celebration mounts in a burst of
  work and the page stalls 150-330 ms as the clip starts (the stock screen does too); an
  `isSounding` flag is only seen after the stall and put the lip-sync 170-1 470 ms late as a file.
- **Warm-up.** The three sheets (~2 MB) are fetched 12 s after the lesson loads, so on a first visit
  they are cached before the last page (throttled 4 Mbit/s test: ready well before the jump).

Measured with the real audio, logging `.swc-sprite` data-sheet / data-f / data-t: talk-phase mouth =
track at t+16 ms in 98.3-100 % of samples per run (final build: 100 / 100 / 100 % served, 100 / 99.7 %
as a file); every miss is a sample whose t+16 lands exactly on a 25 ms step boundary (data-t is
rounded to whole ms), none away from a syllable edge; 0 open-mouth frames after the VO in every run.

## r86 — the cover title on a cloud (Yasir's mockup)

Only the title changed. «मात्राओं की रेल» stays live text, now 84 px (was 60) in a brighter bold blue
with a darker edge under it, on a cloud cut out of Yasir's mockup (`1_SPEC/extract_title_cloud.py`:
the words removed by harmonic fill, the cloud keyed off the sky with a smooth anti-aliased edge, the
smoke tail to the mockup's chimney trimmed along the two lobes' own circles) ->
`assets/UI/title_cloud.webp` (10 KB); source and mockup kept in `1_SPEC/game_art_src/cover/`.
The title's box keeps its 66 px height and both the words and the cloud move with `top` / absolute
positioning, so the train, Swifty, the speaker, the play button and every sound are where and what
they were (measured: same boxes to the pixel). The cloud floats over the card's top edge. The
chimney puffs already pass behind the title layer, so they now climb into the cloud's underside and
vanish in it (rise 0.36 -> 0.62 of the train's height, puffs 0.8 -> 1.15 size).

## r87 — the cover card holds the title cloud

Yasir: "the title is getting out of the main area - increase this area slightly so that it adjusts in
the box". The cover card grows 80 px at the top (456 -> 536) and its content is pushed down by the
same 80 px, so the cloud now sits inside the frame and the title, train, Swifty, speaker and play
button keep their places relative to each other and to the frame; the card stays centred on the
screen, so the whole group sits ~40 px lower. The frame is now CSS drawn to the measurements of
`start_card.webp` (9 px white border as an inset shadow, 44 px corners, white fill at 166/255) - a
stretched image would squash its corners and a nine-slice left a seam. Checked at 1024x700 and
1382x850; the play button still starts the lesson with its sound.

## r88 — the title cloud is the train's own smoke, in CSS, and forms in sequence

Yasir: "the train smoke and the smoke on which the text is written do not look the same"; the cover
should go "train arrives with smoke -> the smoke gets bigger -> the text is written on it",
smoothly, and "do not use an image for the cloud/smoke - make it using CSS".
- The image cloud (r86) is gone (`title_cloud.webp` and its extraction script removed). The cloud is
  now thirteen puffs drawn with the chimney puff's own radial gradient (white highlight, blue-grey
  body, soft rim) round a soft body, plus a white core behind the words so the overlaps blend into
  one cloud. Same colours, same blur as `.train-steam`.
- The sequence (CSS transitions on transform / opacity / mask, started from the train's arrival):
  the train parks -> every puff of the cloud leaves the chimney, nearest first, and swells into its
  place (~1.4 s) -> the title is written left to right behind a soft-edged mask (1.25 s) -> the
  greeting starts (it now waits for the matras AND the title; the 7 s backstop still stands).
  Recorded with Chrome's screencast: puffs leave the chimney ~0.4 s after the train parks, the cloud
  is complete ~1 s later, the words are written over the next ~0.7 s.
- Reduced motion: the finished cover at once. Backstop: the title is there by 9 s regardless.
- Unchanged: the train and its arrival, the steam, the matra pops and sounds, Swifty, the speaker,
  the play button, the card (r87) - same positions to the pixel.

## r91 — the cloud is built out of the chimney's smoke; title tops; the train arrives inside the card

Yasir: "all the smoke should come from the chimney and on that smoke the title will be written -
currently the train smokes and then another cloud appears"; "the text gets cut from the top"; "the
train should be inside the main rectangular box".
- **A stream from the chimney.** The puffs now leave the chimney one after another (135 ms apart,
  nearest place first), each at the size of an ordinary steam puff: up out of the stack, then
  across, swelling into its place - the cloud piles up out of the train's smoke (~2.8 s). Its soft
  inside thickens as the puffs gather. Still one start and one end for every piece (compositor-run,
  no per-frame repaint). Then the title is written; then the greeting.
- **Title tops.** The writing's mask had 12 px above an 84 px title on a 66 px line, so the matras
  and the bindu of «ओं» / «रे» were cut. 48 px now (40 below).
- **Inside the card.** The train slides in from 86 % of its width to the right, past the card's
  edge; for the arrival it is clipped to the inside of the card's frame and the clip comes off once
  it has parked. Measured at the first frame: rail to x 1286, card edge 1200, train cut at the
  inner border. Swifty and the speaker (which overlap the corner on purpose) are not clipped.
Measured: no slow frames while the cloud forms and the title is written (3 runs); the only long
task is the one that starts the animation, before anything moves.

## r92 — the cloud collects from the moving train; the title on an arch

Yasir: "as the train moves ahead the smoke will start collecting, and on it the title will appear;
also make the title text a little curved" (match the mockup).
- **Collected on the move.** The cloud starts with the train's run. The train comes in from the
  right and its chimney passes under the cloud, so each puff leaves the chimney as the chimney
  passes under the puff's place (the arrival curve, cubic-bezier(.40,.20,.45,1) over 3.4 s, is
  evaluated to know where the chimney is at every moment), rises out of the stack trailing a little
  behind the train, and settles: the cloud fills in right to left behind the train and is complete
  as it parks. Three puffs then join the parked chimney to the cloud's underside, as on the mockup.
  Then the matras pop, the title is written, Swifty greets. The train sets off 0.6 s after the
  loading screen clears, once the cover is fully showing.
- **The arch.** The three words are three inline blocks: the middle one highest, the outer ones
  lower and tilted outwards (±5.5°). Each word stays one piece of text - bending letters one by one
  would break the Hindi joins and the headline.
- Measured: the remaining long frames during the train's run (130-350 ms in total on this machine,
  CPU 73 % busy with other programs) are the train's own wheel drawing - page 6's identical train
  shows the same - not the cloud or the title. A trial of holding the lesson's background warm-ups
  until after the cover showed no gain and was taken back out of the engine.

## r93 — the cloud arched like the title; the title bent along a true arc

Yasir: "can't we make the cloud curve too - it does not feel curved from the bottom; also make the
text curve as in the reference image".
- **The cloud.** Every piece of it - the bumps along the top, the soft inside (now five overlapping
  ovals and three white cores along the curve, since one straight bar cannot bend) and the
  underside - is laid on one arch: the ends sit 40 px lower than the middle. The column from the
  chimney joins the arched underside.
- **The title.** On the mockup the headline is one smooth curve. The words are now cut into
  grapheme clusters - whole aksharas: «मा» «त्रा» «ओं» «की» «रे» «ल» - and each is lifted and tilted
  to a true arc (ends 20 px lower, each piece at the curve's slope), so no conjunct or matra is split
  and the headline runs as one arch. If a browser's segmenter would split a conjunct (an older ICU:
  a piece ending in a virama) it falls back to whole words. Laid out again once the font is in and
  just before the words are written.
- The sequence is unchanged: the cloud collects behind the moving train, the matras pop, the title
  is written, Swifty greets. No console errors.

## r94 — the title a little lower on its cloud

Yasir: "move the title text slightly down - part of the text is getting out of the cloud". The words
are 10 px lower (`#sgTitle` top -36 -> -26 px) and the cloud 10 px higher inside the title's box
(`--tcl-top` -46 -> -56 px), so the cloud, the train and everything else stay exactly where they were
and only the words move. Measured at 1382x850: words 158..238 px, cloud 100..285 px.

## r95 — the title another 8 px lower

Yasir: "move the text a little more down". Words top -26 -> -18 px, cloud `--tcl-top` -56 -> -64 px,
so again only the words move. Measured at 1382x850: words 165..245 px, cloud 100..285 px.

## r96 — used cards leave no box; no छोटी/बड़ी on screen; no leftover star

Yasir: "the dragged element's dashed border should be removed and the next element will move";
"wherever it's written बड़ी __ / छोटी __ remove बड़ी/छोटी - only in the VO"; "from page 14 to 17 a
small star remains after the drop - remove it".
- **The row closes up.** `closeGap()` folds the slot a used card leaves - width and the row's gap
  to nothing over 320 ms - so the cards after it slide across. Sort trays (pages 9, 10, 11, 13: the
  dashed shadow box is gone and folds away), page 12 (the dimmed letter tile now leaves), pages 14-17
  (the emptied option folds away). Measured with real drags: page 10 the three cards slid 60 px
  left; page 12 the remaining three letters slid 61 px; page 14 the two other options closed up.
- **On-screen text.** Pages 6-8 headings now read «“उ” की मात्रा वाले शब्द पर टैप कीजिए।» /
  «“ऊ” …»; the runner game's level names, its wrong-answer pop and its fall tip read «उ ( ु )» /
  «ऊ ( ू )». The VO is unchanged (no clip re-recorded; all 145 audio files kept). A scan of every
  page's visible text: no छोटी/बड़ी anywhere.
- **The star.** The ✨ placed over the chosen option on pages 14-17 is gone; its sparkle sound stays.
  Measured: 0 stars during the 1.6 s after a correct drop.

## r97 — page 1 letters stay lit; the next arrow pulses; pages 12-14

- **Page 1.** Both pairs (उ → ु, ऊ → ू) stay lit: the first no longer fades to 42 % when the second
  arrives, and at the end both are lit with their matra glowing. Measured: both active, letter
  opacity 1, during the second pair's line and after it.
- **The next arrow pulses** whenever it is live (`.nav-btn.active:not(:disabled)`, scale 1 -> 1.09,
  1.3 s loop, centred). A disabled arrow does not pulse; reduced motion: no pulse. Measured on page
  1: scale 1.00 -> 1.09 -> 1.00; page 2 during its VO: disabled, no animation.
- **Page 12** heading «चित्र देखकर सही अक्षर से शब्द पूरा कीजिए।» (the VO already said this).
- **Page 13** heading and VO «चित्र को सुनिए और उसे सही मात्रा वाले डिब्बे में डालिए।»; `vo_p2_prompt`
  re-recorded (Gemini Leda, -16 LUFS, 3.84 s). Only the instruction changed - the per-card rung-2
  lines still say «बोगी».
- **Page 14** picture: Yasir's cheerful boy (`scn_khush_boy.png`, his sticker placed full height on a
  soft sky-to-cream 800x600 backdrop to fit the scene frame); the rung-2 glow is on his face. The
  original file moved to `1_SPEC/game_art_src/scenes/`. `scn_seema_khush.png` is no longer used.
  The sentence still names सीमा (a girl's name) - left as it is, pending Yasir's call.

## r98 — the cover's play button appears when the greeting ends, and pulses

Yasir: "the play button will only enable once the VO is finished; once it is finished the play button
appears and it should have a pulse effect, without any glow".
- Not on screen at all (no grey disc) until the greeting has finished; then it pops in (0.45 s) and
  pulses while it waits - a plain scale 1 -> 1.09, no ring or glow (the soft shadow is part of the
  button art). `.sg-btn.lt-play-shown`, set the first time the button becomes ready. A later replay
  of the greeting from the speaker greys it out while it plays, as before; it does not vanish.
- Engine (this lesson's copy): the cover's 12 s "never strand the child" timer enabled the button in
  the MIDDLE of the greeting, which with this cover's longer opening still speaks at 12 s. It now
  waits while a clip is sounding (re-checks each second, 25 s cap).
- A watcher bug caught in testing and fixed before shipping: classList.add() rewrites the class
  attribute even when the class is present, so adding it from inside its own MutationObserver looped
  until the tab crashed. It now adds once and disconnects.
Measured (2 runs): greeting 8.6 -> 13.2 s, button first visible 13.25 s / 13.38 s, 0 visible frames
before the greeting ended; scale 1.000 .. 1.090; tapping it starts the lesson; no console errors.

## r99 — the play button disabled during the greeting; background music for the lesson

- **Play button.** Yasir: "you removed the play button - it should be disabled, and once the VO is
  completed it will enable". r98 hid it until the greeting ended; it is back on screen from the
  start as the grey disabled disc, turns live when the greeting ends and pulses (scale only, no
  glow) while it waits. The r98 fix to the 12 s timer stays.
- **Background music.** Yasir's "Standard Background Music 2.mp3" (4:00, -16 LUFS) -> `bgm_lesson.ogg`
  (Vorbis q3, 2.4 MB; the mp3 kept in `1_SPEC/game_art_src/bgm/`). One looping <audio> element (a
  decoded 4-minute buffer would be ~90 MB on a tablet), volume steered every frame: 0.68 at rest,
  0.32 under a sound effect (train chug/whistle, right/wrong, button sounds, celebration - the train's
  <audio> effects are tracked, the engine's buffer effects via a wrapper of `playSfx`), 0.16 under any
  voice-over (`isPlaying`); down in ~0.12 s, back up in ~0.6 s. Faded out and paused on the runner
  game's page (it has its own music), back after it. Starts on the cover if the browser allows sound
  there, otherwise on the first touch.
Measured: cover - button visible and disabled for the whole greeting, then live and pulsing; music
0.16 under the greeting, up to 0.68 between; pages 1+ - 0.16 under VO; game page 0 and paused; back
on page 17 - playing, 0.66 at rest. No console errors.
Note: iPad Safari ignores an <audio> element's volume, so there the music would not duck.

## r100 — page 14: the right picture changed; music starts with the play button

- **Page 14.** r97 replaced the wrong picture: Yasir's "image of boy" is the «खुश» answer card's picture
  (`obj_khush`), not the scene (सीमा). The scene is सीमा again (`scn_seema_khush`, its face glow
  restored - and it matches the sentence «सीमा आज बहुत खुश है।» again); `scn_khush_boy.png` removed.
  The «खुश» card now shows Yasir's boy (cut out, 504x575, the old card's height). The same card
  picture is used on page 17's «खुश» option, which changes with it. Previous card picture kept as
  `1_SPEC/game_art_src/scenes/obj_khush_previous.png`.
- **Music.** Yasir: "the bg music should only play when we click on the play button". It starts with
  the play button's tap and nothing else - not on the cover, not on another touch. Measured: no
  music on the cover after the greeting or after a tap on the card; playing after the play tap
  (0.16 under page 1's VO).

## r101 — runner game: a wrong answer brings the same question back

Yasir: "in the matra runner game, for an incorrect answer don't switch to the next question, show the
same question again". A wrong portal still costs a heart and plays «फिर से देखिए। सही शब्द है …»;
then the next pair of portals carries the SAME two words (`repeatQuestion`), their sides dealt again so
the child reads rather than just switching lanes, and its target word is spoken as it comes near.
Only a right answer finishes a question - counts towards the level's 6 and fills a progress dot.
Three wrong in a level still ends in the fall and a restart of that level.
Measured (in-page pilot, pairs 1 and 3 answered wrong): बन्दूक wrong -> बन्दूक again -> right;
अंगूर wrong -> अंगूर again -> right; questions done 0,0,1,1,2,3,4,5 -> level 2 after the 6th right
answer; hearts 3 -> 2 -> 1 (+1 at the level change). No console errors.
The standalone copy in Downloads (Matra_Runner_Game) was not updated.

## r102 — runner game: no slow-down after a mistake

Yasir: "after making a mistake the character slows down for a fraction of a second - we don't need to
slow it down". It was r78's wait: the long wrong-answer feedback («फिर से देखिए। सही शब्द है …») made
the next word late, and the run eased to a fifth of its speed until that word had been heard. Removed -
the run keeps its speed always. Since r101 the next pair repeats the word the feedback has just said,
so nothing is lost; the beat before that word after a mistake is 600 ms (was 1500) so it still lands
early. Measured: 3 s after each of two wrong answers the run is at 100 % of full pace; no slow stretch
anywhere (the only dips are single frames of timing noise, as before); every target word, repeats
included, was heard before its pair arrived.

## r103 — eight changes

1. **Cover:** no disabled play button - it is not on screen until the greeting has finished (nor
   while a replay of it plays); then it pops in and pulses. Measured: 0 visible samples during the
   greeting, visible after.
2. **Transitions:** the text appears when Swiftee says it. `CARD.gate.title_cue_ms` = where the phrase
   starts in each kit clip (tutorial «चलिए, शुरू करें!» 4030 ms, guided «चलिए, साथ में करें!» 3970,
   practice «अब आपकी बारी!» 1260 - silencedetect); the engine holds `#phaseGateTitle` hidden until
   then and pops it in. Measured: VO start -> text +4.16 s on the first transition.
3. **Pages 3 and 5:** the picture (`.meet-pic-box.mex-pic .pic-img`) 220 -> 270 px.
4. **Pages 9 and 10 are one train:** the demo hands its train on (`keep_train_next`): no departure
   after the demo, no arrival and no slide-in on page 10 - the same train stands there, the heading
   changes and the four cards come into the tray. Measured: page 10 mounted parked, not entering,
   no slide-in, no departure seen.
5. **Page 10, rung 2:** every option still in the tray is read aloud, one by one, its matra
   highlighted while it is read; then the card's own rung-2 line. (The coach labels are no longer
   read at this rung.) Measured: सुई, आलू, गुड़, सूरज, then vo_g4_h2_sui.
6. **Page 13, rung 2:** every picture still in the tray shows its word under it while its name is
   read, one by one, no matra highlight; then the card's rung-2 line. Measured: कबूतर, मुकुट, तरबूज,
   पुल, 0 highlights.
7. **Page 15:** the correct line «शाबाश! सही शब्द चुनकर वाक्य पूरा किया।» («मैंने» removed);
   `vo_p4_correct` re-recorded (Leda, -16 LUFS).
8. **Bigger drop area on the train screens:** the engine's drop test (`_zoneAt`) lets a zone catch
   from a bigger area; every coach on the sort screens (pages 9, 10, 11, 13) and every blank on page
   12 now catches a drop anywhere on its whole coach - roof label, body, wheels - plus 26 px around
   it. Measured: a card dropped on the coach's roof label (y 157-209, the coach body starts at 215)
   was placed. The sentence pages (14-17) are not train coaches and are unchanged.

## r104 — the transition text types itself, in sync with Swiftee

Yasir: "in transition screens the text will appear with a typewriter animation, one letter at a time,
in sync". The phrase types in one akshara at a time («च» «लि» «ए» «,» «शु» «रू» «क» «रें» «!») over
exactly the time Swiftee takes to say it - `CARD.gate.title_dur_ms` (tutorial 1230, guided 1300,
practice 850 ms, measured), starting at `title_cue_ms`. Aksharas, not code points, so a matra never
shows without its letter; every akshara holds its place from the start (only its opacity changes),
so the line does not slide as it grows. The cue now counts from the moment the clip is actually
sounding, not from the play() call (the guided clip took 380 ms to start and the text ran early).
Measured, 2 runs: first akshara 6-26 ms after the phrase starts, last one ~120 ms before it ends,
on all three transitions.

## r105 — transition text centred, transition VO without delay, the standard celebration line

- **Centred.** r103/r104's `pg-title-wait` / `pg-typing` transforms replaced the title's own
  translateX(-50%), so the text started at the screen's centre line instead of being centred on it.
  Both keep it now. Measured on all three transitions: text centre = screen centre (682 of 1364).
- **No VO delay.** `CARD.gate.talk_at_ms` 1960 -> 0: the transition line starts as the gate opens
  (measured 23-135 ms after it opens). The typewriter still follows the phrase (cue from the clip's
  real start). Note: the bird's own speaking frames start ~2 s into its animation, so for the first
  two seconds she is still rising while the line plays.
- **Celebration line** «बहुत बढ़िया, दोस्त! तुमने कमाल कर दिया!» (standard end-screen dialogue).
  `vo_cel_prompt` re-recorded (Leda, -16 LUFS, 2.94 s); the build re-measured the lip-sync track
  (117 steps) - the jump is fitted to «बहुत बढ़िया, दोस्त!» (0.2-1.08 s, then a 0.3 s pause). Its
  «तुम» is the standard line's own wording, allowed by name in the register guard (REGISTER_ALLOW).
  Measured: mouth = track 100 % in 2 runs, 0 open-mouth frames after the line.

## r106 — Swiftee rises first, then speaks; on the celebration she jumps first, then speaks

Yasir: "in all the transition Swifty gifs, first she should seek from the bottom, then start speaking,
so the VO should start when she starts speaking; and on the last celebration screen Swifty jumps and
celebrates, then starts speaking - the VO should only play when she starts speaking". (Reverses r105's
"no delay in the VO".)
- **Transitions.** `CARD.gate.talk_at_ms` 0 -> 1960 again: the line starts on the bird's first speaking
  frame, after she has risen. The typewriter still counts from the clip's real start. Measured, 2 runs:
  the VO starts 1973-1989 ms after the gate opens on all three transitions, and the aksharas still type
  over the phrase (first one 10-20 ms after it starts).
- **Celebration.** The line is no longer played on arrival (`state.ownsAudio`). The kit's own शाबाश
  sheet (its standing frames + its jump frames, 30 frames, ~1.35 s) plays first with only the
  celebration sound; then the line starts and the kit's player takes over: its track is arranged so it
  lands the jump over the clip's lead-in and lip-syncs the whole line on the talk sheet (kit files
  unchanged; only the wrapper in the build script changed). Measured, 3+ runs: jump frames 0.31-1.45 s,
  the line starts at 1.44-1.45 s; mouth = track 100 % on the kit's clock, kit clock = clip clock within
  one display frame; sheets shabaash -> talk -> idle; 0 open-mouth frames after the line; arrow button
  unchanged (124x82 at the same place); no console errors.

## r107 — Swiftee's beak moves with every transition line; the play button sounds on the press

- **Lip-synced transitions.** Yasir: "when «चलिए शुरू करें» plays Swifty stays static, no mouth movement -
  same on transitions 2 and 3". The gate art is a fixed animation: its talking part opened the beak 7
  times whatever the clip said, then blinked and held a still frame for 1.2 s - exactly where the
  on-screen phrase is spoken (6.0-7.2 s into the gate). Now she still rises on the animation, and from
  her first speaking frame (1.96 s) she is drawn from `assets/UI/swifty_gate_talk.webp` - a sheet of
  the same art's own frames 37-67 (836 KB), built from swifty_gate_seek.webp by the build script - on
  a canvas in the animation's exact place. The beak opens on each syllable of that transition's own
  clip (track measured on every build by celebration_kit/make_lipsync.py, as it ships;
  `CARD.gate.talk` / `CARD.gate.lips`), a different open beak each syllable with the closed beak the
  art draws beside it; she blinks in pauses; the beak shuts when the line ends. The sheet is decoded
  and drawn once during the landing so the switch is never late. Measured, 2 runs x 3 transitions:
  beak = track 98.8-100 % (frame-accurate), one opening per syllable (15 / 19 / 5), the beak moves all
  through «चलिए, शुरू करें!» / «चलिए, साथ में करें!» / «अब आपकी बारी!», 0 open-beak frames before or after
  the line, bird box identical before/after the switch (561.8, 488.6, 240.3 x 209.4), no errors.
- **Play button sound.** A click fires when the finger lifts (measured 136-149 ms after the press),
  so the sound came late. It now plays on the press (pointerdown); the click still starts the lesson
  and does not play it twice; a keyboard press still sounds on the click. Measured: sound starts
  1 ms after the press (was 143 ms), once.

## r108 — the transition text types while the words are spoken, and always completes

Yasir: "in the first transition «चलिए, शुरू करें» VO plays but its text could not be completed (not in
sync with the VO)". The r104 typewriter spread the letters evenly over the phrase on timers of its
own: «शु» typed in the 0.3 s pause after «चलिए,», and nothing tied the end of the text to the end of
the voice. Now:
- the build measures where each phrase is actually voiced in its clip (25 ms RMS above -42 dBFS,
  gaps under 150 ms bridged) -> `CARD.gate.title_voice_ms`: tutorial «चलिए,» 4025-4400 + «शुरू करें!»
  4700-5275, guided 3975-4325 + 4650-5275, practice 1250-2125 ms;
- the letters are placed only inside those stretches (punctuation comes with the letter before it),
  read every frame on the clip's own clock (`_voiceClock`, now shared with the beak's lip-sync);
- when the clip ends, anything not yet shown appears at once, so the line is always complete.
Measured from the cover's play button (served and opened as a file) and on all three transitions:
«चलिए,» types 4042-4389 ms, nothing in the pause, «शुरू करें!» 4744-5223 ms; the full line is on screen
0.38-0.46 s before the clip ends; guided and practice likewise inside their voiced stretches; beak =
track 99.1-99.4 %; no errors.

## r109 — the recorded voice-over is in

Yasir added recorded VOs for every lesson clip (131 WAVs, named by Audio ID - the manifest's
recording list, transition lines included). Now:
- **Sources** moved out of the build (they would have shipped 26 MB twice) to
  `1_SPEC/game_art_src/lesson_voice/source_wav/`; the TTS takes they replace are kept in
  `1_SPEC/game_art_src/lesson_voice/gemini_backup/` (133 files, with the two unplayed clips).
- **`1_SPEC/prepare_lesson_voice.py`** (new) trims each clip (30 ms kept before the voice, 120 ms
  after - the recordings had ~0.3 s at each end), levels it to -16 LUFS with a -1 dBFS limiter and
  writes it as 16-bit PCM WAV, 24 kHz mono, under the lesson's `.ogg` names (the builder reads the
  cues from these files as WAV). Measured: all 131 at -16.5 to -15.8 LUFS, peaks <= -1.0 dBFS.
- **Cues** re-measured by the build from the new files: page 1 highlight (1403 / 1336 ms), pages 2 / 4
  sound steps (now all three of प। पु। पुल। / फ। फू। फूल। resolve), pages 3 / 5 picture + matra
  moments, both lip-sync tracks (celebration 2954 ms; the three transitions), the audio cache stamp.
- **Transition text** cues re-measured on the recorded transition lines (`title_cue_ms` /
  `title_dur_ms`): «चलिए, शुरू करें!» 3075 + 1150, «चलिए, साथ में करें!» 3575 + 1325, «अब आपकी बारी।»
  925 + 850 ms.
- **Typewriter safety net** (engine): "no voice after 1.5 s -> type anyway" now waits while the clip
  is still loading (`isPlaying`), so a slow clip can no longer make the text run ahead of the voice.
Measured: transitions - beak = track 98.5-99.2 %, one opening per syllable (13 / 19 / 5), every letter
inside its spoken words (e.g. «चलिए,» 3083-3342, «शुरू करें!» 3702-4104 ms), full line before the
clip ends, also from the cover's play button; celebration - jump first, mouth = track 100 %, 0 open
frames after; no errors. Manifest regenerated (durations, voice notes).

## r110 — the lesson's music always starts again when it ends

Yasir: "once the bg music completes, play it again - it should play continuously in a loop". The
music element already had `loop` set, and in Chrome (served and opened as a file) it does loop -
measured at 16x speed: at 4:00 it seeks to 0 and plays on. But a browser can still let a long
streamed track finish when its seek back to the start fails (the local server here reports the file
as not seekable, for one), and then the music just stops. Two safety nets on `__lessonBgm`
(train_modules.js):
- on `ended`, back to 0 and play again;
- if it should be playing (not paused, not on the runner page) but has not moved for 2 s, play
  again - from the top when it is at its end.
Measured: with `loop` switched OFF (a browser whose loop fails), the track ended at 240.02 s and was
playing again from 0 within 5 ms, and on for another full minute; with `loop` on, it loops as before.
The ducking under voice / sounds and the silence on the runner page are unchanged.

## r111 — File5's confetti and File5's play button

Yasir: "from File5 extract the same confetti effect (animation) in this file, and the play button
should be 140x140 px and placed the same as that file - don't change anything else".
- **Confetti.** File5's correct-answer confetti, copied unchanged (verified byte-identical) into
  `4_ENGINE/confetti_mtg.js` / `confetti_mtg.css`: the FLN animation kit's confetti (recipe 7; the kit
  core it needs was already in this engine, byte-identical to File5's), File5's call site - ~100 stars,
  rectangles, lines and squares over the whole window, 1.5x size, the slower fall - and its
  body-level `#fxLayer` (added to lesson_template.html where File5 has it). `inject_train.py` adds the
  two files as File5's does. It replaces the side-cannon `confettiCannon()`; every call site is
  unchanged, and they are all the lesson's correct answers (the runner game does not call it).
  No confetti sound (File5 has none either).
- **Play button.** 116 -> 140 x 140 px, and File5's placement rule `bottom:12px` (File5: "the 140px
  button sat over the cover's track ties: 28 px lower clears them"). The play-button rules are now
  identical to File5's.
Measured side by side with File5: button 140 x 140, bottom 12 px, same place (within the pulse's
1-2 px); a correct answer on page 6 fires one burst of 100 pieces in #fxLayer (fixed, z 5000) in both
files; no console errors.

## r112 — the runner game becomes a temple run: word orbs, obstacles, jump / slide, a tutorial

Yasir's feedback + reference image (golden word orbs on the temple bridge, logs / stones / thorns).
All in `1_SPEC/matra_runner_src/index.html` (then embed -> inject -> build, as always).
- **HUD:** level number, score and word counter removed; the matra chip «ऊ (ू)» / «उ (ु)» alone at the
  top centre, 1.5x; hearts at the top right. Measured: chip centre = stage centre (682 of 1364).
- **Word orbs replace the portals** (`orb.webp`, from the reference): a golden orb with two leaves per
  lane, floating at chest height, the word written on it by the game. Run into the right one: it
  bursts bigger and fades in a shine; a wrong one shakes, dulls and shrinks, and the right one pulses so
  the child sees which it was (never red). Same flow as before: a wrong word costs a heart and the
  question comes back (r101). `portal_ring.webp` is no longer loaded.
- **Obstacles** (Yasir: full Temple Run, and a hit costs a heart): log and thorns - jump (swipe up / ↑);
  a log on two posts - slide under (swipe down / ↓); a carved stone block - go round (left / right).
  One after every pair of orbs, ~2 s after it - after its «शाबाश» and before the next word is spoken,
  so the child is never dodging while listening. Never the same kind twice running. A hit: a heart,
  Swifty's new bump pose, a bonk, «अरे! ध्यान से।»; three hearts gone (words or obstacles) -> she falls
  and the level restarts, as before.
- **Swifty jumps and slides** - new poses (`swifty_jump.webp`, `swifty_slide.webp`, `swifty_bump.webp`)
  generated from her own run frame, in the run art's style; her shadow stays on the ground.
- **Controls:** swipes act as soon as the finger has moved 26 px (up = jump, down = slide, left/right =
  lane); a tap on a half still changes lane; ↑/↓ (W/S) keys; ▲ ▼ buttons beside ◀ ▶ on touch screens.
- **Tutorial** (first time the game opens, after the lesson's instruction): three steps, Temple Run
  style - the run stops in front of a stone block / a log / a low barrier, the lesson's standard hand
  shows the swipe with a big arrow, the line is spoken, and it carries on the moment the child makes the
  move (early moves count; nothing in the tutorial costs a heart). Then «बहुत बढ़िया! अब खेल शुरू करते
  हैं।», the goal, and the first words. Not repeated after a fall.
- **Coins:** 15 -> 25 px radius, higher, brighter glow, turning; the coin sound about 2.5x as loud, a
  two-note ding with a sparkle. They come in a trail of four beside each obstacle. No score is shown.
- **Art** (`gen_ref_art.py` groups `temple` + `char`, prepared by `prepare_runner_art.py <files>`):
  orb, ob_log, ob_thorns, ob_block, ob_beam, swifty_jump, swifty_slide, swifty_bump - ~1.1 MB in all.
- **Voice:** five new lines (TTS placeholders, voice Leda, levelled to -16 LUFS - to be recorded):
  tut_lane «उँगली दाएँ या बाएँ सरकाइए, और रास्ता बदलिए।», tut_jump «उँगली ऊपर सरकाइए, और कूदिए!»,
  tut_slide «उँगली नीचे सरकाइए, और नीचे से फिसलिए!», tut_go «बहुत बढ़िया! अब खेल शुरू करते हैं।»,
  hit «अरे! ध्यान से।». runner_vo_manifest.xlsx regenerated (root + Downloads).
Measured (headless Chrome, keys and real finger drags/taps): tutorial - each step freezes in front of
its obstacle with the right overlay (side / up / down) and continues on the move, lines in order, then
the goal; run - 6/6 words, deliberate hits cost a heart each, jumps / slides / lane changes clear the
rest; 3 hits -> fall, «कोई बात नहीं…», level restarts with 3 hearts and no tutorial; level 2 starts with
the «उ (ु)» chip, orbs, obstacles and coins; no console errors.

## r113 — obstacles pass by, the hanging matra, a speed that grows, minimal pairs, one continuous run

All in `1_SPEC/matra_runner_src/index.html` (embed -> inject -> build).
- **Obstacles no longer disappear.** They run on past Swifty, growing towards the camera, and are drawn
  in front of her once passed, until they leave the bottom of the screen. One she runs into is knocked
  aside towards the parapet (tipping a little) and goes on past the same way.
- **The matra hangs on a rope from the top of the screen** (`#hang`: a twisted rope, a ring, the wooden
  medallion «ऊ (ू)»): it drops in with a bounce and swings gently; between levels it is pulled back up
  and comes down again with the new matra.
- **Speed grows with the child** - one speed for the whole game: starts slow (0.110), +0.009 for each
  word caught, -0.014 for a wrong word or an obstacle hit (eased: down quickly, back up gently),
  between 0.10 and 0.20; a fall starts it slow again. Swifty's stride quickens with it.
- **The last two words of each level are minimal pairs** - the same word twice, one with the other
  matra: फूल / फुल, कूड़ा / कुड़ा, दुकान / दूकान. Only the right word is spoken (the swapped one is only
  shown, so it needs no recording); a wrong pick still names the right word.
- **One run, not separate levels.** When a level ends nothing stops - no blur, no «स्तर» card: the
  chime, the matra goes up, «वाह! अब इस लेवल को पार कीजिए।» + the next goal are spoken while it comes
  down with the new matra, then the next words come; speed and obstacles carry on, and a heart comes
  back as before. A fall in that stretch restarts the NEXT level. The end of the game is unchanged.
Measured (headless Chrome, both levels): chip on its rope at the top centre; speed 0.110 -> 0.150 over
level 1 (one hit took its target 0.119 -> 0.114), carried on to 0.20 by the end of level 2; pairs 5-6
of each level were twins (कूड़ा/कुड़ा, जूता/जुता; चुहिया/चूहिया, दुकान/दूकान); at the level change the
mode stayed "play", the canvas had no blur, the chip went up and came back as «उ (ु)», the next pairs
came; a passed obstacle still on screen at z -0.10; no console errors.

## r114 — smooth legs at every speed; the end-of-game line no longer mentions portals

- **Legs.** Yasir: "when the speed increases, at the start her legs feel jittery or too fast". The run
  frame was floor(G.t x 16 / cycle); with the cycle following the speed (r113), the product of a large
  G.t and a changing rate jumped every frame - the legs skipped and whirled. The phase now ADVANCES each
  frame by dt / cycle (`G.runPh`), so a change of speed changes how fast the legs go but never jumps
  them, and the cycle follows how fast the world is really moving: a slow jog while the run is held at
  the start or stopped in the tutorial, quickening smoothly with the speed (0.78-1.6 s a stride).
  Measured over a whole game (both levels): the leg frame never went backwards and advanced at most
  0.96 of a frame per screen frame (median 0.17 slow / 0.24 / 0.31 fast).
- **The end-of-game line.** «शाबाश, सारे द्वार पार हो गए!» -> «शाबाश! आपने सारे शब्द पकड़ लिए!» (and the
  hidden win card's text). TTS placeholder (Leda, -16 LUFS) until recorded; the old recording is kept in
  `1_SPEC/game_art_src/runner_voice/replaced/win_dwar_par.wav`. runner_vo_manifest.xlsx regenerated
  (root + Downloads). Measured: spoken 1.1 s after the last word, then the win screen, the lesson moves on.

## r115 — bigger matra, normal pace, roomier coins, words read only after mistakes, a celebration

- **The hanging matra** 1.5em -> 2.2em (measured 90 -> 132 px at 1382 wide); the rope a little shorter.
- **Pace.** Starts at the old level-1 pace (0.155, was 0.11 since r113) and climbs +0.0055 a word to
  0.22; a wrong word or a hit -0.012 (not below 0.14). Legs stay smooth (r114): measured over a whole
  game, the leg frame never went back and advanced at most 1.0 frame per screen frame.
- **Coins** 0.06 -> 0.11 of the road apart (a trail of four beside each obstacle).
- **Voice** (Yasir: "before collecting words no VO; one error - both options' VOs; two errors - the
  correct answer's VO"): a new pair is silent - the child reads it. A wrong orb says only «फिर से
  देखिए।» (no longer «सही शब्द है …» - and the toast no longer prints the answer); the pair comes back,
  and after a first mistake both its words are read, left then right, each orb swelling and glowing as
  its word is said; after a second mistake only the right word. Measured: पूजा/सुराही - silent; miss ->
  «फिर से देखिए», then «सुराही», «पूजा»; miss -> «फिर से देखिए», then «पूजा»; every other pair silent.
- **Twin words** (the wrong option of the last two pairs, फूल -> फुल) now have clips `<id>_x` so they can
  be read: TTS placeholders, 44 of 46 (many through a fallback voice - EAR-CHECK list in the manifest).
  The model refused झुठ and चाकु, so झूठ and चाकू are left out of the minimal pairs (`NO_TWIN`) until
  those two are recorded. runner_vo_manifest.xlsx: a "Twin" section; `correct_is` marked not played.
- **The celebration** (instead of the blur): the run slows to a stop, the matra goes up; Swifty glides
  to the middle, turns and cheers, hopping, under a warm turning sunburst; «शाबाश!» pops in; every word
  caught comes up as a golden orb, a row under ऊ and a row under उ, each with a ding; the lesson's
  confetti falls twice; «शाबाश! आपने सारे शब्द पकड़ लिए!»; then the lesson moves on, as before.
  Measured: overlay on, 2 rows / 12 orbs of the words actually caught, no blur, confetti in #fxLayer,
  the line spoken, the lesson moved on; no console errors.

## r116 — Yasir's new runner art: valley video, bridge, star coin, the matra board

His four files (moved out of the build into `1_SPEC/game_art_src/r116_new/`, where they would otherwise
have shipped as ~8 MB of unused source) -> `1_SPEC/prepare_bridge2.py`:
- **Valley video** -> `bg_valley.mp4` (1280x720, no audio, the last second cross-faded into the first:
  a seamless 9 s loop, 594 KB from 3.3 MB) + `bg_valley.webp` (its first frame, shown until it plays).
  The sun is pinned to the vanishing point again: `VALLEY_CX` 0.525 -> 0.504, `VALLEY_HY` 0.40 -> 0.389
  (measured). The generator's small sparkle mark in its lower right is left alone - in the game that
  corner falls behind the right-hand parapet (painting it out smeared a streak).
- **Bridge.** His picture is drawn in perspective, but the renderer scrolls two flat textures (the
  parapet's inner face front-on, and the path as a tile). So both were generated FROM his picture
  (`gen_ref_art.py bridge2`, his bridge as the reference): `bridge_wall.webp` - terracotta bricks with
  flowering vines, mirrored so its ends meet; `bridge_deck.webp` - the plain warm sand path.
- **Coin** -> `coin.webp` (the gold star coin, cut from his sheet).
- **Board** -> `ui_badge.webp` (the flowering wooden board, cut from the same sheet): the hanging matra
  and the celebration's row labels now sit on it; the chip takes its shape (`--mr-badge-w/-h`) and the
  coloured ring of the old round medallion is dropped.
Measured (whole game, headless Chrome): the bridge, valley, board, star coins on screen; the hanging
board 196x136; tutorial, both levels, the celebration (12 words) and the lesson moving on; no console
errors. (The test machine ran low on memory - other apps - and two runs crashed the headless tab on
load; with leftover test browsers closed the runs pass. The new art decodes smaller than the old.)

## r117 — bigger coins; phones: turn to landscape, and a transition that fits

- **Coins** 25 -> 33 radius (runner), a little higher.
- **Phones held upright** (Yasir: "on mobile force the user to rotate the screen"): a browser cannot
  rotate the phone itself, so - on any touch device in portrait a full-screen card (`#rotGate`: a
  turning phone and «कृपया फ़ोन को घुमाइए।») covers the lesson until it is turned; and on the play
  button's tap, touch devices go fullscreen and lock to landscape where the browser allows it
  (Android Chrome; iOS Safari refuses - the card covers that). Desktop is untouched.
- **The transition on a phone** (Yasir: "the transition text gets cut and everything looks small"): the
  title was a fixed 96 px line 271 px down and the bird at least 200 px tall - on a ~390 px-tall phone
  the text ran off the sides and onto the bird. Now `top:min(271px,39vh)`, `font-size:min(96px,10vw,
  14vh)`, a stroke of .104em, and the bird `clamp(110px,30vh,290px)`; min() keeps the old values on a
  computer. Measured: desktop 96 px at 271 px, bird 209 px (as before); phone 844x390 - 54.6 px at
  152 px, inside the width, above the bird (117 px); phone 390x844 - the card shows.

## r118 — the runner's end screen: Swifty alone, with her hands

Yasir: "in the last celebration screen of the game don't show every word she collected - only Swifty with
the celebration; and in the current image her hand is not present".
- The end screen keeps the warm wash, the turning sunburst, «शाबाश!», the confetti and the win line, and
  drops the rows of caught words; Swifty, its only figure, is drawn 1.45x as big, hopping in the middle.
- Her cheering pose is new: the old `swifty_happy` gave her feathered wings instead of arms. Generated
  front-on from the cover's Swifty (`start_mascot.webp`, with her white mitten hands) by
  `1_SPEC/gen_swifty_cheer.py` -> `gen2/swifty_happy2.png` -> `swifty_happy.webp` (both arms up, hands
  open, a big smile).
Measured: end screen on, 0 word rows, no blur, confetti, the win line, then the lesson's signal; no errors.

## r119 — the word on the orb sits on a card

Yasir's sample (भूख on a cream card): the word on each orb is now drawn on a card - a cream face with a
soft top-to-bottom shade, a rounded orange-tan frame with a thin dark edge and a soft drop shadow, the
word in bold dark brown - laid on the orb's face, so the orb, its glow and its leaves still show round
it. The card hugs the word (at least two-thirds of the orb wide) and scales with the orb, so the bursts,
the shake of a wrong pick and the swell while a word is read carry it along. Measured: a run with no
errors; screenshot of the cards on the orbs.

## r120 — the words float on their cards alone (no fruit)

Yasir: "remove the fruits from the words - the words should only be in the card". The golden orb is no
longer drawn (and `orb.webp` no longer loaded): each word's card (r119) floats alone at chest height in
its lane, a little larger, with a soft shadow on the stones and a warm glow round it. Everything the orb
did, the card now does - the right one swells and fades in a shine, a wrong one shakes, dulls and
shrinks, the one being read out swells and glows, and when she took the wrong one the right one pulses.
Measured: a run with no errors; screenshot of the cards (चुप / तराजू).

## r121 — Yasir's round of nine (cover, pages 1-5, 6-8, 9-13, 14-17)

1. **Cover** — the coach labels read «उ → ◌ु» / «ऊ → ◌ू» (arrow, no brackets), and a soft rising shimmer
   (`sfxTitle`, synthesised) plays as the title words slide out of the smoke cloud - only while the cover
   is on screen. Before the first tap a browser may keep it silent (autoplay rule).
2. **Page 1** — new layout (Yasir's image): two stacked rows, big navy letter · light-blue arrow · white
   card with a yellow border holding the orange matra on its dotted circle (`.mq-*`). Each part arrives
   ON ITS WORDS: the letter on «उ», the arrow on «इसकी मात्रा है», the matra (with its glow) on «ु».
   The cues (`letter_ms`, `arrow_ms`, `matra_ms`) are the starts of the clip's phrases, read off its
   pauses at build time by `_voice_runs_ms` (vo_pair_u 1260 · 2320 · 3970 ms; vo_pair_uu 1140 · 2260 ·
   4010). Measured in the browser: 1275 · 2366 · 4002 and 1154 · 2273 · 4039.
3. **Pages 2 and 4** — the equation panel is gone. «यह शब्द देखिए, पल» -> पल + picture on the left;
   then the arrow in the centre; «प के साथ … लगाने पर पु …» -> पल on the right, and on «पु» the ु rises
   from below, lands under प and the word becomes पुल with its matra highlighted; «अब ल जुड़ने पर पुल …»
   -> on «पुल» its picture. Both words 128 px, pictures 320x250. «प। पु। पुल।» lifts प, then the
   matra in पुल, then पुल. Cues `drop_ms` (T2 3400 / T4 3090) and `pic_ms` (2010 / 1870) are the last
   phrase of each clip.
4. **Pages 3 and 5** — picture on top, the word below (116 px, matra highlighted) with a blue mic
   button on its left. After each word's line the mic lights and pulses for 3 s (the child's turn),
   then the next word; while the voice plays it is greyed and disabled. Measured: 3.0 s on all four
   words. The mic is a cue only - nothing is recorded.
5. **Pages 6-8** — after the instruction, each coach's word is read in order with that coach lit
   (no matra highlight - that stays hint rung 2's). Taps wait until the last word. The replay / idle
   repeat plays the instruction and then the words again.
6. **Pages 9-13** — the plate above each coach has no stroke; it is its coach's colour, light
   (`--coach-l`: #FFEDB3 / #D3F3CD / #FDD3E5 / #D3E8FC) with a soft shadow.
7. **Pages 9, 10, 13** — tray cards 150x146; word 32 px, picture 54 px (word cards) / 100 px (page 13's
   picture cards). In the coach only the WORD shows: 40 px alone, 31 px when two share a coach (stacked).
   Page 13's picture cards get their word as they land (not matra-highlighted, as page 13's other
   readings are not).
8. **Pages 14-17** — a correct answer reads the complete sentence, the sentence glowing while it is
   read. Page 15's praise («शाबाश! सही शब्द चुनकर वाक्य पूरा किया।») does not contain it, so the
   sentence (`vo_p4_try_subah`) plays first; pages 14, 16, 17's praise lines already read the sentence
   back («शाबाश! सीमा आज बहुत खुश है।»), so they play once rather than twice (`sentence_on_correct`
   null). A 3rd-attempt win (no praise) reads the sentence alone.
9. **Pages 16, 17** — options are text only (`opts_text_only`), word 36 px.
No new audio or art. Measured: every page above in headless Chrome with real (muted) audio - order of
clips, cue times, screenshots; no console errors.

## r122 — page 12's bridge, the cover's title sound, the matra alone, a smaller mic, sound on the cover

1. **Page 12** — the bridge «पुल» above the first coach was capped at the plate's 56 px and read half
   the size of the flower and the needle; it is 96x84 now. The pictures carry their own name as a class
   (`tr-slot-obj_pul`) so it is sized alone, and all three plates are one height (96) so the row is level.
2. **Cover title sound** — the lesson's own pop (`sfx_pop`, full volume) as the title slides out of the
   cloud, and when it lands a second pop with a bright four-note bell over it (`sfxTitleLand`).
   `sfxFile` takes an optional volume for this.
3. **Pages 2 and 4** — the flying matra is now the matra alone, no dotted circle over प: the flier is
   the real syllable «पु» / «फू» in orange, clipped at its baseline so only the mark below shows, and
   placed on the word's own baseline and consonant (measured: flier and प at the same x, y, size), so
   the mark lands where the word's ु then fades up. Words 128 -> 110 px, pictures 320x250 -> 270x210,
   arrow 110 -> 96.
4. **Pages 3 and 5** — the mic only pulses: no ring, no colour change (the same blue, faded while the
   voice speaks). Mic 100 -> 80 px, word 116 -> 96 px, picture 260 -> 220 px. The mic is still drawn in
   CSS/SVG - no mic asset was found in this repo or the sibling projects (asked Yasir for the file).
5. **Sound on the cover in the live version** — a browser keeps a page silent until its first tap, so
   the cover's train, title sounds and greeting played unheard, and only the greeting came back on the
   first tap. When sound is being held back, the loading screen now stays up with a pulsing tap hand;
   the tap unlocks the audio and the cover then plays from the start with all of its sound. Where sound
   is already allowed (an app webview, a trusted site, a later visit in the same tab) there is no extra
   tap. Measured: with Chrome's normal autoplay rule the train waits behind the hand, and after the tap
   whistle, chug, sparkles, both title pops, the bell and the greeting all play; with autoplay allowed
   the cover starts straight away, as before. The gate listens for `click` (a touch only unlocks audio
   when the finger lifts).

## r123 — pages 3 and 5: Yasir's mic, and only the matra is highlighted

- The mic is now Yasir's own button, `3_CURRENT_BUILD/assets/UI/mic.svg` (80x83 on screen), in place
  of the CSS-drawn one. Behaviour unchanged: faded and disabled while the voice plays, full and
  pulsing for the child's 3 s turn.
- «don't add glow effect in the words, only matra will be highlighted»: the word no longer pulses
  (`mh-pulse` brightened the whole word with a drop-shadow) and the matra has no glow - the ु / ू
  simply turns orange. Measured on गुड़ / दूध: one highlight overlay, no glow class, word filter none.

## r124 — the runner: hand-only tutorial, an obstacle that stays put, the word instead of «शाबाश», no text cards, and the old-version bug

1. **Tutorial** — the big arrow is gone; only the hand shows, kept above Swifty's head every frame
   (`tutPlace`, in CSS px of the stage) and making the swipe from there. The obstacle no longer follows
   her: it used to be re-placed in her lane every frame until the hint appeared. Now it stays where it
   was put; on the jump and slide steps left/right do nothing until it is passed, and on the lane step a
   child who has already stepped out of its way has passed that step. Measured: pressing ← while the log
   approached left both the log and Swifty in lane 1.
2. **A right word** is answered with the word itself (its own clip) instead of «शाबाश!». Measured: फूल,
   लट्टू, भूख, कबूतर, भालू, आलू after each catch, with the correct-answer chime.
3. **No text cards** — neither «शाबाश! <word>» nor «फिर से देखिए! ऊ (ू)» is drawn any more (the voice
   still says «फिर से देखिए।» on a wrong pick).
4. **"It plays the very earlier version"** — the runner's art has been replaced several times under the
   same filenames (coin, board, bridge, Swifty, the valley video), and `vercel.json` served `/assets/*`
   as `immutable` for a year, so a device that had played an earlier build kept its old pictures. Fixed
   both ways: every runner picture and the video are now requested with `?v=<hash of the art folder>`
   (stamped by the build like the audio; measured 19 of 19 requests stamped), so a changed file gets a
   new address and old caches are bypassed at once; and `vercel.json` now has assets, `.html` and
   `card.json` re-checked (`max-age=0, must-revalidate`) instead of trusted for a year.

## r125 — the runner's end screen moves on sooner

Yasir: after its line the celebration stayed up too long. Two holds stacked after the win line: the game
waited 1.6 s before signalling it had finished, and the lesson waited 2.6 s more before moving on. Now
0.5 s and 0.6 s. Measured over a full played game: the lesson moves to the next page 2.0 s after the
win line ends (it was about 5 s).

## r126 — the cover and the game load properly on a live connection; pictures WebP, video WebM

Measured on a throttled connection (2 Mbit/s, empty cache) before changing anything: the page fetched
every voice clip in the lesson (~145, 23 MB, six at a time), every picture and ~3.5 MB of Swifty animations
for later screens all at once with the cover's train; the train pictures never got through, and the cover
played its smoke and labels with no train - Yasir's report exactly.

1. **Cover**
   - The loading screen holds until the cover's own files are in: both train pictures (preloaded in the
     head at high priority), the greeting and the cover's sound effects decoded into memory, the fonts
     (cap 25 s). The train's own wait went from 2 s to 12 s (a last resort now).
   - Everything else waits for the cover to finish (`window.__afterCover`: train parked, title written;
     45 s cap): the lesson's voice and picture warm-ups, the UI mascots, and the phase-gate and end-screen
     Swifty animations (`data-src`, set then).
   - Sound effects play from memory (Web Audio buffers, the same context as the voice) instead of a new
     `<audio>` download each time: instant, and the whistle and chug - WAV files with an .ogg name, which an
     `<audio>` element on an iPhone refuses - decode by their content. The `<audio>` path remains the
     fallback for a sound not yet in memory.
   - Measured after: loading screen clears at 26 s on 2 Mbit/s, the train sets off WITH its art, whistle
     and chug at departure, both title pops, the greeting the moment the cover completes; same with the
     tap gate.
2. **The game's "previous version"** - the runner's code-drawn stand-in art, shown because (a) the
   lesson's warm-up fetched the game's pictures at their plain names while the game (since r124) asks
   for versioned ones, so nothing was ever warm, and (b) the game's curtain lifted after 3.5 s whatever
   had arrived. Now the warm-up fetches exactly what the game asks for (the 48-file list is written in
   by the build from the game's art table, plus the video and music, one at a time, low priority, after
   the cover); the curtain waits for every picture to answer (loaded or failed), shows a spinner, and
   gives up only after 30 s; nothing moves or speaks under it. Measured: after the warm-up the game
   opens with 46/46 pictures from cache and the curtain lifts in ~1 s; opened cold on 6 Mbit/s it stays
   up while the art arrives instead of showing the stand-ins.
   `vercel.json`: `/assets/MatraRunner/*` and `/assets/Audio/*` are always requested with a content
   version, so they are cached as immutable again; everything else is re-checked.
3. **Formats** - every picture is WebP (17 card pictures, 2 scene sources, the loader - still animated -
   and the hint mascot), the valley video is WebM (VP9, 434 KB) with the MP4 kept for browsers that
   cannot play WebM (older iPhones). SVGs stay SVG. Audio left as delivered (Yasir's call).
   `1_SPEC/normalize_assets.py` does the conversion and the build runs it first, so any picture or video
   dropped in later is converted at the next build.

## r127 — Yasir's pedagogical sequence for the question screens

From `Grade2_U_UU_Matra_Pedagogical_Sequence.pptx` (11 screens + rationale: पहचान → भेद → शब्द निर्माण →
बिना लिखित सहारे पहचान → वाक्य में प्रयोग). New order of pages 6-17:

| page | screen | was page |
|---|---|---|
| 6 | G1 tap — पुल | 6 |
| 7 | G3 tap — सुई | 8 |
| 8 | G2 tap — मुकुट / गुड़ | 7 |
| 9 | **G5D demo** (watch-only) | 9 (was G4D) |
| 10 | G5 matra-sign sort | 11 |
| 11 | G4 picture + word sort | 10 |
| 12 | P1 word build | 12 |
| 13 | P2 picture-only sort | 13 |
| 14 | P3 sentence — खुश | 14 |
| 15 | P5 sentence — फूल | 16 |
| 16 | P4 sentence — सुबह | 15 |
| 17 | P6 sentence — तरबूज | 17 |

- The deck does not place the drag demo. Yasir: "since in the demo page we're teaching how to drag and
  drop, it should be before the page where we have to drag (before G5), and this page will be similar to
  G5". So the demo is now G5's own screen, watch-only (id `G5D`): bare उ / ऊ coaches, the cards ◌ु / ◌ू,
  the hand carrying each to its coach, and it still hands its train on to G5 (no departure / arrival).
  Three new lines (Gemini TTS, Leda - to be human-recorded like the other placeholders):
  `vo_g5d_prompt` «देखिए, मात्रा को उसके सही डिब्बे में कैसे डालते हैं।», `vo_g5d_u` «यह छोटी उ की मात्रा है,
  इसलिए यह उ वाले डिब्बे में गई।», `vo_g5d_uu` «यह बड़ी ऊ की मात्रा है, इसलिए यह ऊ वाले डिब्बे में गई।»;
  heading «देखिए, मात्रा को सही डिब्बे में कैसे डालते हैं।»; the outro `vo_g4d_end` is reused.
  `vo_g4d_prompt`, `vo_g4d_phool`, `vo_g4d_pul` are no longer used; the build's audio sweep removed them,
  and `1_SPEC/VO_RECORDING_LIST.md` now lists the three new lines.
- Every screen is otherwise unchanged; the build makes them in their old order and places them by the
  sequence (`SEQ` in the build script). Phases unchanged (G guided, P practice).
- Measured: the demo plays itself (◌ु ◌ू read, carried, explained, outro) and moves on to G5 with the
  same train; G5 → G4 → (phase gate) → P1 when solved by dragging; no console errors.

## r128 — no tap hand on the loading screen

Yasir: "why does a hand nudge come on the loading screen, please remove it". The r122 tap screen is gone
(markup, styles and the wait): the loading screen clears by itself once the cover's files are in (r126)
and the cover plays. Where the browser holds sound back until the first touch, the cover's effects are
silent and the greeting waits: it is started under the held audio and plays in full, from its start,
the moment the child first touches the screen; the play button turns active when it ends. Measured with
Chrome's normal autoplay rule: no hand, the cover runs on its own; after a tap the audio opens and the
greeting runs its 5.5 s, then the button is ready.

## r129 — the demo is G4's again, right before G4

r127 turned the drag demo into a demo of G5 - but G5 has only the two matra cards, so the demo showed
G5's whole answer. Yasir: "make demo of G4 as it was earlier"; placed right before G4 (asked). The demo
is the r83/r103 original, restored verbatim from the last commit - «देखिए, शब्द को सही डिब्बे में कैसे डालते
हैं।», पुल / फूल carried into the उ (ु) / ऊ (ू) coaches, its own recordings (`vo_g4d_prompt`, `vo_g4d_phool`,
`vo_g4d_pul`, back from git) - and it hands its train on to G4. The three r127 G5-demo clips are gone.

Order of pages 6-17 now: G1, G3, G2, G5, **G4D**, G4, P1, P2, P3, P5, P4, P6.
Measured: G5 solved → the demo plays itself (पुल, फूल carried and explained, outro) → G4 with the same
train → solved → phase gate → P1; no console errors.

## r130 — the runner's word cards: one height, the same margin round every word

Yasir: "the height of each word card should be the same (some are bigger, some smaller) - width can change
with the length of the word - and there should be some space from all sides". The card's height and its
padding were multiples of the font size, and a long word shrank its font to fit, so its card shrank too.
Now the height (1.85 x the lane's nominal glyph size) and the side padding (0.62 x) come from the lane,
never from the word; only the width follows the word (up to 1.2x the old orb, then the font steps down
INSIDE the same card). Every word also sits on one shared baseline - the band from the tallest top matra
(ि) to the deepest bottom one (ू) is centred in the card - so a word with ू no longer rides higher than
one without. Measured: pairs गुलाब / नींबू, बुलबुल / तरबूज, भूख, सूरज - equal heights, margin on all sides.

## r131 — six changes: पुल built piece by piece, a sharp mic, words appear as read, a reversed G5 demo, page 11's plates, sentence pictures

1. **Pages 2 / 4** — the right-hand word is built one piece at a time with the voice: «प» as «प के साथ…»
   starts, the matra rises and makes «पु» on «पु» (`drop_ms`), and «ल» joins on «ल जुड़ने» (`tail_ms`:
   the result line's 2nd phrase, 490 ms for पुल; estimated 277 ms for फूल, whose line reads as two
   phrases), then the picture on «पुल». The result is split at the syllable (पु | ल), so nothing is
   re-shaped; the matra highlight sits on the syllable. ल's space is kept while it waits, so nothing jumps.
2. **Pages 3 / 5** — `assets/UI/mic.svg` redrawn as pure vector: same shape, gradient, white ring and
   shadow, but the mic is drawn (the delivered file masked a 128 px bitmap) and the edges are smoothed (it
   used `shape-rendering="crispEdges"`, which is what looked pixelated).
3. **Pages 6-8** — the coaches arrive empty; after the instruction each word appears on its coach as it
   is read (and all are up if the read-out is cut short).
4. **The demo** — Yasir: "we need a demo of G5; in this demo page the matra will be on top of the coach
   and in the options the letter; remove the demo page we added later". `G5D`: coaches ◌ु / ◌ू, cards
   उ / ऊ, each carried to its coach with «उ की मात्रा इस डिब्बे पर है, इसलिए उ इस डिब्बे में गया।» (and the
   ऊ line), prompt/heading «देखिए, अक्षर को उसकी मात्रा वाले डिब्बे में कैसे डालते हैं।», outro reused; it
   hands its train to G5. The word demo (G4D) is removed. New TTS clips (Leda, to be recorded):
   `vo_g5d_prompt`, `vo_g5d_u`, `vo_g5d_uu`. Order: G1, G3, G2, G5D, G5, G4, P1, P2, P3, P5, P4, P6.
5. **Page 11 (G4)** — the coach plates read «उ» / «ऊ», no matra.
6. **Pages 14-17** — pictures on the options of the first two (P3, P5), words only on the last two (P4, P6).
Measured in the browser: प → पु → पुल / फ → फू → फूल on their cues; page 6 words appear one by one with
their clips; the demo plays and moves on to G5 with the same train; no console errors.

## r132 — Yasir's new mic button

Pages 3 and 5 use `assets/UI/mic_button.svg` (Yasir's, fully vector, 62x60), shown at 83x80. `mic.svg` is no
longer used and is back to his committed file (r131's redraw of it is withdrawn). Behaviour unchanged:
faded while the voice speaks, pulsing for the 3 s turn. Checked at 2x zoom: sharp; no console errors.

## r133 — pages 2 / 4: «प। पु। पुल।» lights the RIGHT-hand word

Yasir: "when the VO says प पु पुल, highlight the right side text (currently the left side प is
highlighted)". All three beats now land on the right word: «प» - the प inside पुल glows (the right
word's own base layer is shown for that beat, now painted on top, so its orange प covers the प of पुल
exactly); «पु» - the matra pulses; «पुल» - the whole word lifts. Same on page 4 (फ, फू, फूल). Measured:
on the «प» beat the right प is rgb(255,138,0) with its glow; no console errors.

## r134 — seven changes (cover line, pages 2-5, the order, page 11, page 13, the game)

1. **Cover / page 1** — the cover now says «नमस्ते दोस्त! मैं हूँ स्विफ्टी। आज हम छोटी उ और बड़ी ऊ की मात्रा वाले
   शब्द पढ़ेंगे।» and page 1 has no opening line (it starts on the उ / ऊ pairs). Re-cut from the two HUMAN
   recordings (the cover's first two phrases + page 1's whole line, same speaker) by
   `1_SPEC/edit_lesson_voice_r134.py`; checked by transcription.
2. **Pages 2 / 4** — the left प is never highlighted; «प। पु। पुल।» lights the right word: the प of पुल,
   then the WHOLE पु (orange + glow, `mb-sylnow`), then पुल.
3. **Pages 3 / 5** — the word on the left under the picture, the mic on the right. The line is now
   «गुड़, इसमें ग पर छोटी उ की मात्रा लगी है। बोलकर देखिए।» - the same human recordings with «बोलकर देखिए»
   moved to the end (re-cut, transcription-checked); the picture comes with «इसमें», the matra lights on
   «छोटी / बड़ी». The mic is hidden while the line plays, then appears and pulses; a tap shows a 3 s
   "listening" wave (nothing is recorded) and the next word follows; with no tap for 7 s it says
   «इस बटन पर टैप कीजिए और शब्द पढ़िए।» (TTS `vo_mic_nudge`, to be recorded), and again every 7 s idle.
   The page waits for the taps (fail-safe for आगे: 3 min).
4. **Order** — the G5 demo and G5 now open the guided block: G5D, G5, G1, G3, G2, G4, P1, P2, P3, P5, P4, P6.
5. **Page 11 (G4)** — rung 2 ends after its first sentence («आलू में बड़ी ऊ की मात्रा है।»; the four
   human recordings re-cut before «अब …»). Every word dropped into a coach keeps its matra highlight: the
   first word is drawn big and shrinks when a second arrives, which left its highlight measured for the
   old size - every word in the coach is now re-highlighted once the layout settles.
6. **Page 13** — instruction and VO «चित्र का नाम सुनिए और उसे सही मात्रा वाले डिब्बे में डालिए।» (TTS, to be
   recorded).
7. **The game** — the lesson's instruction no longer says «द्वार»: «अब एक खेल! ऊपर दी गई मात्रा वाले शब्द
   पकड़िए।» (TTS, to be recorded). When a missed pair comes back and its words are read out, the ु / ू of
   BOTH cards is drawn in orange (only the matra - a nukta beside it keeps its colour).
Voice: originals of every re-cut recording, and the human takes of the two re-worded lines, are kept in
`1_SPEC/game_art_src/lesson_voice/source_wav_pre_r134/`; `prepare_lesson_voice.py` can now process
named clips only. The build's stale-audio sweep removes a clip whose text changed - re-run the voice
prep for edited clips after the build has recorded their new text.
Measured in the browser: every item above; no console errors.

## r135 — the mic's "listening" animation, taken from HI02H04_L01_S01

Yasir: "for the mic animation extract the same mic animation from this repo"
(github.com/25606mohnish2020-commits/HI02H04_L01_S01). That lesson's mic chip is the same art as
`mic_button.svg`, drawn inline with a hidden `.mic-wave` group (five white level bars). Its SVG (`SPK_SVG`)
is copied verbatim into `MIC_CHIP_SVG`, and its [P2-READ-ALOUD] animation value for value: on the tap the
white mic glyph fades out (.45 s), the five bars fade in (.35 s, after .2 s) and bounce scaleY .3 → 1 at
their own speeds (.9 / 1.1 / .8 / 1.2 / .95 s), the chip stays put; afterwards the bars fade, the mic
returns and the chip is greyed. My r134 bars-and-rings version is removed. Pages 3 and 5; before the tap
the chip still appears and pulses as in r134. Measured: glyph 1 / wave 0 before, glyph 0 / wave 1 with
`micWave` running while listening, back after 3 s; no console errors.

## r136 — the mic reminder is the human «इस बटन पर टैप करिए।» from HI02H04_L01_S01

Yasir: "extract the same «इस बटन पर टैप कीजिए» VO from that repo". Its clip `vo_tap_speaker_sentence_story`
(human, 3.4 s) says «इस बटन पर टैप करिए और वाक्य पढ़िए।» - a sentence, while pages 3 / 5 ask for a word - so
(Yasir's choice) it is trimmed at the pause after «करिए» (1.93 s, verified by transcription) and levelled
like every lesson clip: `vo_mic_nudge` = «इस बटन पर टैप करिए।», 1.66 s, replacing the r134 TTS placeholder.
The original is kept in `1_SPEC/game_art_src/lesson_voice/source_ext/`, the cut in `source_wav/`.
Measured on page 3: the reminder plays 7.0 s after the mic appears untapped; no console errors.

## r137 — the mic button and animation of Alu_malu_Kalu_HI02H04_L03_S01

Yasir: "extract the mic button and its animation from this repo and replace it with the current one"
(github.com/Prashantkumar12345678/Alu_malu_Kalu_HI02H04_L03_S01). Copied verbatim from its app.js / style.css:
the yellow pill (the Play button's yellow, #FFD24E → #F2A80F) with a white ring and a navy mic (its
READING_MIC_PNG alpha mask), 64 px with a soft drop shadow; while it waits for the tap it pulses (scale 1.08,
1.4 s); on the tap the mic layer fades out (.45 s) and a second layer - the same pill with five navy level
bars - fades in and the bars bounce (scaleY .3 → 1, .9 / 1.1 / .8 / 1.2 / .95 s); afterwards greyed (45 %,
greyscale). Replaces r135's blue chip (HI02H04_L01_S01). Pages 3 and 5; the flow (hidden during the line,
3 s listening, the 7 s reminder) is unchanged. `assets/UI/mic_button.svg` is no longer used.
Measured: 64 px, `readingMicPulse` while waiting, mic 0 / bars 1 while listening; no console errors.

## r138 — one pulse at a time, page 3/5 layout + the repo's exact mic, a success sound on every drop, no options left behind

1. **Only the next button pulses.** Measured on pages 1-5: when आगे turned active, page 1's matra glow
   (`mpGlow` x3) and pages 2/4's «पु» pulse (`mhPulse` x2) were still running beside its pulse. While the
   visible आगे pulses, `body.nav-live` stops every animation in the page content (the button sits outside
   it). Not on the pages that move on by themselves (6 on), where the button is hidden and the train leaves.
   Measured after: nothing else running at +0.05 s, +1 s, +6 s, +15 s.
2. **Pages 3 / 5** — the word is centred under the picture (centres measured equal, x = 682); the mic sits to
   its right without pushing it off centre. The mic now matches Alu_malu_Kalu_HI02H04_L03_S01 exactly: two
   rules r137 missed - its pill inside `.mic-wave` stays still while only the five bars bounce (it bounced with
   them), and its final size 88 x 86.
3. **A success sound with every confetti** — on the coach sort pages (G5, G4, P2 and the demo) each correct
   drop now plays `sfx_fb_correct` with its confetti, as P1 and the sentence pages already did; the extra one
   the drag pages played at the very end is dropped so the last item does not sound twice (tap pages keep it).
4. **No options left behind** — when a train page finishes, whatever is left in the tray fades away
   (P1's spare «पा»); an animation, because P1's tray arrives on one that holds it visible.
Measured in the browser: all four; no console errors.

## r139 — QA round 1 (sheet 157iaKx…): BUG_01, 02, 03, 04, 06, 07, 08 case 1

Yasir: fix all except BUG_05; BUG_08 case 1 only (cases 2 and 3 ignored).
- **BUG_01 translation** - `<html translate="no" class="notranslate">` + `<meta name="google" content="notranslate">`:
  Chrome no longer offers to translate, and nothing can be translated (a translated page lost its Play button).
- **BUG_02 tab switch / minimise** - a small script at the top of the page (before anything else runs)
  suspends every AudioContext (the lesson's voice + sound effects, the game's), pauses every playing
  `<audio>`/`<video>` (the lesson music, the game's valley video), and holds anything that tries to start while
  hidden; on return everything resumes from where it was. The 9 s fallback in `say()` counts only on-screen
  time, so a hidden tab no longer skips a chain on past a waiting clip. Measured: hidden mid-line for 12 s -
  context suspended, music paused, no clip started; back - both resumed, the page carried on.
- **BUG_03 music** - 0.68 → 0.50, still stepping back under sound effects and voice (measured 0.50 idle,
  0.16 under the voice).
- **BUG_04 speaker flicker** - `body.spk-busy` keeps the speaker grey for the WHOLE sequence (any clip, a
  reveal / read-out / hint, a demo) and releases 700 ms after the last; the per-clip `vo-lock` stays as it was.
  Measured on G1: grey from the instruction through the three option names, blue once after the last.
- **BUG_06 Swifty** - the try-again face returns to her normal face 1.8 s after a wrong attempt (measured).
- **BUG_07 speaker after the answer** - once the answer is right (`state.locked`) the speaker is grey and
  ignores taps until the next page (measured: taps on the answered page start nothing).
- **BUG_08 case 1** - after the 3rd wrong attempt, besides the hand showing which coach, every OTHER coach is
  greyed and takes nothing (a card dropped there springs back, not counted) until that card is in its coach;
  then all coaches are back. Sort pages (G5, G4, P2) and the word-build page (P1). Measured on G4.
No console errors.

## r140 — QA BUG_05 (pages 3 / 5), Yasir's fix

- When «इस बटन पर टैप करिए» plays, the hand points at the MIC (so «इस बटन» can only mean that button); it
  stays until the mic is tapped.
- While the mic waits for the child, the speaker is live (blue) and replays the whole line of the word on
  screen - «गुड़, इसमें ग पर छोटी उ की मात्रा लगी है। बोलकर देखिए।» - and the 7 s reminder count starts again
  after it. During the lines themselves and the 3 s listening the speaker stays grey (r139); after the last
  word it replays the page as before.
Measured on page 3: speaker blue while waiting; tap → the line replays (speaker grey); reminder 7 s after its
end with the hand under the mic (centres equal); mic tap → hand gone, listening; no console errors.

## r141 — pages 3 / 5: the mic centred on the word

Yasir: "align the mic button with the word, it should be centre with respect to the word". Measured from the
rendered pixels: the mic's centre sat 10-12 px above the centre of the word's ink (letters + matra) on all
four words. Its offset moves 12 design px down (margin-top -43 → -31). Measured after: within ±1 px on
गुड़, धनुष, दूध, कबूतर.

## r142 — the three transition screens, from Hindi-game-gender-identify

Yasir: "extract and replace the exact same all three transition screens and their animation from this repo"
(github.com/Prashantkumar12345678/Hindi-game-gender-identify, HI02H11_L03_S02). Its screen and animation
replace ours; our voice lines, the words on screen and where the third screen stands (before the runner) stay.
- **Swifty** - that repo's `peeking_talk_up.webp` (900×900, already up and talking), copied to `assets/UI/`.
  Bottom-anchored, square, 52.8 % of the window height (max 624 px, never wider than the screen); a .3 s lift
  in (`pgUpIn`); on the first screen he sinks out (`pgPeekDown`, .34 s) before the tutorial mounts. A fresh
  blob URL per screen, so he starts from frame 0 and the 1.5 MB file is downloaded once (after the cover).
- **Sound** - its `sfx_whoosh` as the screen opens (copied as `assets/Audio/sfx_whoosh.ogg`, WAV data like our
  other clips).
- **Headline** - its magenta `#CD0FD5` line with the white stroke, sized by `--pgf`, 271 px down; blank until
  Swifty says the phrase (our measured `title_cue_ms`, counted from when the clip is heard), then it wipes in
  left to right (`pgWipe`, .9 s). Its `_fitGateTitle` keeps the line off his head on small screens.
- **Timing** - the screen lets go when the line ends (its `PEEK_MS` 1200), with its 12 s watchdog, the next
  button off while it is up, and no remount if the child has moved on.
- **One addition of ours:** our third clip is only 1.9 s, so the .9 s wipe ended just as the screen closed. The
  screen now also stays until the line has been whole for 0.7 s. The other two clips already end later.
- **Removed:** the seeking bird (`swifty_gate_seek.webp`), her lip-sync canvas and sheet (`swifty_gate_talk.webp`,
  the build's `gate_talk()`), and the letter-by-letter typewriter. Both old art files are still on disk, unused.
Measured (1382×850): all three screens show the bird centred at 369 px, the line at 271 px (above his crest),
whoosh at open; the real cover → T1 path is whoosh, then `vo_pt_tutorial`, then sink, then T1. At 740×360 the line
scales and sits above the bird. One fetch of the peek art; no console errors.

### r142 addendum — the same CSS change in `4_ENGINE/train_styles.css`
r142 took the old gate styles out of the engine copy only. `inject_train.py` re-copies `train_styles.css`
into the engine, so a later run would have brought them back and dropped the new screen's styles. The
source file now has the same change; a re-inject gives a byte-identical engine (checked). The built lesson
is unchanged.

## r143 — background music 40 %

QA: the music "still feels loud" at 50 %. Its level is now 0.40 (was 0.50). It still steps back under
sound effects and the voice, unchanged. Measured: 0.40 with no voice, 0.16 under the voice.

## r144 — background music 30 %

QA still finds the music loud at 40 %. Its level is now 0.30. The old level under a sound effect (0.32)
would now have been LOUDER than the music itself, so both dips scale down with it: 0.15 under an effect,
0.08 under the voice (the r99 proportions, about a half and a quarter). Measured: 0.30 with no voice, 0.08
under the voice. The runner game's own music (MatraRunner, 80 % by Yasir's ruling) is not touched.

## r145 — QA BUG_09 and BUG_10

QA sheet, two new entries. Same code in File3 and File5.
- **BUG_09 - the speaker during a page's opening.** On the tap pages and the word-build page the train
  rolls in silently before the question is spoken, and the speaker was live in that gap: a tap started the
  question and the page's own opening then played over it. Now EVERY page keeps the speaker grey, and
  ignoring taps, from the moment it opens until its opening voice is over (something spoken, then 700 ms
  of quiet; a page that says nothing lets go after 8 s). The speaker's tap handler also ignores taps
  whenever it is grey.
- **BUG_10 - pages 3 / 5, the mic pages.** (1) After the last word, the speaker replays only that word's
  line, not the opening line and both words. (2) While the speaker replays a word's line, the mic is greyed
  and takes no tap (a tap used to cut the line off); it is live again when the line ends. The 7 s reminder
  «इस बटन पर टैप करिए» does not grey it - the hand points at the mic while it plays.
Measured in both files: 23-50 taps on the speaker during the openings of the tap / word-build pages
started nothing (the question played once), and a tap once it is blue replays the page; on both mic
pages the mic greys during the replay and a tap on it does nothing, it pulses again after, it stays live
during the reminder, and after the last word the speaker plays only that word's line. No console errors.

## r146 — QA round 2: BUG_06, BUG_08 case 3, shake before the hint

QA round 2 + Yasir's ask on the tap pages. Same code in File3 and File5.
- **BUG_06 (round 2: "Swifty comes back to normal before the VO is complete, on all slides").** The fixed
  1.8 s timer is gone: Swifty stays sad for the whole wrong-answer sequence (the wrong sound, the shake, the
  hint line and any read-out) and turns back when it is over (250 ms of quiet after the voice). Nothing
  spoken: back after 3 s. The hand-on-the-last-option point in QA's remark is not part of this change.
- **BUG_08 case 3 ("confetti on each correct answer - once, when the activity is complete").** Option B: each
  correct drop on the sort pages and the word-build page gives the coach's glow and a soft pop; the confetti
  and the success sound come once, with the drop that completes the screen. The tap pages are unchanged
  (one answer: one confetti).
- **Tap pages (slides 8-10): shake first, then the voice.** A wrong coach shakes with the wrong sound; the
  hint (line, read-out or hand) now starts when the shake is over (520 ms), and the coaches take no tap in
  between.

## r147 — the success sound on every correct drop, confetti at the end

Yasir, on r146's option B: "why are you not using the success sfx for every correct answer - and confetti
with sfx will play after completing all options correctly". On the sort pages and the word-build page each
correct drop now plays the success sound (with the coach's glow), no confetti; the drop that completes the
screen plays the confetti with the success sound - once, not twice. Measured in both files: G5 2 drops ->
2 success sounds, 1 confetti (on the last); word build 3 letters -> 3 success sounds, 1 confetti.

## r148 — a wrong attempt: the shake and the wrong sound, then the hint

Yasir, still on BUG_09: "in case of a wrong attempt the coach shakes and the sfx plays, then the VO should
play". r146 waited only for the shake (520 ms) and only on the tap pages - but the wrong sound is audible for
0.67 s (sfx_fb_incorrect; silent from 0.669 s), so the line still came in over it, and the sort, word-build and
sentence pages did not wait at all. Every wrong attempt now plays the shake and the wrong sound on their own,
and its hint (line, read-out, hand) starts 750 ms later; no tap or drop is taken in between. Swifty's sad face
(r146) still lasts until the hint line is over.
Measured in both files, wrong sound -> hint voice: tap page 754-763 ms, sort 757-761, word build 757-765,
sentence 752-766; Swifty normal 0.3-0.4 s after the line ends; no console errors.

## r149 — the 7 s reminder after every action, not once per page

Yasir: "there is a 7 s inactivity nudge, but if the user answers (correct or incorrect) and then stays inactive
for 7 s there is no nudge". [27f] allowed ONE reminder per page, so once it had been used (the child idled
before answering), every later silence on that page got nothing. Now each action of the child (a tap or a drag)
earns the next reminder: after 7 s of quiet the page's question is asked again (the tap pages also read the
options, as before). It never loops by itself - with no action in between it is said once. A page answered
correctly stays quiet (its next button pulses). Same in File3 and File5.
Measured with real pointer taps / drags, reminder already used, then a wrong answer: the reminder comes
7.0-7.6 s after the hint ends on the tap pages (G1, G2), the sort page (G4) and the sentence page; after one
correct drop of four (G4) 6.9-7.1 s; untouched, it plays once and not again in 30 s; nothing after a correct
answer.

## r150 — the 7 s reminder repeats every 7 s while the child stays inactive

Yasir: "the VO replays only 1 time - it should play after each 7 seconds, not just once, if the user remains
inactive". The idle reminder keeps going now: after each reminder the 7 s count starts again when it has
finished speaking, so a child who stays inactive hears the question every 7 s of silence - until they act, the
page is answered, or they leave it. Same pages as before (every page where the child has to do something; not the
watch-only pages or the runner game; the mic pages keep their own 7 s reminder).
Measured, 40 s untouched, silence before each repeat: tap page G1 7.3-7.4 s (3 reminders - each also reads the
options), sort page G4 7.0-7.2 s (4), sentence page 7.0-7.1 s (4), in both files; nothing after a correct
answer; no console errors.

## r151 — pages 3 / 5: the mic hand + «इस बटन पर टैप करिए» right after the word's line

Yasir, pages 3 / 5: "when the VO «बोलकर देखिए» ends, «इस बटन पर टैप कीजिए» plays and the hand nudge appears -
currently only in case of 7 s inactivity". The reminder now opens the child's turn: 0.35 s after the line ends
(the mic's pop-in), the hand goes to the mic and «इस बटन पर टैप करिए» is said; after that, as before, it repeats
after every 7 s of nothing until the mic is tapped. Same in File3 and File5.
Measured on both words of both pages, in both files: hand + line 0.36-0.37 s after «…बोलकर देखिए» ends; the
repeat 7.0 s after it finishes; no console errors.

## r152 — the mic hand's timing as in HI02H11_L02_S03

Yasir: the hand nudge on the mic as it is done in his friend's build (github khugshalharshvardhan/
HI02H11_L02_S03-file3-, commit "hand nudge timing fixed"). Ported as it is there: the hand + «इस बटन पर टैप करिए»
come at once (0.35 s after «…बोलकर देखिए») only on page 3's FIRST word - the child's first mic; page 3's second
word and both words of page 5 get them after 7 s of inactivity, and every reminder repeats after each 7 s of
nothing until the mic is tapped. Card flag `mic_nudge_now` (T3 only, set by the builder) + their condition in
MEET_PAIR micTurn. The hand itself (pointNudgeAt, its styles) was already identical to theirs.
Measured in both files: T3 word 1 hand + line at 0.36-0.37 s, repeat at 9.0 s; T3 word 2 and T5 both words at
7.0 s; no console errors.

## r153 — cover: the speaker waits for the greeting; the play button stays (grey) during a replay

Bug found by Yasir on the cover (also present in the QA-passed build of 2026-10-23):
- **The cover's speaker repeated the greeting.** Tapped while the train was still arriving, it started the greeting at
  once, and the cover then started it again when the train parked; tapped over the greeting, it restarted it. It is now
  greyed (`.sg-vo.sg-vo-wait`) and does nothing until the cover's own greeting has finished, and its handler never
  starts the greeting while a voice is playing.
- **The play button vanished during a replay.** `.sg-btn.sg-waiting{ visibility:hidden; opacity:0 }` (train cover, r98)
  hid it whenever it was waiting. Once the button has appeared, a replay now keeps it on screen as the grey disabled
  disc (play_btn_disabled.svg), untappable until the voice ends; before it has first appeared it stays hidden as before.
Engine: lesson_template.html (cover JS) + train_styles.css (the two rules), re-injected. The same fix is in both
hand-over copies (FLN QA Passed: HI02H11_L01_S02, HI02H11_L01_S04).
Measured with real taps, in all three: taps during the train arrival and the greeting start nothing (the greeting plays
once); a tap after it replays it, with the play button visible and grey (pointer-events none) and a tap on it starting
nothing; afterwards the button is live again and the lesson starts on T1; no console errors.
