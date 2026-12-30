# HI03H05_L02_S04 «शब्दों से वाक्य»: v5

v5 takes the SME's first-draft HTML and gives it the layout, buttons, transitions, animation and spacing of the two reference lessons:

- **file1:** SWFITY-RUN, «Compose and Decompose», HI03H11_L01_S03.
- **file2:** Bindu-aur-Chandrabindu, HI03H11_L01_S01.

The lesson content and slide order are the SME's: T1–T2 teach, G1–G8 practice, then GAME and CEL. The PPT changes (v3 deck, "Round 3" in the SME's CHANGES.md) were already in the draft's HTML and are kept.

## How to open and rebuild

- **Open the lesson:** serve this folder over http (for example `python -m http.server 8770`) and open `index.html`. `HI03H05_L02_S04.html` is the same file under the lesson's name.
- **Rebuild:** run `python -X utf8 -I _build/build.py` from this folder. The build reads the SME's draft from `_build/base/` and applies the v5 layer:
  - `_build/v5_layer.css` and `_build/v5_layer.js`;
  - unchanged blocks copied from the references into `_build/vendor/`;
  - small engine patches. Each one checks it found its target and stops the build if not.
- **Do not hand-edit `index.html`.** Edit the layer and rebuild.
- **Test:** `python -X utf8 -I _build/test_playthrough.py http://127.0.0.1:8770/index.html <outdir>` plays the whole lesson in Chromium. Add `PLAY_GAME=1` to play the real game instead of skipping it.
- **Dev mode:** add `?dev=1` to the URL. It gives page jumps, a 16:9 mask button, and ⌂ to return to the cover.

## What changed

| Area | Now (taken from) |
|---|---|
| Stage | 1333×750 design stage, scaled to fit 16:9 at any screen size, letterboxed (file1/file2) |
| Cover | 1229×646 card with a white inner rim and radius 40. Title 84 px. Monkey picture scaled up and centred. Swiftee bottom-left. Round 152 px Play button (file2 artwork). Play stays hidden until the welcome line has finished, then pops in with a sound and pulses (file2) |
| Teach pages (T1, T2) | 1229×646 box. Picture 320×352 with a soft green rim. Word tray kept on one row. Spacing follows file1 |
| Practice pages | Picture 400×400. Right column 740–800 px with an 80 px gap (file1). G4, which has no picture, uses the full width with bigger slots. G6 story: three picture strips plus a panel that fits the box |
| Question band | 1215×84 at the top, 36 px text, shrinks for long questions (file1) |
| Next button | 170×62 yellow pill with →. Pulses when ready. Greyed while Swiftee is speaking. Plays a click sound (file1) |
| Moving on | Teach pages wait for →, and after 14 s of no tap Swiftee nudges. Practice pages move on by themselves once solved and the praise line has finished, like file1/file2. Taps are ignored while a voice line is playing |
| Transition screens | file2's [r142] gate: talking Swiftee peeking up, a whoosh, a magenta headline wipe, and blur on the stage behind |
| Animation | file1's sky kit (stars and bubbles around the card). file2's celebration Swiftee on CEL, with lip-sync to the closing line |
| Read-along | Words light up orange as the sentence is read out (G1–G8 answers, G6 story cards, G7/G8 sentence strips) |
| Voice | A new page cancels the old page's lines, so lines never play over each other |
| Game | Full-screen iframe. Gets the intro message and reports `game_done`; the lesson then moves to CEL by itself |

## Assets rebuilt: please check

The SME's folder had the HTML but no `assets/` folder and no game. To make the lesson run, these were rebuilt:

1. **Pictures (`assets/Images/scn_*.png`):** cut from the screenshots in the v4 review deck. They are lower resolution than real artwork. **Replace them with the original art when available**, using the same file names and square images.
2. **Background (`assets/UI/jungle_bg.png`):** redrawn. **Cover monkey (`landing_monkey.png`):** cut out from the deck.
3. **Voice (`assets/Audio/vo_*.ogg`):** all 172 lines in `_vo_script.json`, plus a nudge line, generated with the voice `hi-IN-SwaraNeural`. **They need a listen by a Hindi speaker.** The SME's recorded voice can replace any file with the same name; then rebuild so the cache stamps update.
   - The sound effects and the two gate lines come from file2.
4. **Game (`Swiftee_Vakya_Chhalang/`):** rebuilt on 2026-12-22 in the look of the reference game Vakaya-banayein (HI02H02_L02_S01).
   - **Map and movement:** a full-screen journey map with 6 stops: bridge, door, signpost, tunnel, railway crossing, home gate. Swifty walks the drawn path, and finished stops get a green tick.
   - **Scenes:** each stop opens its own scene. The sentence goes into slots in the scene (planks, door, signboard, gears, railway boom, gate), and each stop ends with its payoff animation.
   - **Questions and answers unchanged:** the 8 sentences, their accepted orders, clues and 3-step hints are as before. Bridge and home gate each hold 2 sentences.
   - **Lines:** only wording about rivers and stones was changed to fit the journey; the lesson's game-page line now says «हर पड़ाव पर».
   - **Picture card:** it stays hidden until pictures `assets/img/pic_s1..8.webp` are added; then run `python _tools/make_game.py --data-only`.
   - **Voice:** generated, so it needs a listen.
   - **Old version:** the river version is in `_build/backup/Swiftee_Vakya_Chhalang_rivers_v1/`.

## Decisions to confirm

- **Colours:** the jungle colours (greens and the dark-blue title) are kept. Only sizes, layout and behaviour follow the references.
- **Practice pages move on by themselves** after the praise line, as in file1/file2. The SME draft waited for →. Teach pages still wait for →.

## Checks run

All checks ran in Chromium. Screenshots are in `_build/shots/`.

- **Full playthrough, cover to CEL.**
  - Play appears after the welcome line, at about 14 s.
  - T1 and T2 demos finish, then → comes up.
  - G1–G8 each move on by themselves once solved.
  - The game reports done and the lesson goes to CEL.
  - The `lesson_completed` signal fires.
  - 0 console errors, 0 failed or missing files.
- **Real game inside the lesson (journey-map version):** all 8 sentences played (39 card taps, about 4 min). The game's start line plays after the lesson's prompt. The lesson moves to CEL 0.6 s after the game finishes. No errors.
- **Hints on G1:**
  - 1st wrong tap: voice only.
  - 2nd: the slot glows.
  - 3rd: the right card glows, the other cards lock, and the hand points.
- **Page jumps:** 40 random jumps between pages. No voice line from another page played.
- **Screen sizes:** the stage stays 16:9 at 1024×768, 1280×720, 1920×1080 and 844×390, scaled with bars, nothing cut off.

## v6 (2026-12-22): the QA-passed reference's colours, and the voice overlap fixed

Reference: binduaurchandrabindu.vercel.app (file2, QA passed). Everything is in `_build/v5_layer.css`, `_build/v5_layer.js` and `_build/build.py`; rebuild as above.

### Colours and backgrounds (file2's)

| Where | Now |
|---|---|
| Cover | Blue sky with sun rays behind (`startnew_bg_plain.webp`, #47BCFD). The card is a sky with clouds and hills (`assets/Images/bg_sky.webp`, taken from file2) under a 9 px white rim, radius 44. Title #163A9E with a white outline |
| Teach box (T1, T2) | 10 px #50AAF2 blue rim on #F2F7FA grid paper, as in file2. The page round it is white |
| Practice pages | The sky-and-hills background fills the whole window; the jungle leaves in the corners are gone |
| Question band | #CBE8FF with a white rim, navy #0B3D8C text; Swifty's circle #9DDBF5 |
| Answer boxes | The sentence panel, dashed slots and strips use the reference's blues (#8BBFFF); the question labels are #386AF6. Pictures have a white rim |
| Unchanged | The wooden word planks, the pictures, and green/red for right/wrong |

### Voice and buttons

- **Overlap fixed (game page):** the lesson's 7-second idle timer can't see taps inside the game, so mid-game it said «चलिए, स्विफ्टी को…» again over the game's own voice. The game page now has no idle replay, like the celebration page.
- **Game page:** while the lesson says the game's line, the game can't be tapped, so «शुरू करें» can't start the game's voice on top of it. Leaving the game page empties its frame.
- **Page change:** a new page stops the old page's voice at once.
- **Speaker (file2 QA BUG_07/09/16/18):** the speaker is grey and ignores taps while Swifty speaks. That includes the gaps between lines, the page's opening voice, after the right answer and while the page is being left. A tap on a grey speaker does nothing.

**Checked in Chromium:** a full playthrough with every sound logged (no two voice lines overlap, 0 errors, `lesson_completed` fires), plus the speaker and game-page rules above.


## v7 (2026-12-22): the hand-drawn pictures

- All 11 lesson pictures (`assets/Images/scn_*.png`) are now the user's hand-drawn set (`Downloads/hand drwon`, 1448×1086).
  They are cut by `_build/assets_tools/place_hand_drawn.py`, which replaces `crop_scenes.py`; don't rerun that one.
  - The 8 scene pictures are cut square, at 800×800. The sparrow and peacock are wider than tall, so they are padded with their own paper colour instead of losing the bowl or tail.
  - The 3 story pictures are 900×500 (1.8:1), in story order. Row 1 is "Riya Folds a Paper Boat", row 2 is "Riya's Paper Boat After Rain" (she puts the boat in the water), and row 3 is "Riya watches her paper boat float".
- The old deck pictures are kept in `_build/backup/scn_images_v5_deck/`.
- In `v5_layer.css`:
  - The teach-page picture frame is square, 336×336 (it was 320×352).
  - On the G6 story page, the picture column is 248 px, so each frame is 1.8:1 and nothing is cut. The word panel gets the rest of the width.
  - Picture frames have a cream background (`#FBF1DE`).
- Checked in Chromium: every slide renders, all 11 pictures load (800 or 900 px wide), and there are no page errors or failed requests.

## v8 (2026-12-22): less clutter, three layouts to choose from

- **No heading on the teach pages T1 and T2.** The title in their grid box is gone. Every other page keeps its question band, with Swifty's head and the speaker at the top-left, as the user asked in a follow-up.
- **Word options look like the Vakaya-banayein repo's tiles:**
  - cream `#FFFDF7` with a 2 px `#DCD5C6` border, radius 22, the warm shadow, and dark-blue `#0B3D8C` bold text;
  - the hint glow is orange `#FF8A00`; the word being read gets a blue ring and orange text.
  - The answer row is the repo's dashed strip (3 px `#8BBFFF`). A word that lands in it is written as plain text, as in the repo. A solved sentence turns green; a wrong one turns red.
  - The G7/G8 sentence choices and the G6 story words use the same tile.
- **Three layouts for the picture and the work.** Comparison sheets are in `_build/shots/layouts/layout_a.jpg`, `layout_b.jpg` and `layout_c.jpg`.
  - **A, one card:** the picture and the work sit together in one white card.
  - **B, stacked:** picture on top, the sentence under it, the words under that, like the Vakaya-banayein repo.
  - **C, two panels:** the picture and a tinted work panel side by side, the same height, with their edges lined up.
- **Switching layouts:** add `?lay=a`, `?lay=b` or `?lay=c` to the URL; the choice is remembered. With `?dev=1`, the dev bar's «लेआउट» button cycles through them. A is the default until one is chosen.
- **Where the code is:** `_build/v5_layer.css` section (R) and the [v8] block at the end of `_build/v5_layer.js`.
- **Checks:** every page in every layout, empty and with the right answers filled in, was checked for nothing cut off, nothing under the band, nothing overlapping Swifty or →, and the full sentence staying inside its strip.
- **Layout F, SWFITY-RUN (file1), now the default (the user's choice).** It copies file1's measurements:
  - a white picture card 400×400 with a 4 px `#CFE0F7` border, radius 30 and a soft shadow, the picture set 22 px inside;
  - an 80 px gap to the right column;
  - a white sentence card with the same border on the right, with the words under it;
  - on T1/T2, the picture card and the sentence card side by side near the top of the grid box.
  - The options keep the Vakaya-banayein tiles.
  - A, B and C are still available through `?lay=a|b|c` for comparison. The dev bar button now cycles F → A → B → C.
  - Comparison sheet: `_build/shots/layouts/layout_f.jpg`. Code: `_build/v5_layer.css` section (S).
- **A full sentence always fits its card.**
  - A filled slot hugs its word again (an older size rule had kept it 124 px wide).
  - Words written into the card are 40 px (36 px in a six-word sentence).
  - If a sentence is still too wide, its words step down 2 px at a time, to no less than 28 px.
  - Checked with the answers filled in on G1, G2, G3 and G5 in all four layouts.
- **Full playthrough in layout F:** every page moves on, the lesson reaches CEL, `lesson_completed` fires, no errors.


## v9 (2026-12-28): SWFITY-RUN's (file1, QA final) chrome, placement and QA fixes

Reference: github.com/ys330573-boop/SWFITY-RUN @ `cfdef63`. Every number was measured on file1's 1333×750 stage and matched here. The lesson's content, pictures, voice lines, page order and mechanics are unchanged.

### Look and placement

| Item | Before | Now (as file1) |
|---|---|---|
| Practice-page background | sky with hills and trees (`bg_sky.webp`) | file1's watercolour sky (`assets/Images/bg_sky_watercolor.webp`, copied from file1) |
| Question band | `#CBE8FF` | white pill, 1215×84 at (77,46), 3 px white rim |
| Practice work area | centred on y≈433 | centred on y = 403: the picture card spans 203–603, as on file1's G7 |
| G4 (no picture) | tiles 27 px wider than the sentence card on each side | the card is as wide as the tile row |
| T1/T2 placement | picture far left, sentence far right, both at the top | file1's T3: picture card centred at the top (5 px `#C3C9D2` border, radius 32), sentence card centred under it, the words under that. Everything ends above आगे |
| Swifty / speaker (teach pages) | 208 px at (38,484) / (164,638) | 190 px at (28,512) / (140,646) |
| आगे | foot 89 px from the bottom | 91 px, as file1 |
| End-screen → | flat 170×62 pill | file1's 134×88 pill (4.54 px white rim, radius 44.56), popping in and then pulsing |
| End screen opened with `?slide=` | Swifty stood still (the kit had not wrapped the page yet) | mounted again with the kit: Swifty jumps, then talks with lip-sync |

The word tiles keep the Vakaya-banayein look (the user's earlier choice). Code: `_build/v5_layer.css` section (T).

### Behaviour (file1's QA fixes)

- **Engine fixes, copied unchanged** into `_build/vendor/file1_engine_qa.json` (20 patches from file1's `build.py`) and applied by `_build/build.py` [v9]:
  - the hand on आगे points at its lower edge, so the arrow stays visible;
  - right/wrong sounds are file1's `sfx_fb_correct` / `sfx_fb_incorrect` (they were synthesized tones);
  - after the tablet sleeps, a stopped audio context can no longer lock the page;
  - a voice download cannot hang: 10 s, then one retry. The line about to be spoken downloads first;
  - a stalled or never-ending line ends normally, so the page goes on;
  - a timer from a page already left cannot play its line on the new page;
  - idle voices run only while the page is in front.
- **Layer blocks, copied unchanged** into `_build/vendor/file1_qa_layer.js`:
  - wake-on-tap for the audio;
  - a tap on a grey speaker over a dead lock frees it;
  - after 6 s of no taps, every option the child can use pulses gently;
  - a hand appears only when what it points at can be pressed;
  - a hand appears on आगे after 2.5 s of quiet;
  - speaker safety nets: a blue speaker always speaks, and a lock with no sound behind it clears after 4 s.
- **On a finished teach page, the speaker** says «इस बटन पर टैप कीजिए।» instead of running the demo again (`v5_layer.js` [v9]).
- **The idle reminder** of a practice page comes after 14 s of quiet (file1's card), so the 6 s pulse is seen first.

### Checked (Chromium)

- **Full playthrough, cover → CEL:** a wrong tap on G1; every page moves on; `lesson_completed` fires; 0 errors, 0 failed requests.
- **Hint ladder on G1:**
  - 1st wrong tap: voice only.
  - 2nd: the slot glows.
  - 3rd: the card glows, 4 cards freeze, and the hand appears once the line ends.
  - The wrong tap plays `sfx_fb_incorrect`; the solved sentence plays `sfx_fb_correct`.
- **Teach pages:** the hand reaches आगे 2.5 s after it lights up. The speaker then says the आगे line.
- **Idle:** after 6 s, all 5 tiles on G1 pulse together.
- **Dev tool:** 60 random jumps, 0 voice lines from another page.
- **Screen sizes:** the stage stays 16:9 at 1024×768, 1920×1080 and 844×390.
- **Filled sentences** on G1, G2, G3, G4 and G5 stay inside their card. G6 also stays inside the stage.
- **T1/T2 at the end of the demo:** picture 90–300, sentence card 316–500, आगे at 596; Swifty does not overlap anything.

## v10 (2026-12-30): drop places as big as the words

The user's request, on the T1 screenshot: «नीचे स्पेस खाली ... ड्रॉपिंग एरिया वाला बॉक्स छोटा - उतना बड़ा रहे जितने ऑप्शंस हैं». It applies to all sentence pages.

- **T1, T2:**
  - Each drop place is now as wide as the widest word tile plus 18 px, and as tall as the tiles plus 16 px.
    - T1: 194×95 (it was 130×79; the widest word is 176).
    - T2: 151×86 (it was 102×79; the widest word is 144).
  - The tiles are one size bigger: 46 px, and 40 px in the six-word T2.
  - The column now runs down to the tiles' row. Everything still ends above आगे and clear of Swifty.
- **G1–G5:** file1's picture-beside layout is kept (the user's choice). An empty drop place grows only as far as the column can hold all of them in one row.
  - G4, the page without a picture, goes from 200 to 229 px.
  - On the pages with a picture, the column was already full.
  - A filled place still hugs its word, as before.
- **Code:** `v5_layer.css` section (U), and `v5_layer.js` [v10]. The script measures the tiles live and sets `--v10-sw` / `--v10-sh`.
- **Checked:** filled sentences on G1–G6 stay inside their cards, and the full playthrough passes (see below).

## v11 (2026-12-30)

The user's request, on the G1 screenshot:
- सारे ऑप्शन एक लाइन में;
- इमेज थोड़ी और लेफ्ट;
- कौन?/कहाँ?/क्या? लेबल सिर्फ़ टीचिंग स्लाइड में;
- ड्रॉप बॉक्स थोड़ा और बड़ा और रीसाइज़ न हो;
- T1/T2 में बॉक्स बाद में बड़ा होता दिखता है, वो पहले से ही उतना रहे।

- **G1–G5 layout:**
  - The work now spans the full width (1253 px).
  - The picture sits at the far left (x≈40): 370 px, or 340 px on the six-word pages.
  - The column fills the rest. All word tiles sit in one row (`nowrap`), at 42 px, or 38 px on the six-word pages.
- **Labels:** the question labels (कौन? कहाँ? क्या? काम है) are hidden on the practice pages. T1/T2 keep them.
- **Drop places:**
  - They are bigger, with the same fixed size empty or filled. A placed word no longer shrinks or grows its box.
    - G1/G2: 148×100.
    - G3/G5: 131×94.
    - G4: 229×127.
  - A word too wide for its box steps its font down (never below 24 px) instead of widening the box.
- **No resize glitch:**
  - The page's tiles are built before the page is attached, so the earlier fit at mount measured nothing. The boxes then jumped about 130 ms after the page appeared (T2 104→151, G1 118→148).
  - Now a MutationObserver on `#stage` fits the boxes the moment the page is attached.
  - The boxes and tiles stay invisible until they have their final size, with a 1.2 s safety fallback. The first visible frame is already the final size.
- **Code:** `v5_layer.css` section (V) and the `v11show` rule, `v5_layer.js` [v10/v11] (`V10_FIT` and the observer), and a `build.py` mount hook.
- **Checked:**
  - frame-by-frame size on T1, T2 and G1–G4: no jump, only the page's entrance zoom;
  - G1–G6 solved: the boxes keep their size and no word overflows;
  - the hint ladder gives the same results as in v9;
  - full playthrough.

## v12 (2026-12-30)

The user's request, with a file3 (HI02H02_L02_S01) screenshot: «टीचिंग स्लाइड को छोड़ करके आगे की स्लाइड्स में इस टाइप से ऑप्शन एक ही हॉरिजॉन्टल और सेंटर अलाइन लाइन».

This applies to practice pages G1–G5 only. T1/T2 are unchanged.

- **Drop area:**
  - It is now one sentence strip, as in file3's `.wb-strip`: white, 3px dashed #8BBFFF, radius 22.
  - The places inside are invisible, and the words land in it as text, as before.
  - When the sentence is right, the strip turns solid green.
  - Each place keeps its fixed size, so nothing moves or resizes.
- **Dropping:** a word dropped anywhere on the strip goes to the next empty place. Before, it had to hit one particular place.
  - Patch: the `build.py` [v12] drop handler.
  - The hint ladder is unchanged. Hint 2 lights the next place inside the strip in yellow.
- **Options:**
  - They sit in one straight row with no tilt, centred under the strip.
  - Tiles are big and cream, as in file3: #FFFDF7, 2px #DCD5C6 border, radius 26.

  | Pages | Tile height | Font |
  |---|---|---|
  | 5-word pages with a picture | 100 px | 44 px |
  | 6-word pages | 94 px | 40 px |
  | G4, no picture | 112 px | 52 px |

  - If a row would come within 30 px of the strip's edges, its tiles take a smaller size, once, before they show (`v12-tight`). This happens on G2 (रंगीन पंख, बारिश में).
- **Code:** `v5_layer.css` section (W), the `v5_layer.js` [v12] block in `fitStage`, and the `build.py` [v12] patch.
- **Checked:**
  - frame by frame: no size jump;
  - G1–G6 solved: the places keep their size and no word overflows;
  - dropping on the strip's far right fills places 1, 2, 3 in order;
  - the hint ladder gives the same results;
  - full playthrough: `lesson_completed`, with no errors and no failed requests.

## v13 (2026-12-30)

The user's request, on the T2 screenshot: «ऑप्शंस भी सेंटर अलाइन हॉरिजॉन्टली, इमेज थोड़ा बड़ा, ड्रैग-ड्रॉप वाला बॉक्स थोड़ा छोटा; गलत करके दिखाते हैं तो रेड नहीं - उसकी जगह विगल».

This applies to teach pages T1 and T2.

- **Picture:** 200 → 250 px.
- **Box:** a snugger frame.
  - Each place is now the tile + 10 px wide and + 6 px tall. It was + 18 and + 16.
  - The padding and the labels are smaller.
  - Box height: T2 184 → 146, T1 196 → 151.
  - T2 places: 151×86 → 147×72. T1 places: 194×95 → 178×78.
- **Options:**
  - They sit in one straight row with no tilt, centred.
  - All tiles have the same height: 72 px, or 66 px in the six-word T2.
  - The row ends above आगे (y 574 against आगे at 597).
- **Wrong try in the demo (T2):** no red. The strip stays white with its blue frame, and the words wiggle three times (`v13wiggle`). The engine's own shake of the strip follows, as before.
- **Code:** `v5_layer.css` section (X), and `v5_layer.js` [v13] (the snug sizes for teach pages).
- **Checked:**
  - frame by frame: no size jump;
  - the end sentences fit with no overflow;
  - full playthrough: `lesson_completed`, with no errors and no failed requests.

## v14 (2026-12-30) · game: the bridge scene in the user's art

The user supplied three pictures for the game's bridge stop (Swiftee_Vakya_Chhalang, sentences 1–2): "Turquoise River Through Golden Banks", "Empty wooden bridge frame sprite" and "Golden blank wooden game tile".

- **Assets:** `Swiftee_Vakya_Chhalang/_tools/prepare_bridge_v2.py` (re-runnable) makes three files in `assets/img/adventure/`:

  | New file | Made from | Processing |
  |---|---|---|
  | `river_bg.webp` | river picture | 1333×750 |
  | `bridge_frame.webp` | frame sprite | trimmed; the cut-out's hidden low-alpha red edge pixels removed |
  | `gold_tile.webp` | golden tile | trimmed |

  The old bridge files stay on disk but are no longer used.
- **Layout (stage px):**
  - The frame sits centred at 102,175, 1130×364.
  - The four drop places fill the frame's open middle (204,290, 946×128, 12 px apart).
    - An empty place is a white dashed outline on the water; the next one is yellow and pulses.
    - A filled place becomes a golden tile with the word.
  - The word cards are golden tiles (212×110), floating in one centred row at y 580, with the ripple under them kept.
  - Swiftee's walk across the bridge is re-aimed at the new deck height.
- **Checked:** the game's own test (`_tools/test_play.py`): RESULT PASS.
  - all 8 sentences, drag and tap, hints and "also" orders;
  - no text wider than its place or card;
  - `game_done` sent to the lesson;
  - 0 console errors and 0 bad requests;
  - file:// and both small viewports.


## [kk1] (2026-12-30): G6 story, one picture and its sentence at a time

The user's request: «इमेजेस के साथ जो एक सेंटेंस है वो 1 by 1 करके आए ... इमेज सेंटर में ... नीचे सेंटेंस ... थोड़ा सा चौड़ा ... लेफ्ट राइट ड्रैग ... एक कंप्लीट होने के बाद दूसरी इमेज ... व्यू पूरा कंप्लीट होने के बाद ही चेंज हो».

This applies to G6 only. The words, voice lines, hint ladder, analytics and auto-advance are unchanged.

- **One part at a time:**
  - The current picture is centred: 520×300 card, top at y 165.
  - Its sentence row sits under it in a wide white card: 1120×148, y 493–641. The tiles are 96 px high with a 44 px font, and the row has at least 130 px free on each side.
  - The other two parts are hidden.
- **Changing parts:**
  - When a row is complete, its word and its full sentence are said first.
  - Then the picture and row fade out in 0.34 s, the next part is put in at opacity 0, and it fades in over 0.38 s.
  - Only then are taps and hints live again.
  - Nothing slides, zooms or resizes. Measured frame by frame, the picture and row positions are identical across both swaps.
- **Drag as well as tap:**
  - A word can be dragged left or right along its row.
  - Let go at the front of the row (before the first word not yet placed), it counts exactly like a tap:
    - a right word glides from where it was let go to its place;
    - a wrong one slides back and shakes, with the same hint ladder.
  - Let go anywhere else, or off the row, it slides back with nothing counted.
  - The word holds the mouse from the moment it is pressed, so a fast drag off a narrow word (में) still works.
- **Code:**
  - `build.py` [kk1]: three asserted patches on the KAHANI_KRAM module.
  - `v5_layer.css` section (Y). It is written to win over layouts F, A, B and C.
  - `_build/test_playthrough.py` now waits for each story part before tapping.
- **Checked:**
  - Story test: one picture and one row visible at every frame.
  - The fade-out starts only after the voice has stopped (both swaps).
  - A wrong word dragged to the front is not placed.
  - A right word dropped at the back slides back.
  - Drag and tap both place words, and all three rows complete.
  - → stays hidden; the page moves on to G7 by itself.
  - Layouts A, B and C give the same placement.
  - Full playthrough: `lesson_completed` fires, with no errors and no failed requests.

## v15 (2026-12-30) · game: the bridge planks fill the frame edge to edge
- The deck now covers the frame's whole opening (stage 172–1163 × 276–434, a few px tucked under the rails and side beams), `gap:0`: 4 slots of 248×158 that meet with no space between them.
- The deck sits UNDER the bridge frame (`.adv-bridge .adv-object{z-index:2}`, `.adv-bridge .deck{z-index:1}`), so the rails, brackets and posts overlap the planks' edges like a real bridge deck.
- An empty place shows its dashed outline 14px/9px inside the slot (clear of the rails); the next one is yellow; hover brightens the outline instead of scaling the plank; the hint-3 glow ring sits inside too.
- `gold_tile.webp` re-cut: the source PNG has a faint invisible haze (alpha 1–29) far around the wood, which the old trim kept, so the wood filled only ~85% of a slot. `_tools/prepare_bridge_v2.py` now drops alpha < 30 and crops to alpha ≥ 128 (520×239). The word cards in the tray show the same tile a little larger as a result.
- Checks: `_tools/test_play.py` RESULT PASS (8 sentences, no text wider than its slot, 0 console errors, 0 bad requests, game_done). Shots: `_build/shots/v15/bridge_half.png`, `bridge_3_of_4.png`, `bridge_full.png`.

## v16 (2026-12-30) · dev bar: ⏸ pause + the mini game's levels
- `?dev=1` / `?nav=1` only; children's pages are unchanged (no kit, no bar; the game frame's address has no `?dev`).
- **⏸ रोको / ▶ चलाओ** (or the **P** key): holds the whole page — the voice (Web Audio suspended, `<audio>` paused; a line asked for meanwhile waits), CSS / Web animations and transitions, timeouts and animation frames (kept, run on ▶), interval ticks (skipped) — and tells the game frame to hold too (`swiftee:dev-pause`). A grey veil «⏸ रुका हुआ» keeps taps and keys off the page. Any other dev-bar button first lets the page go on.
- **🎮 गेम लेवल…**: «गेम शुरू से» and लेवल 1–8 (पुल · वाक्य 1, पुल · वाक्य 2, दरवाज़ा, रास्ते का बोर्ड, सुरंग, रेल फाटक, घर का गेट · वाक्य 1 / 2). A pick opens the game page with the game started straight at that sentence (no start panel, no map: Swiftee walks into the scene, its line, the cards); the lesson's own game instruction is skipped. Finishing that level goes on to the next one as usual.
- The pause kit lives once, in the game's `<script id="devPauseKit">` (Swiftee_Vakya_Chhalang/index.html); `_build/build.py` copies it into the lesson's `<head>`. The game: `?dev=1` starts the kit, `?level=N` (1–8) starts sentence N (also works when the game is opened alone).
- Build patches: `window.__devGo` (the bar's go), `frame.src = devGameSrc(d.src)`; v5_layer.js [v16], v5_layer.css [v16].
- Checks: dev test — paused 4 s on T1 and 3 s in the game: screen unchanged; tap while paused does nothing; ▶ goes on; P key; voice context suspended → running; levels 1–8 each open at the right scene / sentence and are playable; level 6 played through goes on to the home gate. Regression: game `test_play.py` PASS; lesson playthrough `lesson_completed`, no errors / failed requests. Shots: `_build/shots/v16/`.

## v17 (2026-12-30) · game: one sentence per stop (6), and the game page fills the whole window
- **6 sentences, one per stop** (was 8: two on the bridge, two at the home gate). The stops that had two keep the shorter one:
  bridge «हिरन घास खाता है।» (dropped «बंदर पेड़ पर चढ़ता है।»), home gate «दादी रोज़ तुलसी को पानी देती हैं।» (dropped «किसान सुबह-सुबह खेत में हल चलाता है।»).
  `_tools/game_lines.py` (RIVERS), game `STOP_OF / FIRST_OF / LAST_OF` = one per stop. The recorded word / sentence clips were renumbered, not re-voiced (old 3,4,5,6,8 → 2..6, checked by md5; old 7/8 removed); only the end line was re-voiced: «…आपने छहों वाक्य सही क्रम में लगा दिए।» (was आठों). Backup of the old audio: scratchpad `game17/audio_before`.
- **Full window** (as file1 [r54]): in the lesson the game's frame is parented to `<body>` (`.mg-stage.mg-body`, fixed, inset 0, z 9000: under the dev bar and the transition screens) instead of inside the scaled 16:9 stage; `V6_SILENCE_GAME` removes it when the page is left. Inside the game the 1333×750 world still fits whole (every object stays on its art), and `#bleed` fills the window round it with the current backdrop (scene background / map / start screen) mirrored across each stage edge, plus a centre copy under the stage (the stage has no backdrop of its own any more, so no hairline at its edge). The start panel's dim + blur is drawn over the whole window (`#bleedDim`, `#bleed.dim`) instead of on the stage only.
- Dev bar «🎮 गेम लेवल»: लेवल 1–6 (पुल, दरवाज़ा, रास्ते का बोर्ड, सुरंग, रेल फाटक, घर का गेट). `test_play.py` and `preview_worlds.py` updated for 6 sentences.
- Checks: game `test_play.py` RESULT PASS (6 sentences, also-orders, 6 ticks, 0 errors); lesson playthrough `lesson_completed`, no errors / failed requests; dev test PASS (pause, levels 1/3/6); the game frame covers the window at 1717×920, 1920×1080, 1280×1024, 1024×768 and goes when the page is left; seams checked pixel by pixel. Shots: `_build/shots/v17/`.

## v18 (2026-12-30) · game: the door's word pieces are blank plates in one row
- The key cards are gone: each word sits on a blank plate of the same kind as the door's lock plates (gold gradient, `#eac378` border, 14px corners, a little lift), 176×84, all four in **one horizontal row** under the door (`tray y:634`, centred on the door).
- The door's places are **equal** (deck mode `equal`, 4 × 176×84, like the cards): a filled place is that plate with its word (was a cream key tag that shrank to its word).
- The door is 7.5% bigger (object 960×606 at 378,6; was 893×564 at 412,14), its places scaled with it (deck 486,359 · 740×84) so they stay on the panel; the opening and Swiftee's walk-in are unchanged in place.
- Checks: `test_play.py` RESULT PASS (the door sentence placed by drag, no text wider than its place, 0 errors). Shots: `_build/shots/v18/`.

## v19 (2026-12-30) · game stop 3: a wall with a gate (was the signpost fork)
- The user's art: «Storybook Meadow with Sandy Path», «Golden wooden gate support post-1», «Hand-painted honeywood gate leaf-2», «Cream Plaster Wall with Terracotta Coping-3». `Swiftee_Vakya_Chhalang/_tools/prepare_wallgate_v1.py` makes `wall_meadow_bg.webp` (the meadow with the wall left and right of the gate, the two posts and a soft foot shadow painted in, so the full-window mirrored edges carry the wall on) and `gate_leaf_l/_r.webp` (the leaf and its mirror).
- The gate (two leaves, 820×180 at 260,340) stands where the sandy path meets the wall. The 5 word places sit on the gate between its rails (dashed cream outlines on the wood, the next one yellow; a filled place = the wooden word tile). The word tiles are in **one row** under the gate, the same wooden tiles as the home gate (190×82).
- Right sentence → the gate swings open (`sfx_gate_open`), Swiftee walks onto the path, through the gateway and up the winding path to the horizon (smaller and smaller, then gone); then the map transition to the next stop, as before.
- The stop's line is new and re-voiced: «रास्ते में एक दीवार आ गई है। फाटक पर शब्दों को सही क्रम में लगाइए, तब फाटक खुलेगा।». Scene label «दीवार का फाटक खोलिए»; dev bar level 3 «दीवार का फाटक». The signpost code (board, sign cards, SIGN_PAD) is gone; its old pictures stay on disk unused.
- The journey map still shows a signpost at stop 3 (the map picture itself is unchanged).
- Checks: `test_play.py` RESULT PASS (repeated runs), 0 console errors, 0 bad requests. Shots: `_build/shots/v19/`.

## v20 (2026-12-30) · game stop 4 «सुरंग»: a stone gateway with a sliding slate gate (was the gear door)
- The user's art: «Lavender-blue watercolor game backdrop-1», «Inviting watercolor cave interior-2», «Pale stone gate frame-3», «Blank Rounded Stone Game Button-4», «Movable Slate-Blue Stone Gate Panel-5». `Swiftee_Vakya_Chhalang/_tools/prepare_cave_v1.py` makes `cave_bg`, `cave_inside`, `cave_frame`, `cave_gate`, `stone_btn` (.webp).
- The pale stone gateway (1100×503 at 116,77) stands on the sand; the slate-blue stone gate fills its opening and carries the 5 word places in one row (dashed outlines, the next one yellow; a filled place = the cream stone button). The word pieces are the same cream stones, in one row below.
- Following the user's 3-step sketch: gate closed → sentence complete: the gate shudders and **slides up** into the lintel, the words riding up with it, a puff of dust → gate open: the cave inside shows; Swiftee walks to the gateway and into the cave towards its light, smaller and darker, then gone; then the map as before.
- The stop's line is new and re-voiced (8.95 s): «सुरंग पर पत्थर का फाटक बंद है। पत्थरों पर लिखे शब्दों को सही क्रम में लगाइए, तब फाटक ऊपर उठेगा।». The gear sockets and the gear cards are gone from this scene (the old pictures stay on disk unused).
- Checks: `test_play.py` RESULT PASS, 0 console errors, 0 bad requests; the lesson was rebuilt. Shots: `_build/shots/v20/`.

## v20b (2026-12-30) · stop 4: ground line + gate and word stones swapped (the user's correction)
- The gateway no longer floats: the backdrop's sky and sand are re-proportioned so the sand line (556) meets the frame's foot; the frame moved up to y 60 (foot 563) and the gate ends flush with the posts at 563. Deck y 317, tray y 614, Swiftee's walk into the cave moved up with it.
- Swapped as the user meant it: the **gate** is now the cream stone («Blank Rounded Stone Game Button-4», rim trimmed, `stone_gate.webp`) and the **word stones** (pieces + filled places) are the slate-blue stone («Movable Slate-Blue Stone Gate Panel-5», `stone_tile.webp`) with cream text. Empty places on the cream gate: muted dashed outline, the next one amber. `cave_gate.webp` / `stone_btn.webp` removed.
- Only the game file and its assets changed (the lesson iframes the game, so no lesson rebuild). `test_play.py` RESULT PASS, 0 console errors. Shots: `_build/shots/v20/` (replaced).

## v21 (2026-12-30) · game: a word lands in its place at exactly its own size (all 6 levels)
- Before: a word piece shrank or grew while flying into its place (the place had another size), and on the flex levels (wall, cave, home) the row of places re-flowed after every word. Now every word place is exactly the size of a word piece and uses the same font, so a word lands as it is (no scaling, no stretching) and no other place moves.
- `SC`: the deck modes (equal / flex / gear) and `layoutSlots()` are gone; `buildSlots()` gives every slot `card.w × card.h`, the deck centres them; `sceneFont()` = one font per sentence for the pieces and the places. `flyToSlot` reads the sizes from the layout (scale 1).
- Sizes (word piece = word place): bridge 247.75×158 (the planks still fill the frame edge to edge; the floating planks are now the same size, tray from x 206), door 176×84 (as before), wall 154×82 (font 34), cave 156×84 (38), railway 160×58 (40), home 126×82 (30; one row of 6 pieces below the gate).
- Checks: all 6 levels measured: piece = place in every level, same font, flight scale 1, places don't move after a word, no text overflow; `test_play.py` RESULT PASS, 0 console errors. Only the game file changed (no lesson rebuild). Shots: `_build/shots/v21/`.

## v22 (2026-12-30) · game stop 2 «दरवाज़ा»: the arch centred, blue word stones, the pieces just under the door
- The arch is centred on the stage (`.adv-door .adv-object` left 378 → 188.5; its painted part spans 205..1128, centre 666.5); the word places moved with it (deck x 296.5) and so did Swiftee's walk through the open door.
- The word pieces and the filled places are blue (gradient #5b9cf0 → #2f6fd0, border #1f56b0, white text; a word being read turns yellow) so they stand out on the orange door; the empty keyhole plates stay gold. Pieces and places are still the same size (176×84).
- The pieces sit just under the door, centred (tray y 634 → 598, centred on 666.5).
- `test_play.py` RESULT PASS, 0 console errors. Only the game file changed. Shots: `_build/shots/v22/`.

## v23 (2026-12-30) · game: the start panel is gone
- The «वाक्य की छलाँग / … / शुरू करें ▶» panel is removed (HTML, CSS, the start line's call, the window's dim/blur layer `#bleedDim` that went with it).
- In the lesson: the game shows the journey-map picture while the lesson says its own line, then (on `swiftee:intro`) opens the journey map straight away; taps before that are ignored there so nothing talks over the lesson. Opened on its own: it starts by itself (or on the first tap). `?level=N` (dev) unchanged.
- The start line «स्विफ्टी को अपने घर जाना है…» is no longer played (the map's own line says the same); its clip stays on disk.
- `_tools/test_play.py` / `preview_worlds.py` updated (no start button; checks: no panel, silent and no map before the intro, the map after it). `test_play.py` RESULT PASS, 0 console errors; in the lesson (slide 11) no panel, the map opens after the lesson's line with Swiftee speaking. Only the game file changed. Shots: `_build/shots/v23/`.

## v24 (2026-12-30) · the cover: the user's monkey picture, the sentence boards hang from its branch
- The cover card shows «Baby Monkey Eating a Banana.png» (`assets/Images/cover_monkey_bg.webp`, cut to the card's shape 1229×646 from the top by `_build/assets_tools/prepare_cover_bg_v24.py`, so nothing is stretched).
- The engine's own vine and its second monkey are hidden; the four wooden boards «बंदर | केला | खाता | है।» hang on ropes from the picture's branch (y 260), right of the monkey, still swinging gently; the title sits in the free sky right of the monkey, centred over the boards. Measured in card px, nothing overlaps: monkey x ≤ 310, title 480–919 × 22–157, branch 252–270, boards 361–1043 × 305–404, Play 536–693 × 485–643, Swifty x ≤ 184.
- Not rebuilt (the user asked): the CSS block `[v24]` was appended to `_build/v5_layer.css` and the same block inserted at the same place in `index.html` and `HI03H05_L02_S04.html` (still byte-identical), so a later build gives the same page. Checked at 1333×750 and 1717×920, Play → the next page, 0 console errors. Shots: `_build/shots/v24/`.
