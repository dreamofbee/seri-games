# My Little Friend

Seri's third game (she is 7). She comes up with the ideas and you build them. Talk with her the same way as in the main [CLAUDE.md](../CLAUDE.md) ("Talking with Seri") and the [skateboard game's CLAUDE.md](../my-skateboard-adventure/CLAUDE.md): short friendly sentences, say what she can now see and do, guess speech-to-text slips and say what you guessed.

## Keep it Seri's own

Some of her ideas are inspired by a famous creature-collecting game franchise. That's fine as inspiration, but everything in this game must be her own: her own creature names, looks, powers and story. Don't use names, characters, art, sounds, catchphrases or items from that franchise (or any other brand). If one of her names comes out as a real brand or an existing character, gently suggest her own version and let her pick.

## How the game is built

- One file: `my-little-friend/index.html`. Plain HTML, CSS and JavaScript on a `<canvas>` in an 800×400 world (`W`, `H`), grass at y=320. Fredoka font, bright picture-book style. No build step.
- `FRIENDS` = the 3 starter friends (`null` = not designed yet, shows "Coming soon!"). Each has 3 `stages`: `n` name, `z` drawing size, `t` lines of words, `d(scale)` draws it with its feet at (0,0).
- `mode` (screens in `SCR`): `title` (▶ Play game), `pick` (all starters), `friend` (look at one; "See how they evolve" just previews stages), `home` (your friend), `picnic`, `wash`, `explore`, `bset` (2 or 3 players), `battle`, `nice` (words after a battle). Buttons are drawn on the canvas and pushed to `btns`. `fig()` draws a friend, `evoFig()` with the evolving sparkle, `pop()` floating hearts, `say()` a speech bubble.

## Seri's friends so far

1. **Blackie Whitey**: a cat with dark fur and white fur → **Jemmel** (half cat, half human: a person in a cat onesie that can't come off) → **Creammaker** (still half cat, half human; longer whiskers, really sharp paws, hair stands up on end). Seri said "Gmail" for stage 2; that's an email company's name, so Claude used "Jemmel" until she picks.
2. **Rainbow Curl**: a cat with a really curly rainbow tail → **Carnita** (like Rainbow Curl but stands on 2 legs) → **Wheatica** (keeps the rainbow tail, much bigger, body starts to look different, really sharp claws). Grey body colour was Claude's guess.
3. **Lily Tito**: a baby → **Seri** (a lot like a 7-year-old child; named after Seri herself) → **Oven** (all grown up). Looks (yellow lightning-bolt outfit, sparks, Oven's cape) were Claude's choices.

- **Types** (`ty`, `ti`, `tc` on each friend): Blackie Whitey = Dark 🌙, Rainbow Curl = Rainbow 🌈, Lily Tito = Electric ⚡.
- **Only one starter, forever**: you can look at all three but choose only one (Choose me! 💛). Saved in localStorage `mlf-friend` (`mine`), its stage `mlf-stage` (`myst`). A small "Grown-ups: start a new game" link under How to play resets it.
- **Evolving is a surprise**: there's no evolve button for your friend. Finishing a picnic, a bath or a battle gives a 35% chance (`maybeEvo`), and it happens when you get home.
- **Friendship bond** (`bond`, 0-10 hearts, `mlf-bond`): your friend is a friend, not a worker. Kind words after a battle +2, finishing a picnic or bath +1, bossy words -3.
- **Wild friends** (Seri asked Claude to make up names; pushed onto `FRIENDS` with `wild:1`, made with `fam()`). Seri's rule: every family has 3, always in this order: unevolved, first evolution, second evolution. Puffbun → Bloombun → Blossomhop 🌸 Flower (pink bunny puffball, more flowers); Splishy → Bubbleflip → Oceanella 💧 Water (blue seal-blob, tail fin, wave crown); Glimmermoth → Shimmerwing → Prismaflutter 🌈 Rainbow (moth, more rainbow wings, sparkles); Snoozlet → Hootnap → Moonwhisper ⭐ Starry (sleepy owl wakes up, moon crown); Fizzcloud → Buzzcloud → Stormfluff ⚡ Electric (cloud gets stormier). **Metatito** → Gearpurr → Chromacat 🔩 Metal: Seri designed Metatito (a purple cat, metal type, so heavy for her size she sits on a little metal stand with wheels so she doesn't topple over); Claude made up the evolutions (gears on the stand, then tank treads and a chrome helmet band). Claude also made up Toastle → Crumpetoo → Sunloafer ☀️ Sunny, Pebblet → Cobblestomp → Mountaroo ⛰️ Rock, Frostkit → Iceflurry → Blizzarina ❄️ Snow, Wiggleaf → Twiggler → Treehug 🍃 Leaf, Jellybop → Wobblegum → Sprinklequeen 🍬 Sweet. **Kikit → Kikiswish → Kiki Cobra** 🌱 Grass (Seri's choice): Seri designed Kiki Cobra as a second evolution in its own family ("not really a cobra, it's a cat, it stands on 2 legs"); Claude made up Kikit and Kikiswish, the golden stripy colours and the hood-like ruff. Each family has a one-line `ab` for the book. Wild ones are always met unevolved. Seri can rename or redesign them.
- **Explore & the Friend Halo**: on Explore you meet a wild friend (or a starter you didn't choose) and have a 1-on-1 battle (`startWild`, `wildB`). If you win, you hold up the Friend Halo (Seri's design: a golden halo with a little red ball on top, meaning "special friend"); it floats above their head and they join `team` (`mlf-team`). If you lose they run off to play. No capture balls: this is the game's own way.
- **My friends** page (`mode='mine'`): every friend with their bond bar and evolution dots, 8 at a time; ▲ ▼ buttons scroll the rows (`mr`). Team friends have their own `[bond, stage]` in `tm` (`mlf-tm`). Picnics and baths give team friends +1 bond too, and team starters can surprise-evolve like your friend.
- **Friend Book** (`mode='book'`, `pg`): a page per family. Unknown = "?"; seen on Explore (`seen`, `mlf-seen`) = picture + first stage; your friend = all 3 evolutions.
- **Bond rules** (Seri): the bigger the bond, the less bossy words hurt (-1 at 8+, -2 at 4+, else -3). A team friend at 0 hearts goes back to the meadow (leaves `team`) and must be befriended again. Your first chosen friend never leaves ("you will always have that friend"); they just feel sad.
- **Tap any friend** (at home or on My friends) to open their card (`mode='card'`, `cur`): their bond, evolution dots, and Bath time / Picnic just for them. Picnic and bath grow the bond of `cur` (`addB`). The card also has Battle and Explore, so any friend can battle with you (`fgt` = the friend battling; your side always gets nice, powerful moves from `myMoves()`). Seri: they're your friend, not your worker, so look after all of them.
- **Picnic**: tap food to share. **Bath time**: tap or rub your friend for bubbles until sparkly clean.
- **Battle**: 3 players (you + the other starters), or 1-on-1 against a wild friend found on Explore. You call out your friend's moves, which are nice and powerful (+3 sure, +5 at 85%); the others score less. First to 10 battle stars wins. Nobody gets hurt.
- **After a battle** you must say the kind words (Seri's exact lines). Win: "Well done, that was an amazing battle!" Lose: "That was an amazing battle. That was a great game, but we can get stronger together." A bossy option exists to show it makes the friend sad.

## Checking a change

Same as the main CLAUDE.md: syntax check the script with `node --check`, screenshot in Playwright on desktop and at ~390px wide, commit with a short message saying what Seri added.
