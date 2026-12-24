# MAD: Make A Dent

**A creative-direction skill for Claude that thinks in one idea, one image and one tiny headline.**

Say `MAD` and a product, and get ad concepts that fit in a single sentence: a visual pun, a short line with a second meaning, and a brief a designer can start on.

> Not a template. Not a copy machine. A way of thinking about ads, studied from concept-led print and social work, then turned into a set of moves you can use on any product.

---

## What it does

- Finds the idea **inside the product** instead of bolting a metaphor onto it.
- Pairs a **two-to-five word headline** with a single, tactile visual.
- Pitches **three ranked concepts** with a clear favourite, the way a creative would across a table.
- Expands the winner into an **art direction brief** or an **image-generation prompt**.
- Helps you build a **repeatable series** (one frame, a new brand each time).
- Works for **Indian and global contexts**, including festivals, idioms and film lines.

## Quick start

1. Install the skill (see below).
2. Open a chat and type:

```
MAD. Give me three ad concepts for a rubber band.
```

3. Pick a favourite, then ask:

```
MAD. Take concept 2 and write an art direction brief I can hand to a designer.
```

## Try these prompts

| Goal | Prompt |
| --- | --- |
| Get ideas fast | `MAD. Give me three ad concepts for [product]. Pick a winner.` |
| One-poster challenge | `MAD. Brief of the day: advertise [object]. One visual, headline under five words.` |
| Festive spec ad | `MAD. Self-initiated festive spec ad for [brand] for [festival]. Indian audience. Three options.` |
| Build a series | `MAD. Design a 10-post series called [name]. Rule: [one sentence].` |
| Make it designable | `MAD. Write an art direction brief and an image prompt for concept [x].` |
| Fix my idea | `MAD. Pressure test my idea: [idea]. Give me five alternative headlines.` |
| Headlines only | `MAD. Visual: [describe]. Ten headlines, two to five words, rank the top three.` |

More in [`references/starter-prompts.md`](references/starter-prompts.md).

## Installation

**Claude.ai or Claude Desktop**
1. Download this repo as a ZIP, or zip the `make-a-dent` folder.
2. Go to **Settings, then Capabilities, then Skills**, and upload the ZIP.
3. Start a new chat and type `MAD`.

**Claude Code**
```bash
git clone https://github.com/<your-username>/make-a-dent.git ~/.claude/skills/make-a-dent
```

Restart your session and the skill will load when you say `MAD`.

## What is inside

```
make-a-dent/
├── SKILL.md                      the core method and workflow
├── README.md
├── LICENSE
└── references/
    ├── copy-moves.md             eight ways to write the line
    ├── visual-moves.md           seven visual transformations and layout habits
    ├── art-direction.md          designer briefs and image prompts
    ├── series-thinking.md        building repeatable campaigns
    └── starter-prompts.md        copy-paste prompts for beginners
```

## The method in 30 seconds

1. **Look at the product**: shape, parts, ritual, sound, common phrases.
2. **Find what else it already resembles** or quietly does.
3. **Commit to the swap**: one object becomes another.
4. **Add the line** that finishes the joke the picture started.
5. **Cut** anything that needs explaining.

If the idea needs a paragraph, it is not done yet.

## Ground rules

- **Inspiration, not imitation.** The skill is built on patterns of craft. It is instructed never to reproduce existing ads or lightly reword them.
- **Spec work is labelled as spec work.** Self-initiated ideas for real brands should say so clearly.
- **Respect for brands and people.** No misleading claims, no implied endorsements, no mocking groups of people.
- **Check before you publish.** Ideas can overlap with existing work. A quick search is always wise.

## Credits and inspiration

The style study draws on the publicly visible concept work of [Manish Dodani](https://www.linkedin.com/in/dodanimanish/), including One Minute Briefs entries and a Christmas spec ad series. This project is an independent, unofficial study of craft patterns. It is not affiliated with or endorsed by him, and it does not contain or redistribute his work. All rights in the original work remain with their creators and rights holders.

Thanks also to [One Minute Briefs](https://www.oneminutebriefs.com/) for the daily challenges that keep creatives sharp.

## Contributing

Pull requests are welcome. Good contributions include:
- New copy or visual moves, with a clear anatomy and a check.
- Examples from your own original work (please only add work you own).
- Prompts for other markets, languages and festivals.
- Fixes to anything that reads as vague or too prescriptive.

## License

MIT. See [`LICENSE`](LICENSE).
