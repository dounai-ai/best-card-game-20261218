# Moonmilk Duel

A tiny original card roguelike for make.fun's "Make the best card game" bounty.
You are the Moonmilk Brewer; outlast four stages of the Night Kitchen
(Insomnia Owl, Grumpy Kettle, The Midnight Fridge, Lord Leftovers).

## Play
Open `game/index.html` in desktop Chrome — single static file, fully offline,
no network requests. Click cards to play; keys 1-5 play a card, E ends turn.
Each turn: draw 5, 3 energy. Enemies telegraph intent. Block absorbs damage,
Burn ticks each turn. Draft a new card after every stage clear.

## Hand in
`mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
copies `game/` + `screenshots/` and writes `dossier.json` via the vendored kit.

MIT licensed. Original names, art (emoji/CSS) and sounds (WebAudio synth).
