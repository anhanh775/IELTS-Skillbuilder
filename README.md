# IELTS Skill Builder (4.0+) – 30 Sessions

- `index.html` – hub page with 30 session tiles.
- `session-02/index.html` – IELTS Short Writing Practice.
- `session-03/index.html` – IELTS Short Speaking Practice (Part 1).
- `session-03/game/index.html` – warm-up game “Guess the IELTS Speaking band” (GAME button in tile 03).
- `session-04/index.html` – Extra Practice (reading: Questions 1–7, three students abroad). Its GAME button in tile 04 opens a Wayground link (set in `index.html`). It has two tabs: Reading and Speaking. The Speaking tab (Part 2) shows one cue card (“Describe your daily routine.”, edit the `CARD` object to change it), a notes box and a 1 min prep + 2 min speaking timer. Notes are saved in `localStorage` key `s4-speaking-v7`.
- `session-05/index.html` – Listening Practice 1 (audio + Information sheet gap-fill, Questions 14–19). Audio: `session-05/audio.mp3`. Answers are in the `KEY` array in the page script (words in brackets are optional; spelling is forgiven except for question 18). The audio script (`TX` array) opens after the student presses Check.

## Adding a session
1. Create `session-NN/index.html` (NN = 01 to 30).
2. In the root `index.html`, edit the `S` array: set `title`, `skill` (lr, wr or sp) and `href:"session-NN/"`. For small buttons inside a tile (like GAME), add `extras:[{label:"Game",href:"session-NN/game/",icon:"device-gamepad-2"}]`.
3. In the new page, add a link back to the hub: `<a href="../" class="back">← All sessions</a>`.

Use a different `localStorage` key prefix in each session (Writing uses `sw-`, Speaking uses `sp`).
