# Make Games With GPT-6.3 Astra 🎮

**Copy-paste prompts to make your first browser game with GPT-6.3 Astra (no coding needed), plus a hand-picked list of open-source Astra games you can play, read and remix.**

Made by [@8Flindar8](https://x.com/8Flindar8): I post what actually works with AI, in plain English.
⭐ Star this repo so you can find it again.

---

## Contents

- [The idea](#the-idea)
- [What you need](#what-you-need)
- [The 6 steps (9 prompts)](#the-6-steps)
- [3 starter games to steal](#3-starter-prompts)
- [Your first evening (90 minutes)](#your-first-evening-90-minutes)
- [Open-source Astra games to play and learn from](#open-source-astra-games)
- [Tools and bigger lists](#tools-and-bigger-lists)

---

## The idea

You don't need to code. You need to know **what's fun**.

You are the game designer. Astra is the whole studio: programmer, artist, sound designer and tester. Your job is to describe the game, play it and give clear notes, like a director.

## What you need

- A paid ChatGPT plan (Plus or higher)
- A computer with a web browser
- One evening

No engine, no downloads, no code.

---

## The 6 steps

### 01. Start tiny

Lazy version (it works surprisingly well):

```
Make me a browser game I will go viral on X for.
```

Guided version:

```
I want to make my first small browser game with you. I have one
evening. Give me 5 original game ideas that are simple to build but
fun to replay. For each: one sentence pitch, what the player does
every 10 seconds, and what makes it harder over time.
My tastes: [e.g. cozy / fast / puzzles / space / animals].
No copies of existing famous games.
```

✅ Done means: you read one idea and think "I'd play that."

### 02. Write a game brief, not a wish

```
GAME      [one sentence: what it is]
PLAYER    [what you control and how: arrow keys, mouse, tap]
LOOP      [what the player does every 10 seconds]
CHALLENGE [what makes it harder over time, how you lose]
FEEL      [3 words: e.g. calm, colourful, bouncy]
WORLD     [3-5 things the player sees and hears]
HOOK      [one surprising moment in the first 20 seconds]
```

- **FEEL** is the line most people skip, and it changes everything.
- **HOOK** keeps people playing and gives you the perfect 15-second clip to post.

### 03. Build it as one file

```
Build this game as ONE single HTML file that runs in a web browser
with no internet and no extra files: [paste your brief].

Make every graphic and sound yourself in code. No external assets.
Include a start screen, a score, a game-over screen and a restart
button. Controls must be shown on the start screen.
Play-test it in your head before you finish: check the player can't
get stuck and that the first 30 seconds are easy.
Give me the file to download.
```

Download it, double-click it, play.

✅ Done means: it opens, you understand what to do without reading anything, and you want one more try.

### 04. Play it, then give director notes

```
I played it. Here's what felt wrong:
1. [e.g. the jump feels floaty]
2. [e.g. it gets hard too fast, I die after 20 seconds]
3. [e.g. I can't tell what hurts me and what doesn't]
Fix these 3 things only. Don't change anything else.
Give me the full updated file.
```

Three notes per round, no more. Repeat 3-5 times.

### 05. Add the polish ("juice")

```
Now add polish without changing the gameplay:
- small screen shake and particles when something important happens
- sound effects for every action, plus simple background music
- a short "+10" pop-up when I score
- a high score that's saved between sessions
- touch controls so it works on a phone
Keep it in one HTML file.
```

✅ Done means: you find yourself smiling at the little details.

### 06. Share it for free

- **Netlify Drop** ([app.netlify.com/drop](https://app.netlify.com/drop)): rename your file to `index.html`, put it in a folder, drag the folder onto the page. Create a free account so the link doesn't expire.
- **itch.io**: new project → "HTML" → upload a zip with your `index.html` inside.
- **GitHub Pages**: upload `index.html` to a public repo → Settings → Pages → deploy from `main`.

Then post a 15-20 second gameplay clip with the link. People scroll past a link. They stop for a video.

---

## 3 starter prompts

All three have simple heroes, so there's no hard animation.

**1 · Endless dodge**
```
A one-file browser game where I steer a tiny paper boat down a river
with arrow keys, dodging rocks and logs. It speeds up every 15
seconds. Feel: calm, watercolour, gentle music. Score = distance.
```

**2 · One-button arcade**
```
A one-file browser game with ONE button (space or tap). A little bird
flaps through gaps between clouds at night, collecting stars. Feel:
dreamy, soft glow, chime sounds. Gets faster with every 10 stars.
```

**3 · Tiny puzzle**
```
A one-file browser puzzle game: slide coloured tiles on a 4x4 grid
so matching colours touch. 10 levels, each a bit harder, with an
undo button. Feel: clean, satisfying clicks, pastel colours.
```

---

## Your first evening (90 minutes)

1. Run prompt 01 and pick one idea (10 min)
2. Fill in the brief from step 02 (10 min)
3. Build it with step 03 and play (15 min)
4. Two rounds of director notes with step 04 (30 min)
5. One polish round with step 05 (15 min)
6. Share it and post a 15-second clip (10 min)

---

## Open-source Astra games

Games made with GPT-6.3 Astra whose authors published the source code. Play them, read how they were built, and learn from the prompts. All credit goes to the authors; descriptions are based on what each author says about their game. Check each repo's license before reusing code.

| Game | What it is | Play | Code | License |
|---|---|---|---|---|
| **CDMX Eagle** by [@nim442](https://github.com/nim442) | Fly over the Aztec city of Tenochtitlan as an eagle. WebGPU, includes the author's original prompts | [play](https://nim442.github.io/cdmx-eagle/) | [repo](https://github.com/nim442/cdmx-eagle) | MIT |
| **Storm Passage** by [@0xGoldTooth](https://github.com/0xGoldTooth) | Pilot a small boat through a storm at sea. Three.js, full prompt in `prompt.md` | [play](https://storm-passage.pages.dev/) | [repo](https://github.com/0xGoldTooth/storm-passage) | MIT |
| **Aurelia: Isle of Light** by [@ammosu](https://github.com/ammosu) | Procedural island exploration, built from an empty folder, no external assets | [play](https://ammosu.github.io/aurelia-isle-of-light/) | [repo](https://github.com/ammosu/aurelia-isle-of-light) | MIT |
| **Lowtrace** by [@ammosu](https://github.com/ammosu) | Wingsuit terrain-flying, written in one 5-hour session | [play](https://ammosu.github.io/lowtrace/) | [repo](https://github.com/ammosu/lowtrace) | MIT |
| **Dustwake** by [@ammosu](https://github.com/ammosu) | First-person freeride mountain biking, written in one 6-hour session | [play](https://ammosu.github.io/dustwake/) | [repo](https://github.com/ammosu/dustwake) | MIT |
| **Riptide Pinball** by [@Ixe1](https://github.com/Ixe1) | Deep-sea 3D pinball with multiball and ramp jackpots | [play](https://ixe1.github.io/3d-pinball-gpt-astra-6-3/) | [repo](https://github.com/Ixe1/3d-pinball-gpt-astra-6-3) | not stated |
| **Powder Rush** by [@mizchi](https://github.com/mizchi) | 3D freestyle snowboarding | [play](https://mizchi.github.io/astra-6-3-game/) | [repo](https://github.com/mizchi/astra-6-3-game) | not stated |
| **Fruit Blade** by [@asv3nd3r](https://github.com/asv3nd3r) | Slice fruit in midair on a rainy mountain pass in Japan | [play](https://asv3nd3r.github.io/fruit-blade/) | [repo](https://github.com/asv3nd3r/fruit-blade) | not stated |
| **Villain Brawl** by [@xfxf](https://github.com/xfxf) | A wildly unserious keyboard arcade fighter | [play](https://xfxf.github.io/dumbest-super-villains-game/) | [repo](https://github.com/xfxf/dumbest-super-villains-game) | not stated |
| **Night Dash** by [@AKCodez](https://github.com/AKCodez) | Browser runner from one prompt and two reference images | – | [repo](https://github.com/AKCodez/night-dash) | not stated |
| **Midnight Shift** by [@zhenzhenliu-propel](https://github.com/zhenzhenliu-propel) | Japanese night-driving game, Blender + Three.js + WebGPU, built in Codex | – | [repo](https://github.com/zhenzhenliu-propel/midnight-shift) | not stated |
| **Heirloom Downs** by [@ThatMattCat](https://github.com/ThatMattCat) | Single-player horse racing | – | [repo](https://github.com/ThatMattCat/heirloom-downs) | not stated |
| **Crownfall** by [@nuel09123](https://github.com/nuel09123) | 3D chess with Three.js | – | [repo](https://github.com/nuel09123/Crownfall) | not stated |

"Not stated" means the repo has no license file: you can play and read it, but ask the author before copying the code.

Made a game with Astra and published the code? Open an issue or DM [@8Flindar8](https://x.com/8Flindar8) and I'll add it.

---

## Tools and bigger lists

- [MengTo/Skills](https://github.com/MengTo/Skills): agent skills for designers and builders, including the ones behind Meng To's Diablo-inspired dungeon game (MIT)
- [akhilm2223/unity-codex-astra-games](https://github.com/akhilm2223/unity-codex-astra-games): build Unity 6 games with Codex and GPT-6.3 Astra (MIT)
- [JackChen-me/awesome-gpt-6.3-astra-games](https://github.com/JackChen-me/awesome-gpt-6.3-astra-games): the biggest community list (470+ games)
- [aigameshq/awesome-astra-games](https://github.com/aigameshq/awesome-astra-games): a directory of 330+ Astra games

---

## The real shift

Making a game used to take a team and a year. Now it takes an idea and an evening.

**Describe the fun. Play it. Give notes.**

Follow [@8Flindar8](https://x.com/8Flindar8) for more.

<sub>Prompts in this repo are free to use (MIT). Games listed belong to their authors. Not affiliated with OpenAI.</sub>
