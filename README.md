# IELTS Skill Builder (4.0+) – 30 Sessions

- `index.html` – hub page with 30 session tiles.
- `session-02/index.html` – IELTS Short Writing Practice.
- `session-03/index.html` – IELTS Short Speaking Practice (Part 1).
- `session-03/game/index.html` – warm-up game “Guess the IELTS Speaking band” (GAME button in tile 03).
- `session-04/index.html` – Extra Practice (reading: Questions 1–7, three students abroad). Its GAME button in tile 04 opens a Wayground link (set in `index.html`). It has two tabs: Reading and Speaking. The Speaking tab (Part 2) shows one cue card (“Describe your daily routine.”, edit the `CARD` object to change it), a notes box and a 1 min prep + 2 min speaking timer. Notes are saved in `localStorage` key `s4-speaking-v7`.
- `session-05/index.html` – Listening Practice (three tabs). Practice 3: Jane’s grandfather’s bookshop, matching Questions 26–30 (select A–G), audio embedded from SoundCloud (`embed` URL in the practice object). Practice 1: Mike Davis interview, audio `session-05/audio.mp3`. Practice 2: Language Study Fair, audio `session-05/audio-2.mp3`. Each practice is one object in the `PR` array in the page script: `rows` (sheet layout), `KEY` (answers; words in brackets are optional, spelling is forgiven unless `exact:true`), `TX` (audio script, opens after the student presses Check) and `MK` (words highlighted in the script), `vocab` (list of [word, IPA, Vietnamese meaning], shown in the collapsible “Từ vựng bổ trợ” box). To add Practice 3, add another object to `PR` and an audio file. Links: `session-05/#2` opens Practice 2. The GAME button in tile 05 opens a Wayground link (set in `index.html`). The GAME button in tile 05 opens a Wayground link (set in `index.html`). localStorage keys: `s5-listening1-v1`, `s5-listening2-v1`, `s5-listening3-v1`. A gap with `sel:1` renders as an A–G drop-down; a practice can have a `box` (option list).
- `session-06/index.html` – Listening 09 (page 23, Giorgio’s bedroom). Two tabs, no audio and no questions: (1) “Từ vựng” – the `VOC` array (groups of `[word, pos, IPA, Vietnamese, example]`), with 🔊 British-English speech (browser Web Speech API) and a “hide meaning” self-test toggle; (2) “Transcript” – the `TX` array (text inside `[[double brackets]]` is underlined, as in the book). The page holds two practices (`PR` array: Practice 1 = Giorgio’s bedroom, `VOC1`/`TX1`; Practice 2 = Giorgio calls Prime Location Agency, listening script [04], `VOC2`/`TX2`), switched with pills under the header. Hash = practice*2+tab: `#1` P1 vocab, `#2` P1 transcript, `#3` P2 vocab, `#4` P2 transcript.

## Adding a session
1. Create `session-NN/index.html` (NN = 01 to 30).
2. In the root `index.html`, edit the `S` array: set `title`, `skill` (lr, wr or sp) and `href:"session-NN/"`. For small buttons inside a tile (like GAME), add `extras:[{label:"Game",href:"session-NN/game/",icon:"device-gamepad-2"}]`.
3. In the new page, add a link back to the hub: `<a href="../" class="back">← All sessions</a>`.

Use a different `localStorage` key prefix in each session (Writing uses `sw-`, Speaking uses `sp`).
