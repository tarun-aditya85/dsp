# LiftLoop

## Demo app

```bash
uv sync
uv run liftloop app        # then open http://127.0.0.1:8000
```

The first start downloads two public datasets (about 50 MB), trains the models and runs the simulated
contest, which takes about a minute. Later starts are quick.

| Page | What it shows | Data |
|---|---|---|
| Today | Budget plan to approve, what-if chart | Invented brand |
| Experiments | Plan, run and read a customer A/B test | One real public test, the rest simulated |
| Proof | LiftLoop against other methods; how many client tests proof takes | Simulated |
| Models | Purchase prediction and uplift, with test results | Real public data |

**Reset demo** on the Today page restores the plan. `--rebuild` retrains everything. The app has no login and
listens on this computer only; do not put it on the internet as it is.

A website can use the A/B platform through its API: `POST /api/experiments/<id>/assign` with
`{"unit": "<customer id>"}`, then `/outcome` with `{"unit": "...", "value": 0 or 1}`. Interactive
documentation is at `/docs`. Use a random customer ID, never an email address.

Next steps are in [From Demo to Real Model](startup_guide/06_PATH_TO_REAL_MODEL.md).

## Pilot pipeline

Phase 1 of the [roadmap](startup_guide/04_ROADMAP.md): takes a brand's Shopify, Meta and Google Ads
exports and produces a daily budget plan for a person to review. It never connects to an ad account.

## Try it

```bash
uv sync
uv run liftloop demo data/demo     # synthetic brand
uv run liftloop run data/demo      # writes data/demo/output/<date>/report.md
uv run pytest
```

## Use it for a real brand

Create `data/<brand>/workspace.yaml` (copy the demo's) and add these files under `data/<brand>/input/`:

| File | Where it comes from | Needed |
|---|---|---|
| `shopify_orders.csv` | Shopify Admin > Orders > Export, plain CSV, all orders | Yes |
| `meta_ads.csv` | Ads Manager, campaign level, broken down by day. Columns: Day, Campaign name, Campaign ID, Amount spent, Impressions, Link clicks, Purchases, Purchases conversion value | One of these two |
| `google_ads.csv` | Campaign report with Day, Campaign, Campaign ID, Currency code, Cost, Impr., Clicks, Conversions, Conv. value | One of these two |
| `store_totals.csv` | `date,orders,net_sales` per day from Shopify Analytics. `net_sales` must match the order export's basis: Subtotal minus refunds | Strongly advised; without it the data is marked "not checked" |

Export dates as YYYY-MM-DD, through yesterday. The plan is blocked if any source stops earlier.

After applying changes in the ad platforms, record them so the 24-hour and 72-hour limits count them:

```bash
uv run liftloop record data/<brand> 2027-01-20 1a2b3c4d 5e6f7a8b
```

## How it decides

1. `ingest.py` cleans the exports and hashes emails.
2. `economics.py` checks the data against the store's totals and computes contribution margin.
3. `curves.py` estimates the return on the next rupee for each campaign, with uncertainty.
4. `policy.py` sets hard limits, then checks the finished plan again.
5. `allocate.py` moves money only when a cautious estimate beats an optimistic one.

## Known limits

- Curves learn from platform-reported conversions, not experiments. Set `modelling.incrementality`
  from lift tests when you have them.
- Estimates for very saturated or very scalable campaigns are pulled towards average, strongly so
  under about 10 conversions a day. This makes plans cautious.
- Average spend over the last 7 days stands in for the budget, because exports do not include budgets.
- Not covered yet: stock levels, learning phase, maximum new-customer cost, campaigns sharing a budget.
- Raw exports in `input/` contain personal data. `data/` is git-ignored; delete exports when a pilot ends.

## Run on Google Cloud

The same commands accept `gs://` paths. See [infra/deploy.sh](infra/deploy.sh).
# dsp
