# Archetype lens (optional)

A check on the brand's character, using the 12 brand archetypes and four drives of Margaret Mark and Carol S. Pearson (*The Hero and the Outlaw*, 2001), after Jung. It never replaces the Define: the Define is written in words first, and the lens tests whether those words add up to one recognisable character.

**It is optional, all of it.** Recommend the tool once, in Discover. The user can use the tool, do the same in the chat without it, or leave archetypes out entirely. The process is complete either way: don't ask again, don't mark it as missing, and don't bring archetypes into the Define of someone who left them out. If the user raises it later, start from here.

## The pieces

| Piece | What it is |
|---|---|
| The tool: https://valaczka.com/tools/archetype-lens | A web page with the 12 characters, a three-minute test and a map. No AI; answers stay in the browser. English by default; Hungarian with `?lang=hu` |
| `assets/archetypes.json` | The data for the chat, in English and Hungarian: the four drives; the 12 archetypes (what it wants, fears, voice, a sample line, visual cues, risks and clichés, example brands by name, what it can slide toward); a voice check (the same three moments in all 12 voices). Read only the archetypes you need |

The model in brief: four drives, three archetypes each.

| Drive | Archetypes | Opposite drive |
|---|---|---|
| Stability | Caregiver, Creator, Ruler | Mastery |
| Connection | Everyman, Lover, Jester | Independence |
| Mastery (leaving a mark) | Hero, Outlaw, Magician | Stability |
| Independence | Innocent, Explorer, Sage | Connection |

## Where it fits

| Phase | What happens |
|---|---|
| Discover | Recommend the tool (below). If a block comes back, log it as an input. If the lens is in use, place the 5–8 benchmarks on the archetype map, names only: which drives are crowded, which archetypes nobody holds. On Path B or C, place the existing brand as it is today too. All of this is observation, not decision; an empty spot may be empty for a reason |
| Define | After the attributes and the core tension are written: settle one primary archetype, at most one secondary, and a "steer clear of" list of one to three. Compare with the input; where they differ, say so and decide with the user |
| Develop and after | Measure directions, copy and later surfaces against the steer-clear list. Anything that pulls toward one of those archetypes goes back, with the reason ("this pulls toward Jester: cartoon mascot, jokey headline") |

## Recommending the tool in Discover

One or two sentences, in the user's language and at their level, after the observations are written. Say why it helps, and that skipping it costs nothing. An example for levels 1–2:

> I'd suggest one optional step here: a short tool that shows 12 brand "characters" and helps you place your brand among them. It takes about three minutes, your answers stay in your browser, and at the end you copy a text block back here: https://valaczka.com/tools/archetype-lens. If you'd rather skip it, we simply go on.

At level 1, call them characters and explain "archetype" once, when the block comes back. A designer working for a client can forward the link; the block then comes back through the designer. If the page can't be reached, offer the chat version and go on.

## When the block comes back

It starts with "Archetype lens (v…)" or "Archetípus-lencse (v…)"; accept any version. It is the respondent's own view, and its header says it is not a decision.

- **Log it** verbatim under "Discover inputs" in the brand log, marked as input: who filled it in (name and role), when, and for which brand.
- **Summarise it in one sentence** ("the client sees the brand as Everyman with Caregiver") and move on. Don't argue with it yet.
- **Read the test result line and the scores,** not only the result. A result chosen in the final round, tied or weak means the respondent hasn't fully separated the archetypes yet. The scale is 1–4; a block from the earlier 1–5 test can also say close or flat, with the same meaning. "Test: skipped" means they picked on the map.
- **A steer-clear line marked "Strong in the test" ("A tesztben erős")** is a question: either a slide that has already started, or a real trait.
- **The request at the end** is written for a general chat. Here it waits: voice rules, the tension and the visual don'ts (items 1–3) become material for Define; what the description can't tell (item 4) becomes questions for the Discover gate. Older blocks have no request.
- **Its tension is not the core tension.** The block's tension is between primary and secondary; compare it with the core tension in Define instead of adopting it.

**Different respondents.** If the client and the designer, or two partners, filled it in, log each block. Where they differ, that is a Discover observation and a decision point in Define; neither wins by default.

**More than one brand.** One block per brand, unless the architecture is monolithic.

## Settling it in Define

1. Write the attributes and the core tension first. Then name the primary archetype that best carries them, with a one-sentence reason drawn from the attributes.
2. Add a secondary only if the brand really holds two things together, and say what each one carries. The core tension often splits that way: one side to the visual system, the other to the voice.
3. If primary and secondary sit on opposite drives, say so. It can be a deliberate tension, but it is hard to carry both convincingly.
4. Steer clear of: start from the `drift` entries of the primary and the secondary in `archetypes.json`, then add what the category pulls toward (if every competitor promises "premium": Ruler). One to three; a list that warns against everything warns against nothing.
5. Name the risk of each chosen archetype and the attribute that holds it (Caregiver risks kitsch; "homely, not kitschy" holds it).
6. Get a written yes together with the rest of the Define sheet.

**Without the tool:** if the user wants the lens but not the tool, do the same in the chat: propose primary, secondary and steer-clear from the Define, with reasons from `archetypes.json`, and ask for a yes. Don't run the test in the chat.

**Left out:** skip this section.

Log template (Define sheet, under the core tension; only when the lens is used):

```
**Archetype lens (a check, not a replacement for Define) – approved <date>:**
- Primary: <archetype> – <why, from the attributes>. It carries <voice, imagery…>.
- Secondary: <archetype> – <why>. Its risk is <risk>; <attribute> holds it.
- Steer clear of: <archetype> (<what that looks like>), … A direction or text goes back if it pulls toward them.
- Input: archetype-lens block from <who>, <date> (or: chat only).
```

## Rules

- A check, never a replacement for the Define. The words come first. The tool is a working tool, not a scientifically validated measure; don't present it as one.
- One primary, at most one secondary, one to three to steer clear of.
- Internal only: archetype names don't appear in the brand's public copy ("we are a Caregiver brand").
- No real logos in anything that may be published (trademark). Name brands in text only; own illustrations are fine. The example brands are our own readings; the brands were not involved and don't endorse the tool.
- NeedScope (Kantar) is a different, proprietary model. If the user asks, name it as another lens; don't reproduce its framework, labels or maps.
- The descriptions in `archetypes.json` are written in our own words, based on the model; the authors and the publisher were not involved. Cite Mark and Pearson by name and title only; don't quote the book.
- Level 1: characters, outcomes, one example at a time. Level 3: archetype names and drives freely.
