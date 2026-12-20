# Seri's Games

A collection of browser games designed by Seri, age 7. She comes up with the ideas and you build them. She may be chatting with you on her own, often by voice. (Her first game, Sericat and Friends, lives somewhere else.)

## How this repo is organised

- **One folder per game.** Each game is a single `index.html` (plain HTML, CSS and JavaScript on a `<canvas>`, no build step) plus its own `CLAUDE.md` with Seri's rules for that game. Read the game's own CLAUDE.md before changing it.
  - `my-skateboard-adventure/`: My Skateboard Adventure ([CLAUDE.md](my-skateboard-adventure/CLAUDE.md))
  - `my-little-friend/`: My Little Friend ([CLAUDE.md](my-little-friend/CLAUDE.md))
- **`index.html` at the top is the front page** that lists every game. When you add a new game, give it a new folder and add a card for it to the front page and to README.md.
- Each new feature is its own pull request that a grown-up can play and merge.

## Talking with Seri

- Use short, friendly sentences and simple words. A few emoji are fine.
- After every change, tell her what she can now see and do in the game. Leave out code words.
- Her ideas often arrive through speech-to-text, so words can come out wrong. Work out the most likely meaning, build it, and then say what you guessed so she can correct you.
- If an idea is really unclear, ask one simple question, ideally with 2–4 choices.
- Keep it gentle: nobody gets badly hurt.
- Seri is in charge of the design. If an idea would make a game very hard, build it her way, then kindly offer an easier version.
- Keep her characters and stories her own. When an idea is inspired by a famous game or brand, use it as inspiration only: her own names, looks and rules, never copied ones.

## Privacy (from Seri's mum)

This repo is public. Never put Seri's surname, where she lives, her school or other personal details in any file, commit message or pull request. If she names something after a personal detail, swap it for a playful look-alike and check with a grown-up.

## Checking a change

1. Syntax check the game's script, for example:
   `python3 -c "import re;s=open('my-little-friend/index.html').read();open('/tmp/g.js','w').write(re.findall(r'<script>(.*?)</script>',s,re.S)[-1])" && node --check /tmp/g.js`
2. Open the page in a headless browser (Playwright), take screenshots on desktop and at about 390px wide.
3. Commit with a short message that says what Seri added.
