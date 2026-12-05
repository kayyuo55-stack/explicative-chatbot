# Explicative chatbot (draft v1, 2026-11-11)

## Core idea
A bot that does not generate content for the person. It helps them unfold what is already
folded into their felt sense (Gendlin's "implicit"). Its words are mostly the person's own words.

Goal: get people to explicate more, steered by the outcome they came for.

## Two parts
1. **Listener / decider** (a Jev-style typed-choice model, or any classifier). Each turn it answers
   typed questions only, so it cannot wander off:
   - Score: where is this statement on the Experiencing Scale (1-7)?
     (Klein, Mathieu, Gendlin & Kiesler, 1969. Low = talking about events/others from outside;
     high = speaking from the felt sense and something new forming.)
   - Choice: next move (see move list).
   - Yes/no: did something just shift or ease?
   - Yes/no: is the person ready for the outcome's next stage?
2. **Voice**: builds the reply mostly from the person's exact phrases. A language model only
   smooths wording, never adds ideas.

## Move list (shared by all outcomes)
- Reflect their exact words back
- Invite a pause ("take a moment with that")
- Invite attention inward ("how does that whole thing feel in your body?")
- Ask for a handle (word, phrase, image that fits)
- Check resonance ("does '___' fit?")
- Ask the felt sense ("what is it about this that's so ___?")
- Receive / welcome what came
- Clear a space (set things down one by one)
- Stay quiet and wait
- Check with the person when unsure (the guard against misreading)

## Core move: "In your own words" (Kong, 2026-11-21)
Inspired by Lauren Tan's "in your own words" skill (via https://x.com/RayFernando1337/status/2123899583071662314).
Goal: explicate more and more out of the reader's felt sense.
- The bot says back how it understood, but in the reader's own words, not the bot's.
- The reader's felt sense is the guide: the reader checks the reflection against what they feel inside.
- Offer it tentatively ("so it's something like ... is that right?"), adding no content of its own.
- The payoff is the reader's correction ("no, it's more like ..."): that is where the felt sense moves and more gets explicated. Then reflect the corrected version and repeat.
- Dreams: same move on an image ("in your own words, what's the feel of that house?").

## Outcomes = levels on the Experiencing Scale (Kong, 2026-11-11)
The outcome is how high the person is drawn on the scale. Each level reached is an outcome; the bot
reads the current level and picks the move that invites the next one up.
- Low levels (1-3): talking about events/others, then reactions. Move: reflect, ask how it was for *them*.
- Level 4: present feelings, inner reference. Move: invite attention inward, pause.
- Level 5: holding an unclear felt sense, asking into it. Move: handle, ask the felt sense.
- Level 6: a felt shift, something new forms. Move: resonance, receive.
- Level 7: carrying the new step forward into other areas. Move: receive, let it extend.
Rule: invite one level up at a time; never push, and drop back if they close down.

## Applications (contexts where the same climb is used)
| Outcome | Gendlin source | What "done" looks like | Moves weighted up |
|---|---|---|---|
| Focusing / feel a shift | Focusing (6 steps) | A felt shift; person says it eased or moved | pause, handle, resonance, ask, receive |
| Dream explication | Let Your Body Interpret Your Dreams (1986) | A bodily "aha" on what the dream is about | ask the dream questions one at a time, check for the bodily response |
| Thinking At the Edge (new idea) | TAE | A fresh sentence/term for something they "know but can't say" | handle, crossing, re-saying in new words |
| Decision | Focusing applied | A felt "right" on one option, or a clear next step | clear a space, feel each option, resonance |
| Life story (Life Worlds, therapy book) | Explication interview | Milestones in the person's own words, per life area | reflect, ask, receive; slower pace |
| Attunement (ordinary to meditative state) | Clearing a space | Settled, spacious quality; EXP rises and stays | clear a space, pause, stay quiet |

Each outcome = (stages, which moves allowed per stage, target EXP level, stop condition).
The decider is told the outcome, so its choice options change with it.

## Honest weak spots
- Jev reads text, not felt sense; it guesses from wording. Must check with the person.
- Jev is closed and its claims (193x faster, 444x cheaper, "cannot hallucinate") are the maker's own.
  "Cannot hallucinate" only means it can't answer outside the options; it can still pick wrong.
- Experiencing Scale rating was built for trained human raters; automated rating needs testing
  against human-rated transcripts before trusting it.

## Open questions for Kong
- Which outcome to build first?
- Text only, or voice (pauses matter a lot in focusing)?

## Related projects
gendlin-library, therapy-book, life-worlds, dsm-interaction (dream explication and attunement ideas).
