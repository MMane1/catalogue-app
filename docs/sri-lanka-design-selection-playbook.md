# Finding Designs That Sell — Sri Lanka Domestic Fabric & Apparel Retail

A practical playbook for deciding *which designs to buy* using signal you can actually get,
starting from records that are currently messy and offline.

> **Scope note.** This is written from general knowledge of the Sri Lankan domestic market,
> not from your sales data (which isn't digitised yet) and not from any code in `catalogue-app`
> (which is currently an empty Cloudflare Workers scaffold). Anything rate-, duty-, or
> price-specific should be verified against current figures before you commit money.

---

## The core principle

You will be wrong about which designs sell. Everyone is. Professional buyers in fashion
retail are wrong a large fraction of the time, and the ones who make money are not the ones
with better taste — they are the ones who **detect being wrong faster and react harder**.

So the goal is not a crystal ball. The goal is a loop:

> **buy wide and shallow → measure honestly → reorder winners fast → kill losers early**

Every recommendation below serves that loop. If you take only one thing: *stop buying deep
on unproven designs.* Depth on an unproven design is where retail money dies.

---

## Phase 0 — Mine the data you already paid for

You have years of invoices, spreadsheets and WhatsApp threads. That is the cheapest signal
available to you, because you've already bought it. Do not start from zero.

**Digitise 24 months, not everything.** Twenty-four months covers two Avurudu cycles, which
is the minimum to separate "seasonal" from "actually popular."

**Capture only six fields per line:**

| Field | Why |
|---|---|
| Date | Seasonality |
| Item description (verbatim) | Raw material for attribute tagging |
| Quantity | Volume |
| Unit price (LKR) | Price-band analysis |
| Shop / region | Regional taste varies enormously |
| Cost price (if recoverable) | Margin, not just revenue |

**Clean the tails, skip the middle.** Rank every SKU by revenue. Fully clean the **top 20%**
and the **bottom 20%**, and leave the middle rough. Your winners and your dogs carry almost
all the information; the mushy middle teaches you nothing and will consume most of the effort
if you let it.

**Sanity check before you trust it:** does the digitised data show an April spike? If it
doesn't, your extraction is broken — go back and fix it before drawing any conclusions.

---

## Phase 1 — Build an attribute vocabulary

This is the highest-leverage step in the entire document, and the one most retailers skip.

"SKU 4102 sold well" is a fact about the past that tells you nothing about the design sitting
in front of you today. **"Medium-scale florals in saturated tones on rayon, at the LKR 450–650
band, sell well in the Western Province"** is a fact you can act on when buying something new.

Attributes generalise. SKUs don't.

Tag every cleaned SKU across eight dimensions, each with a **short closed list** — resist
adding values, because a vocabulary with 300 terms is just SKUs again:

1. **Base cloth** — cotton · cotton blend · rayon/viscose · linen blend · polyester ·
   georgette · chiffon · art silk/silk · denim · shirting
2. **Hand / weight** — light & drapey · medium · structured
3. **Colour family** — ~12 families (red, maroon, pink, orange, yellow, green, teal, blue,
   navy, purple, brown/beige, black, white/off-white)
4. **Tone** — pale · mid · saturated/dark
5. **Pattern type** — solid · floral · geometric · abstract · stripe/check · batik ·
   ethnic motif · novelty/placement print
6. **Pattern scale** — micro · small · medium · large
7. **End use** — saree · osari · salwar/shalwar · frock/dress · shirting · sarong ·
   uniform · kidswear
8. **Price band** — 4–5 bands in LKR, set to your own ladder
9. **Occasion** — daily · office · festive · wedding/formal · religious-white

Then compute, per attribute value: **units sold**, **sell-through at day 30/60**,
**markdown rate**, and **reorder rate**. Now you have a buying guide instead of a history book.

**Watch for interactions.** The useful findings are usually two attributes together — large-scale
prints may work in saturated tones and fail in pale ones. Look at pairs, not just single columns.

---

## Phase 2 — Treat the local calendar as a demand model

This is where local knowledge beats any imported trend forecast. If you model season as
spring/summer/autumn/winter you will be wrong roughly all year — Sri Lanka has no cold season
and its demand peaks are **festival- and religion-driven**.

### The annual demand map

| Period | Event | What moves | Commit by |
|---|---|---|---|
| **April 13–14** | **Sinhala & Tamil New Year (Avurudu)** | **The peak.** New clothes are near-universal. Traditional motifs, light/bright tones, kidswear | **Dec–Jan** |
| May (Poya) | Vesak | White, modest, simple | Mar |
| June (Poya) | Poson | White, modest | Apr |
| Shifting (~11 days earlier/yr) | Ramadan → **Eid al-Fitr** | New clothes tradition; strong in Colombo, Kattankudy, Beruwala, Puttalam, Trinco | ~2 months prior |
| Oct/Nov | **Deepavali** | Bright/saturated, saree & art silk; strongest in North & East | Aug–Sep |
| December | Christmas + year-end | Broad commercial peak, gifting, party wear | Sep–Oct |
| January | **School reopening** | Uniform shirting — white & blue. Predictable, low-glamour, reliable volume | Oct–Nov |
| Post-Avurudu; Dec–Jan | **Wedding season** | Saree, osari, bridal, formal. High value per unit | 3 months prior |
| Monthly | Poya days | White & modest wear; also shifts footfall patterns | — |

### One specific, free, recurring signal

The **Avurudu *nekath* colour** — the auspicious colour prescribed in the year's *litha*
(almanac) for New Year rituals — is **published months in advance and changes every year**.
It measurably moves April purchasing, and it is one of the few genuinely predictive signals in
this market that costs nothing to obtain.

Get the litha as soon as it's out, and make sure your April buy is weighted toward that colour.
Most small retailers react to it in March, when stock is already committed. Reacting in
December is a real edge.

### Climate constraints (year-round, not seasonal)

- **Hot and humid all year.** Breathable fibres win on comfort — cotton, rayon/viscose, linen
  blends. Polyester sells on price alone; know which of those two you're competing on.
- **Monsoons** — southwest May–Sep (west/south), northeast Dec–Feb (north/east). Affects
  footfall and drying time, which affects fabric preference more than you'd think.
- **Colour fastness is a commercial issue, not a technical one.** Strong sun plus frequent
  washing means a design that fades gets no reorder no matter how good it looked on day one.
  Wash-test anything from a new supplier before buying deep.

---

## Phase 3 — Regional and cultural filters

Sri Lanka is not one market. Buying one assortment for the island is the most common
avoidable error.

| Region | Character |
|---|---|
| **Western** (Colombo, Gampaha, Kalutara) | Highest purchasing power, most Westernised, fastest trend adoption. Not representative of anywhere else |
| **Central** (Kandy, Matale, NuwaraEliya) | More traditional; Kandyan osari matters |
| **Northern** (Jaffna, Vavuniya) | Tamil-majority; distinct taste; Deepavali peak; saree-heavy |
| **Eastern** (Batticaloa, Kattankudy, Trincomalee) | Mixed Tamil & Muslim; modest wear essential; Eid is the peak |
| **Southern / Uva / North Central** | More price-sensitive; traditional; slower trend adoption |

### Colour and modesty conventions worth encoding as hard flags

- **White is context-dependent.** It signals both religious observance (Vesak, Poson, national
  dress) *and* funerals. The motif and styling decide which one a customer reads.
- **Black-and-white combinations** can read funereal depending on styling and community.
- **Saffron / monastic orange** — avoid for general apparel; the association is unambiguous.
- **Modesty norms vary sharply by region and community.** Sleeve length, neckline and coverage
  that sell fine in Colombo 7 can be unsellable in Kattankudy or Jaffna. This is not a matter
  of degree — it's a yes/no gate on whether the item can be sold at all in that shop.

Add a "regional suitability" flag to each design *before* allocating stock. Catching this at
allocation is cheap; catching it via markdowns is expensive.

### Price sensitivity is the dominant constraint

Since the 2022 economic crisis, import restrictions, currency volatility and compressed
purchasing power have made price sensitivity the single strongest force in this market.
Consumers traded down and have not fully traded back up.

Practical consequence: **a design only "sells well" at a price point people can pay.** Evaluate
every candidate as a *design-at-a-price*, never as a design alone. And because landed cost can
move between order and arrival on duty and FX, check that a design still clears your margin
floor at a pessimistic exchange rate before committing.

---

## Phase 4 — Test demand before committing money

Five tests, cheapest first. Run them in order and stop as soon as a design fails.

**1. Pettah audit — free, monthly.**
Walk the wholesale market with a phone. Photograph what's stacked high at the front (moving)
and what's being discounted (dead). Log it against your attribute vocabulary. This is the most
underrated competitive intelligence available to you and it costs an afternoon.

**2. WhatsApp broadcast — free.**
Send 6–10 design options to your existing customer list. Count sample requests and price
enquiries per design. WhatsApp is the dominant commerce channel here; your customer list is an
asset most retailers never query.

**3. Social pre-test — a few thousand rupees.**
Post candidates to Facebook or TikTok with a small boost. Engagement rate per design is a
usable pre-order proxy, and TikTok in particular is where under-30 fashion discovery happens
now. Cheap, fast, and directionally honest.

**4. Single-shop pilot.**
One shop, small quantity, two weeks, before any island-wide rollout. Choose a shop that is
*typical*, not your best-performing one — your flagship will flatter everything.

**5. Buy wide and shallow, then reorder.**
Many designs, low depth each. Reorder aggressively on whatever moves in the first 30 days.
**Reorder speed beats forecast accuracy** — always. Negotiate reorder lead time with suppliers
as hard as you negotiate unit price; it is worth more.

---

## Phase 5 — The scoreboard and the kill rule

Run this monthly. Half an hour, same metrics every time.

**Metrics, in order of honesty:**

1. **Reorder rate** — the only metric that can't be faked. A first order can be curiosity or
   a customer being polite; a reorder means it actually moved off the shelf.
2. **Sell-through at day 30 and day 60** — the early warning system.
3. **Markdown rate** (% of units sold below full price) — your true failure signal. Revenue
   reports hide this; a design can look fine on revenue and have been entirely liquidated.
4. **Gross margin per unit sold**, not revenue. Revenue rankings systematically flatter cheap,
   heavily-discounted, low-margin lines.

**Set the rules in advance, in writing, before you have a favourite:**

- **Kill rule** — e.g. below X% sell-through at day 30 → mark down and do not repeat the
  attribute combination this season.
- **Scale rule** — e.g. above Y% sell-through at day 30 → reorder immediately, and buy
  adjacent variants (same pattern, sibling colourways).

Deciding these thresholds *before* you're emotionally attached to a design is the entire point.
Written in advance they're policy; written afterwards they're an argument.

**Quarterly:** refresh attribute win-rates and let them set the next buy. Over a year or two
this compounds into a genuine, defensible read on your own market — which no imported trend
forecast can give you.

---

## Traps to avoid

- **Copying Western or Indian trend forecasts wholesale.** Different climate, calendar, body
  norms, price ladder. Use them for print/colour inspiration, never for timing or volume.
- **Buying your own taste.** Buyer taste skews more upmarket and more urban than the mass
  market. Your data should overrule you, and the scoreboard exists to make that possible.
- **Over-indexing on Colombo.** If you sell island-wide, a Colombo-weighted read will
  mislead you everywhere else.
- **Depth on unproven designs.** Covered above, worth repeating — it is the main way retailers
  in this category lose money.
- **Chasing a trend already visible in Pettah.** By the time it's stacked high in the wholesale
  market, the margin is gone. Use Pettah to see what's *dying*, and to validate — not to find
  new ideas.
- **Ignoring reorder lead time when negotiating.** A supplier who is 10% cheaper but can't
  reorder inside six weeks will cost you more than they save.

---

## Suggested sequencing

| When | Do |
|---|---|
| **Month 1** | Digitise 24 months, tails only. Define the attribute vocabulary and freeze it |
| **Month 2** | Tag winners and losers. Compute attribute win-rates. Start the monthly Pettah audit |
| **Month 3** | Set kill/scale thresholds in writing. Run your first WhatsApp and social pre-tests |
| **Month 4+** | Run the loop. Buy wide/shallow, measure at day 30, reorder hard, review quarterly |
| **Each Dec–Jan** | Get the litha, weight the April buy to the nekath colour, commit the Avurudu order |

The first two months are unglamorous data work with no visible payoff. That work is what makes
every buying decision afterwards better, and there is no shortcut around it.
