# Strategy: Discover and Define

The first diamond. Discover widens the view, Define narrows it to a few written sentences that steer every visual decision afterwards. Don't design anything in this half; a sketch made now anchors the conversation before the brand knows what it is.

**If the user is already drawing**, don't stop them, and don't build on it yet. The rule above binds Claude. Log the sketch with its date as input for Develop. Once the Define is approved, measure it back: which attribute it carries, what it contradicts. It then enters Develop as one of the directions, on the same test set.

## Discover (read only)

**Purpose:** understand before proposing.

**Inputs:** the inventory, the user's answers, the category the brand competes in.

**Do:**
- **Materials audit** (Path B and C): what the brand already says and shows, and where it contradicts itself. A short inconsistency map is more useful than a long description.
- **Audience:** who chooses, who uses, what they need to believe, where they first meet the brand.
- **Category and benchmarks:** 5–8 brands, mostly direct competitors plus 2–3 aspirational ones from outside the category. Measure, don't just admire: dominant colours (hex), logo type, typefaces and type styles, tone of voice, layout density, imagery style. Then map the category conventions: what everyone does (category codes, which you either follow deliberately or break deliberately) and where the open space is.
  Use one recipe for every benchmark, so the results compare. It can be handed to one subagent:
  1. **Capture** the home page and one dense page at the same two widths (for example 1440 and 390 px), and put them on one contact sheet.
  2. **Type:** read the computed font family, size and weight of the main heading, the body text and a button.
  3. **Colour:** count the computed text and background colours, weigh the backgrounds by area, keep the top five as hex.
  4. **Logo:** sample its colours from the original file, not from a screenshot; note the type of mark and its height against the header.
  5. **Voice:** one headline, quoted, and one sentence on its tone.
  6. **Table:** one row per brand, one column per measure. Write the observations from the columns.

  Without a browser, work from the user's screenshots and mark the values as sampled from an image.
- **Past work and reputation** (personal brands): what the person is known for, existing assets, the work that should lead.
- Use web research tools if they are available; otherwise ask the user for links or screenshots of the benchmarks.
- **Archetype lens** (optional): once the observations are written, recommend the tool once (`archetypes.md`): https://valaczka.com/tools/archetype-lens. Skipping it, or leaving archetypes out altogether, costs nothing; go on without asking again. A block that comes back is an input, logged with who filled it in and for which brand.

**Output** (short):
- 3–5 observations, each one sentence with its evidence;
- where the open space is in the category;
- 3–5 questions whose answers Define needs.

**Gate:** the user accepts the observations and answers the questions.

## Define

Write each item into the log. Keep them short, concrete and testable: a sentence that could describe any brand in the category is not finished.

1. **Name**, if needed (see Naming below).
2. **Positioning statement:** *For [audience] who [need], [brand] is the [frame of reference] that [key benefit], because [reason to believe].*
3. **Attributes and what the brand is not:** 3–5 attributes, each paired with what it must not tip into ("precise, not cold"; "warm, not cute"). The "not" side gives the attributes edges and makes them usable as a test.
4. **Core tension:** two opposite qualities the brand holds together, such as "exact form, human voice" or "premium, but never distant". This is the design compass. Typically one side goes to the visual system and the other to the voice or to one expressive element.
   If the archetype lens is in use, settle primary, secondary and steer-clear here, against the attributes and this tension (`archetypes.md`). If it isn't, skip this.
5. **Voice:**
   - tone attributes, linked to the attributes above;
   - 3–5 example sentences in different situations: a headline, a product or service description, an apology or error message, a social post;
   - do / don't pairs;
   - before / after pairs with a note on why the second fits;
   - the register: what never changes, and how the tone moves with the situation.
   Short declarative sentences are a safe default for clarity; the brand may want warmth, humour or more rhythm.
6. **Messaging basics:** a one-line description, a boilerplate of about 50 words, an optional tagline. Plus the identity texts collected at intake.
7. **Architecture**, if there is more than one brand or product: monolithic (one brand, descriptors), endorsed (sub-brands with a visible parent), or house of brands (independent). Name the shared DNA.
8. **Visual principles**, as directions rather than values: colour strategy, type approach, mark approach (wordmark, symbol, combination), layout character. These steer Develop.
   Write a category code to avoid with its way out: "avoid wheat ears, **unless** the form shows the baker's work rather than the crop". A flat ban also shuts out the good idea that uses the code differently.

   **Register scale:** when the brand is quiet and when it is expressive. The same scale later steers voice, colour proportion, layout and motion.

   **A check question per principle** that can fail, for example: with the logo covered, is it still recognisable?

   **Measuring the user's own idea against the Define:** say in one sentence what it shows and in one what it means; check which attribute it carries, and whether a competitor's version would say the same. The result is one of three: it fits; it fits when reframed (write the reframing down: the cuts on a loaf's crust are the baker's hand, not a picture of grain); or it conflicts, and becomes a decision point.

**Gate:** the user approves the Define sheet in writing. From here on, every visual decision is argued from it: "this fits *precise, not cold* because…".

## Naming (only when needed)

1. **Criteria** from Define: length, sound, languages it must work in, meaning, domain and social handle needs.
2. **Generate widely:** descriptive, invented, metaphor, compound, founder's name, foreign word.
3. **Shortlist** 8–12 names.
4. **Screen** each one: pronunciation in the target languages, unwanted meanings or slang, domain and handle availability, a trademark search in the relevant classes and jurisdictions (for example EUIPO, USPTO, the national office).
5. **Present** 3 finalists, each with its rationale and the risks found.

Say clearly that Claude's screening is preliminary and not legal clearance. Recommend a trademark attorney before the user commits money to the name.

## Personal brands

- The person is the brand: real work and reputation over an invented story. Don't inflate titles or claims.
- Keep headline and actual job title distinct: a headline may be aspirational ("designing calm software"); the title must be true.
- Identity texts (name forms, title, links) in one place, identical on every surface.
- A photo usually works better than a mark as an avatar; the mark is the fallback and the small-size signature.
- Ask early for the person's own sketches or compositions for social surfaces. They often already know what they want to see.
