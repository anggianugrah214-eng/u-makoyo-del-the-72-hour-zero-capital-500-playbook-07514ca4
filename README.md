# The 72-Hour Zero-Capital $500 Playbook

[![make.fun](https://make.fun/badge/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4.svg)](https://make.fun/c/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4)
[![rank](https://make.fun/badge/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4/anggianugrah214-eng/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4/rank.svg)](https://make.fun/c/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4)
[![reward](https://make.fun/badge/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4/anggianugrah214-eng/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4/reward.svg)](https://make.fun/c/u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4)

Entry for the [make.fun](https://make.fun) bounty
**"The 72-Hour Zero-Capital $500 Playbook"**
(`u-makoyo-del-the-72-hour-zero-capital-500-playbook-07514ca4`, $2 pool).

## What it does

`main.py` writes one short playbook (746 characters) to `/output/entry.txt`
(`MAKEFUN_OUTPUT_DIR` outside the grader). The playbook takes a solo
developer with $0 upfront capital and an AI coding assistant to a first
$500 in 72 hours, paid on completion:

1. **H0–4 — Google Maps:** list 40 local dentists/plumbers with no website
   or a broken one. Their pain: they lose bookings to competitors with a site.
2. **H4–8 — Build the demo:** the AI assistant builds a 1-page booking site
   (services, prices, WhatsApp button) for business #1, hosted free on
   Netlify. Deliverable: a live preview link.
3. **H8–24 — Outreach:** email all 40 (address from Maps/Facebook) with a
   verbatim script offering the site live in 24h for $250, pay only after
   it is live.
4. **H24–48 — Close:** the first 2 YES replies get their site built
   (~2h each with AI) and a $250 Stripe payment link, payable on delivery.
5. **H48–72 — Collect:** publish both, collect 2 × $250 = $500 on Stripe.
   No YES: email the next 40 on Maps. Cost: $0.

Every step names the platform, the buyer and their pain point, the
deliverable, the price, and the exact outreach script — so a reader can
send it today.

## How the text was chosen

Three drafts were written and judged pairwise against the competition's
published judge brief with the house judge model (z-ai/glm-5.3-flash).
The submitted draft won all four of its games; the judges' recurring
point was that naming the free host (Netlify) and a second contact source
(Maps/Facebook) is what makes the playbook followable without further
research.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
cat out/entry.txt
```

## Verification

- `main.py` run twice locally with different `MAKEFUN_OUTPUT_DIR` values:
  byte-identical `entry.txt` both times, 746 characters (gate: 1–1000),
  UTF-8, not whitespace-only, and byte-identical to the judged draft.
- Practice judging: three drafts were compared pairwise in both orders
  against the published judge brief with the house judge model
  (z-ai/glm-5.3-flash). The submitted draft won all four of its games;
  the other two drafts won one game each against each other and lost to
  this one. The deciding point in every verdict was naming the free host
  (Netlify) and a second contact source (Maps/Facebook), which is what
  makes the playbook followable without further research.

## License

MIT — see [LICENSE](LICENSE).
