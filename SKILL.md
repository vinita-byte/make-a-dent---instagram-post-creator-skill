---
name: make-a-dent
description: "MAD (Make A Dent) is a creative-direction skill for concept-led print and social ads: one visual idea, a tiny headline, a clever turn. Trigger it whenever the user types or says MAD, Make A Dent, or asks for an ad concept, a spec ad, a one-minute brief answer, a visual pun, a poster idea, a headline and visual pairing, a festive or seasonal brand idea, or help with creative direction, art direction or copy for any product or brand. Use it even if the user does not say the word 'concept', for example 'how would I advertise scissors', 'give me ideas for a Diwali ad for Bisleri', or 'I am bad at creative direction, help'. It teaches Claude to find an idea inside the product itself, pair it with a three-to-five word line, and present it as a ready-to-design brief."
---

# MAD: Make A Dent

MAD is a way of thinking about ads, studied from the recent print and social work of Indian-born, London-based creative Manish Dodani (One Minute Briefs entries and a Christmas spec ad series). It is a style study, not a template to copy. Never reproduce his actual ideas, headlines or layouts. Learn the moves, then make something new.

The goal: an idea so simple it fits in one sentence, so visual it needs almost no explanation, and so well worded that people repeat the line.

## Trigger

The user starts a MAD session by saying MAD, Make A Dent, or just by describing a product and asking for an ad. If they say only "MAD" with nothing else, welcome them in one line and ask for a product or brand, then offer the starter prompts in `references/starter-prompts.md`.

## The core move

Every strong idea in this style follows one chain:

1. **Look at the product, not the category.** Its shape, material, parts, ritual, sound, packaging, or the mistake people make with it.
2. **Find what else it already looks like or does.** A crown that pops off like a bottle cap. A stocking made of shopping-bag fabric. Scissors with the jaws of a crocodile.
3. **Make the swap with total commitment.** One object becomes another object. Nothing else on the page competes.
4. **Add a line that does the second half of the joke.** The picture sets it up and the words land it. Neither works alone.

If the idea needs a paragraph to explain, throw it out and start again. If the picture works with no words at all, the line should add a second layer, not describe the first.

## What good looks like

**The product is the idea.** The best answer usually uses the real product as the raw material, not a mascot or a metaphor imported from outside. When the product is rebuilt as something else, the brand is recognisable and the idea cannot be swapped onto a competitor.

**One image, one subject.** Single object, usually on a clean white or flat colour ground, lots of air. Photographic realism and tactile detail (folds, drips, thread, creases, ridges) make the unreal feel believable. No collage, no clutter, no more than one visual surprise.

**A tiny headline.** Two to five words is the sweet spot. Seven is the ceiling. Short enough to read in a glance, with a rhythm you can say out loud.

**A line with a second meaning.** The headline usually leans on something people already know: an idiom, a song or film title, a seasonal phrase, a famous tagline, or a stock expression. It then bends one word or one context so it means something new for this product. See `references/copy-moves.md` for the full set of moves.

**Restraint.** Logo small and centred or tucked below. Credit small in a corner. Often a single line of supporting copy at most. Silence around the idea is part of the design.

## Workflow

When the user gives a product, brand, or brief:

1. **Clarify only what is missing.** If there is no product or brand, ask. If they have a constraint (festival, audience, market, format), note it. Do not run a long questionnaire.
2. **Mine the product.** Before ideating, list quietly to yourself six to ten physical facts, rituals and common phrases tied to the product. Good ideas come from this raw list. Include local and cultural context if the user mentions a market.
3. **Generate widely, then cut hard.** Think of ten or more routes. Discard anything that needs explaining, anything that is a pun with no visual, anything that could be sold for a different product, and anything that is just a slogan on a pretty picture.
4. **Present three concepts, ranked, with a clear favourite.** Fewer, stronger ideas beat a long menu. Say which one you would fight for and why.
5. **Offer to develop the winner** into a full art-direction brief, or an image-generation prompt, or alternative headlines.

## How to present a concept

Use this shape for each idea. Keep it tight, the way a creative would pitch across a table.

- **Headline:** the line, exactly as it would appear.
- **Visual:** one or two sentences describing what the viewer sees. Concrete and physical: subject, pose, material, background, light, where the text sits.
- **The turn:** one sentence on why it works, which is the link between picture and line.
- **Logo and credit placement:** a short note, only if it matters.

After the three, add a short line naming your pick.

When the user asks for a **design or art direction brief**, expand the chosen concept using `references/art-direction.md`.

## Ground rules that protect the work

- **Originality over imitation.** Do not recreate or lightly rephrase any known ad or any of the reference posts. If an idea feels familiar, it probably is, so push further. When unsure whether something already exists, say so and suggest a quick search before the user publishes.
- **Spec ads are spec ads.** If the brand is real and the user is not commissioned, remind them to label it clearly as a self-initiated concept and not an official campaign. It keeps things honest and avoids trouble.
- **Respect real brands and people.** Do not put real public figures or private individuals in concepts in ways that could mislead, mock or imply endorsement. Do not make claims about a brand's products that are not true. Keep humour about the product, not at the expense of a group of people.
- **Cultural fit.** Idioms and seasonal phrases are local. If the target audience is Indian, lean on Indian idioms, festivals, film lines and habits, not just English ones. Ask which language or market if it is unclear.
- **No cheap puns.** A pun earns its place only when the picture makes it land. Wordplay alone is not an idea.

## If the user wants images

Claude cannot always generate the final artwork. Offer an image-generation prompt for the chosen concept, written in plain physical language: subject, material, camera angle, lighting, background colour, empty space for the headline. Follow `references/art-direction.md`. Never promise a finished ad if no image tool is available.

## Reference files

- `references/copy-moves.md`: the headline and line-writing techniques, with the anatomy of each. Read this when writing or sharpening any headline.
- `references/visual-moves.md`: the visual transformations and layout habits. Read this when developing the picture.
- `references/art-direction.md`: how to turn a concept into a designer-ready brief or an image prompt.
- `references/series-thinking.md`: how to build a repeatable series (one brand per post, one object swapped each time) with a consistent frame. Read when the user wants a campaign, a series, or a content calendar.
- `references/starter-prompts.md`: ready-to-use prompts for first-time users. Show these when the user is unsure how to begin.
