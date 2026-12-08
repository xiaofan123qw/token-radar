# Token Radar — strategy (radar-2)

## What the bounty asks

Rank the protocols whose token does not exist yet by what that token would be worth, and show a
reader how to farm each one. The judge compares dashboards pairwise on five criteria, most
important first: a working radar, the value model, the farm plans, the dashboard as a page, and
whether it looks made. This entry is built to win on the first three and to be visibly better than
a plain table on the last two.

## The value model

The starter's model (TVL x 0.25, growth, maturity) is kept as the spine, because it follows from
the snapshot's own figures and the judge's instructions name exactly those inputs: TVL, seven-day
growth and how long the protocol has run with no token. Radar-2 changes it in three deliberate
ways:

1. **Growth weighs more (0.6, clamped -50..150).** A protocol growing fast this week is likelier
   to be the one the market notices next; the clamp keeps one hot week from dominating the board.
2. **Maturity stretches to four years (0.55 + 0.45 over 1460 days).** The snapshot's oldest
   protocols have run three-plus years with no token; compressing them into a three-year window
   understates the difference between a two-month-old farm and a three-year-old institution.
3. **Chain breadth is a fourth multiplier (1 + 0.03 per extra chain, capped at 10).** Distribution
   is a real input the starter ignores: a protocol live on 10 chains reaches more wallets, more
   liquidity and more would-be holders than the same TVL on one chain. It is a snapshot figure,
   not a hardcoded list, so it satisfies the judge's "follows from the snapshot's own figures"
   rule. The cap (1.30x) keeps breadth a tiebreaker, never the story.

Unknown ages use 300 days rather than a full year, so an unlisted protocol is not credited with
maturity it has not shown.

## Coverage: the whole early radar

The watchlist is 40 protocols. The snapshot holds 210 more pre-token protocols below the $50M
floor, and the board carries every rankable one of them (about 240 rows in all) instead of a cut
of the top 160. The rules say the watchlist is a floor, never a ceiling, and that the early
protocols are the ones the radar exists to find — so the board finds all of them. Live-token
protocols (416 in the snapshot) are set aside with their market caps, never mixed into the ranking.

## Farm plans: seven steps, each with a cost and a time

Every plan is derived from the protocol's own record. The action depends on its category
(curators get vault deposits, RWA gets minting, bridges get bridging, and so on), the capital
($50-$250) on its TVL, the hold (30-60 days) on its age, and the weekly action on its category
too, so the farm reads as activity rather than a single deposit. Two steps are new against a
plain deposit-and-wait plan:

- **Step 5 checks the rewards page** on the protocol's own site before anything is claimed, so
  the reader is not sent to a phishing link.
- **Step 6 is the risk check**: it quotes the protocol's own seven-day TVL change and says a
  sharp fall means pause, not top up.

## The dashboard

- A top-five highlights row so the strongest rows are visible before scrolling.
- Value bands: the board cut by order of magnitude (whale, large, mid, early) with each band's
  row count and combined implied value, and the five chains where the most pre-token protocols
  live. Both panels are computed by the same program that wrote board.json, so they can never
  disagree with the table.
- Search, category filter, chain filter and a watchlist-only toggle; every column sorts.
- A detail view per protocol with the full model breakdown (each multiplier shown), a recompute
  check, and a one-sentence rank reason written by the program from the model's own inputs — its
  TVL place, its chain count against the board median, its seven-day growth and its age — so a
  reader can see why a row sits where it does without trusting a bare number.
- A model sandbox: three sliders (base multiple, growth weight, breadth per chain) re-rank the
  whole board live with the same arithmetic, so a reader can test the model's sensitivity instead
  of taking it on trust.
- A distinct look: deep navy ink with an amber accent, chosen palette and consistent spacing,
  built as plain HTML/CSS/JS with no framework and no network.

## What it is not

The implied value is the entry's own claim, never make.fun's, and never a prediction of whether
or when a token is issued. A protocol on the board may still have a token its DefiLlama record
does not carry; the board says it records no token, never that it has none.
