# Submission

Team **featherweight**: one local model, `qwen2.5-coder:1.5b` (0.99 GB).

## 1. Fight card

The scored config: seed 12345, `ROWS=50`, `PRESET=medium`. It was run from a clean checkout of this repo's upstream `main` on Windows 11 with an RTX 4050 Laptop GPU. The same card as JSON is in [`fight-card.json`](fight-card.json), so `check-card` can run on it. Locally it prints `PASS`.

# Fight card: Otari Fight Night

**featherweight** beat the stock team by **+91.3 points**: net repair 97.5% vs 6.2% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-02T19:44:49+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Windows 11 (AMD64)
- CPU: Intel64 Family 6 Model 183 Stepping 1, GenuineIntel
- RAM: 20 GB
- GPU: NVIDIA GeForce RTX 4050 Laptop GPU (6141 MiB)
- Ollama 0.30.11, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams\stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5-coder:1.5b` |
| Net repair | 6.2% | **97.5%** (+91.3) |
| Problems fixed | 28 / 81 | 79 / 81 |
| Clean cells broken | 23 | 0 |
| Cells exactly right (reference) | 69.4% | 99.2% |
| Duplicates kept | 1 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 1 | 0 |
| Rows a model lost or garbled (kept as-is) | 11 | 1 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 13 | 45 |
| Request seconds (including failures) | 83.0 | 64.9 |
| Requests | 12 | 79 |
| Model weights loaded | 1.93 GB | 0.99 GB |
| Net repair per GB | 3.2 | 98.5 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 50.0%, vendor 11.8%, amount 61.5%, category 28.6%, note 0.0%

Repair rate per column, yours: date 100.0%, vendor 100.0%, amount 84.6%, category 100.0%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 79 |
| Errors | 0 | 0 |
| Prompt tokens | 17434 | 41387 |
| Completion tokens | 6117 | 6843 |
| Avg gateway latency (ms) | 6885 | 803 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| junk | qwen2.5-coder:1.5b | 1 | 3 | 0.5 | 0 | 0 |
| dedup | qwen2.5-coder:1.5b | 11 | 55 | 9.0 | 1 | 0 |
| junk-again | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| amount | qwen2.5-coder:1.5b | 7 | 50 | 9.7 | 0 | 0 |
| v-whole-harvest-market | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-corner-grocer | qwen2.5-coder:1.5b | 1 | 3 | 0.6 | 0 | 0 |
| v-fresh-fields | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| v-daily-pantry | qwen2.5-coder:1.5b | 1 | 3 | 0.6 | 0 | 0 |
| v-blue-fork-bistro | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-taco-lane | qwen2.5-coder:1.5b | 1 | 2 | 0.6 | 0 | 0 |
| v-noodle-house | qwen2.5-coder:1.5b | 1 | 1 | 0.5 | 0 | 0 |
| v-sunrise-diner | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-metro-transit | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-city-cab-co | qwen2.5-coder:1.5b | 1 | 3 | 0.7 | 0 | 0 |
| v-rapid-rail | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-blue-line-scooters | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-northside-power | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| v-clearwater-utility | qwen2.5-coder:1.5b | 1 | 3 | 0.6 | 0 | 0 |
| v-fiber-net | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-metro-gas | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-maple-court-apartments | qwen2.5-coder:1.5b | 1 | 3 | 0.7 | 0 | 0 |
| v-riverside-lofts | qwen2.5-coder:1.5b | 1 | 3 | 0.7 | 0 | 0 |
| v-oak-street-property | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-starlight-cinema | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-vinyl-vault | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-game-den | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-riverside-theater | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| v-greenleaf-pharmacy | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-summit-dental | qwen2.5-coder:1.5b | 1 | 2 | 0.8 | 0 | 0 |
| v-wellness-clinic | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-clear-vision-optics | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| v-paper-trail-supply | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-desk-depot | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-print-hub | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-cable-depot | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| vendor-fix | qwen2.5-coder:1.5b | 1 | 1 | 0.4 | 0 | 0 |
| cat-groceries | qwen2.5-coder:1.5b | 1 | 9 | 1.4 | 0 | 0 |
| cat-dining | qwen2.5-coder:1.5b | 1 | 6 | 1.0 | 0 | 0 |
| cat-transport | qwen2.5-coder:1.5b | 1 | 7 | 1.1 | 0 | 0 |
| cat-utilities | qwen2.5-coder:1.5b | 1 | 5 | 1.0 | 0 | 0 |
| cat-rent | qwen2.5-coder:1.5b | 1 | 7 | 1.1 | 0 | 0 |
| cat-entertainment | qwen2.5-coder:1.5b | 1 | 6 | 1.0 | 0 | 0 |
| cat-health | qwen2.5-coder:1.5b | 1 | 6 | 1.0 | 0 | 0 |
| cat-office | qwen2.5-coder:1.5b | 1 | 4 | 0.7 | 0 | 0 |
| cat-lookup | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-groceries | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-dining | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-transport | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-utilities | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-rent | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-entertainment | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-health | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-office | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| date | qwen2.5-coder:1.5b | 17 | 50 | 13.6 | 0 | 0 |
| n-monthly | qwen2.5-coder:1.5b | 1 | 4 | 0.7 | 0 | 0 |
| n-reimbursable | qwen2.5-coder:1.5b | 1 | 3 | 0.7 | 0 | 0 |
| n-shared-with-roommate | qwen2.5-coder:1.5b | 1 | 3 | 0.7 | 0 | 0 |
| n-receipt-attached | qwen2.5-coder:1.5b | 1 | 3 | 0.6 | 0 | 0 |
| n-paid-by-card | qwen2.5-coder:1.5b | 1 | 7 | 1.2 | 0 | 0 |
| n-auto-pay | qwen2.5-coder:1.5b | 1 | 5 | 0.9 | 0 | 0 |
| n-gift | qwen2.5-coder:1.5b | 1 | 3 | 0.6 | 0 | 0 |
| n-empty | qwen2.5-coder:1.5b | 1 | 22 | 2.7 | 0 | 0 |
| note | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| junk | 276 | 40 | 0.7% | 0.7% | ollama: 1 |
| dedup | 5263 | 946 | 12.9% | 13.9% | ollama: 11 |
| junk-again | 0 | 0 | 0.0% | 0.0% | n/a |
| amount | 5896 | 1124 | 14.6% | 15.0% | ollama: 7 |
| v-whole-harvest-market | 304 | 45 | 0.7% | 0.8% | ollama: 1 |
| v-corner-grocer | 361 | 64 | 0.9% | 1.0% | ollama: 1 |
| v-fresh-fields | 0 | 0 | 0.0% | 0.0% | n/a |
| v-daily-pantry | 358 | 64 | 0.9% | 1.0% | ollama: 1 |
| v-blue-fork-bistro | 311 | 47 | 0.7% | 0.8% | ollama: 1 |
| v-taco-lane | 300 | 45 | 0.7% | 0.9% | ollama: 1 |
| v-noodle-house | 249 | 47 | 0.6% | 0.8% | ollama: 1 |
| v-sunrise-diner | 252 | 58 | 0.6% | 0.9% | ollama: 1 |
| v-metro-transit | 299 | 43 | 0.7% | 0.8% | ollama: 1 |
| v-city-cab-co | 363 | 64 | 0.9% | 1.0% | ollama: 1 |
| v-rapid-rail | 246 | 61 | 0.6% | 0.9% | ollama: 1 |
| v-blue-line-scooters | 253 | 63 | 0.7% | 1.0% | ollama: 1 |
| v-northside-power | 0 | 0 | 0.0% | 0.0% | n/a |
| v-clearwater-utility | 368 | 64 | 0.9% | 1.0% | ollama: 1 |
| v-fiber-net | 247 | 64 | 0.6% | 1.0% | ollama: 1 |
| v-metro-gas | 242 | 62 | 0.6% | 0.9% | ollama: 1 |
| v-maple-court-apartments | 380 | 67 | 0.9% | 1.0% | ollama: 1 |
| v-riverside-lofts | 380 | 70 | 0.9% | 1.1% | ollama: 1 |
| v-oak-street-property | 257 | 54 | 0.6% | 0.9% | ollama: 1 |
| v-starlight-cinema | 305 | 45 | 0.7% | 0.8% | ollama: 1 |
| v-vinyl-vault | 301 | 45 | 0.7% | 0.8% | ollama: 1 |
| v-game-den | 292 | 43 | 0.7% | 0.8% | ollama: 1 |
| v-riverside-theater | 0 | 0 | 0.0% | 0.0% | n/a |
| v-greenleaf-pharmacy | 307 | 45 | 0.7% | 0.8% | ollama: 1 |
| v-summit-dental | 304 | 91 | 0.8% | 1.3% | ollama: 1 |
| v-wellness-clinic | 307 | 45 | 0.7% | 0.8% | ollama: 1 |
| v-clear-vision-optics | 0 | 0 | 0.0% | 0.0% | n/a |
| v-paper-trail-supply | 301 | 45 | 0.7% | 0.8% | ollama: 1 |
| v-desk-depot | 243 | 64 | 0.6% | 1.0% | ollama: 1 |
| v-print-hub | 246 | 52 | 0.6% | 0.9% | ollama: 1 |
| v-cable-depot | 0 | 0 | 0.0% | 0.0% | n/a |
| vendor-fix | 468 | 31 | 1.0% | 0.6% | ollama: 1 |
| cat-groceries | 711 | 169 | 1.8% | 2.1% | ollama: 1 |
| cat-dining | 546 | 115 | 1.4% | 1.6% | ollama: 1 |
| cat-transport | 598 | 126 | 1.5% | 1.7% | ollama: 1 |
| cat-utilities | 491 | 92 | 1.2% | 1.6% | ollama: 1 |
| cat-rent | 624 | 126 | 1.6% | 1.6% | ollama: 1 |
| cat-entertainment | 539 | 115 | 1.4% | 1.6% | ollama: 1 |
| cat-health | 549 | 109 | 1.4% | 1.5% | ollama: 1 |
| cat-office | 431 | 75 | 1.0% | 1.1% | ollama: 1 |
| cat-lookup | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-groceries | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-dining | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-transport | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-utilities | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-rent | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-entertainment | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-health | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-office | 0 | 0 | 0.0% | 0.0% | n/a |
| date | 12820 | 1419 | 29.5% | 21.0% | ollama: 17 |
| n-monthly | 419 | 75 | 1.0% | 1.1% | ollama: 1 |
| n-reimbursable | 390 | 67 | 0.9% | 1.1% | ollama: 1 |
| n-shared-with-roommate | 376 | 64 | 0.9% | 1.0% | ollama: 1 |
| n-receipt-attached | 371 | 61 | 0.9% | 1.0% | ollama: 1 |
| n-paid-by-card | 616 | 140 | 1.6% | 1.8% | ollama: 1 |
| n-auto-pay | 482 | 97 | 1.2% | 1.4% | ollama: 1 |
| n-gift | 365 | 58 | 0.9% | 0.9% | ollama: 1 |
| n-empty | 1380 | 337 | 3.6% | 4.2% | ollama: 1 |
| note | 0 | 0 | 0.0% | 0.0% | n/a |

Most request time: **date** (21.0%). Most tokens: **date** (29.5%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c, `qwen2.5-coder:1.5b` d7372fd82851
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 42023
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `58a104d27e33`. Team file sha256 `11468fd21b9a`, stock `13571dac3037`.

### Second seed

We ran the same team on the same machine on a second seed, 4242. That card also passes `check-card`. The full card is in [`cards/seed-4242/fight-card.md`](cards/seed-4242/fight-card.md), and its JSON is in [`cards/seed-4242/fight-card.json`](cards/seed-4242/fight-card.json).

| | Seed 12345 | Seed 4242 |
|---|---|---|
| Featherweight net repair | **97.5%** | **100.0%** |
| Stock net repair | 6.2% | 36.6% |
| Delta | **+91.3** | **+63.4** |
| Problems fixed | 79 / 81 | 93 / 93 |
| Clean cells broken | 0 | 0 |
| Request seconds (team) | 64.9 | 68.4 |
| Net repair per GB | 98.5 | 101.0 |

The stock team swings a lot from seed to seed (6.2% and 36.6%). Featherweight stays between 97.5% and 100%, with no clean cells broken on either seed.

## 2. Team

**Featherweight: one 0.99 GB model, `qwen2.5-coder:1.5b`.** Every other entry we could see when we started used `qwen2.5:3b` (1.93 GB). Two of them had tried a 1.5B model and given up on it: one reported 56.8% net repair, another found the 1.5B model never set `drop`. We took that as our question. What exactly makes this job too hard for a small model, and can the team file take those parts away?

We found three things. Each came from reading the model's replies in `fight-log.jsonl`:

1. **Repairing a whole row is too much for a 1.5B model.** Asked to fix every column at once, it fixes some, breaks others and echoes the rest. So no stage asks it to:
   - every model stage either tags rows with `"drop": true` or rewrites **one** column;
   - it replies with `{"id", "<column>"}` pairs only.

   A `vote` stage with a single model works as a column lock. The referee takes back that one column and nothing else, so a stage can never break a column it was not asked about. The card shows **0 clean cells broken**.
2. **The referee's fixed user turn pulls small models into echoing whole rows.** That turn says "Return the corrected rows ... with the same keys". Prompts that say *EXACTLY two keys* and name every column not to output got 2-key replies back. Short replies are also why the team is fast: 79 of them take about 65 s.
3. **Small models copy a plausible input value instead of replacing it.** Told "the category is transport", a 1.5B model still keeps `commute`. Told "the vendor is Metro Transit", it keeps `Metro Transit   ` with the trailing spaces. What worked was naming the old value and forbidding the copy:
   - for categories: *"the rows you get all have an old category label: commute, Travel, ... In the new labels every one of these is transport"*;
   - for vendors: *"do not copy the vendor cell, type the clean name"*.

**So plain routing does every lookup that the generator makes deterministic, and the model only stamps the answer.**

| Stage | What it does | Why it is there |
|---|---|---|
| `split-junk` → `junk` | Rows with an empty id get `"drop": true`. | A kept junk row costs 5 broken cells. A single empty row made the model reply `[]`, so junk gets its own prompt. `split-junk-again` runs after dedup as a second sweep. |
| `dedup` | Every row gets `"drop": true`. | The referee keeps one copy per id and refuses to delete a unique row. So tagging every row is safe, and it removes every duplicate. The card's "refused" count comes from this, by design. |
| `amount` | Fixes one column, using digits from the row itself. | Runs **before** the category stamp, because a swapped row hides its amount in the category column. |
| `by-vendor-spelling` → 31 `v-*` stages | Each vendor goes to its own stage, in the 4 letter cases and the double-space form the generator produces. The model types the clean name. | A 1.5B model will not reliably turn `SUMMIT DENTAL` into `Summit Dental` from a list, but it will type a name it is given. Anything else, such as a typo, falls to `vendor-fix`, which picks from the list. |
| `by-vendor` → 8 `cat-*` stages | Each group only stamps one category word. | Vendor → category is a fixed table, so the model never has to know which vendor is which category. |
| `leftover-labels` → `syn-*` | Rows whose category is still an old label are asked again, with that label named. | Catches the copies from point 3. |
| `date` | Fixes one column, in batches of 3. | The prompt holds the seven formats and the fixed year 2026 from `corrupt.py`. |
| `by-note` → `n-*` | Each of the 7 notes goes to a stage that types the clean note. That covers plain, double-spaced, and in curly quotes with the generator's spacing. Blank notes go to a stage that keeps them blank. | Same copy problem as vendors. `"*"` falls back to a general note stage. |

Everything the prompts and route tables know comes from `fightnight/corrupt.py`, which the rules allow: the vendor list, the category synonyms, the notes, the date formats and the year. There are no dataset ids or golden rows, and the card's answer-key check is clean.

**Why `qwen2.5-coder:1.5b`.** We measured each job on its own, with the same prompt and the same rows. The numbers are dirty cells fixed:

| Job (rows) | qwen2.5:0.5b | qwen2.5:1.5b | gemma3:1b | llama3.2:1b | **qwen2.5-coder:1.5b** | qwen2.5:3b |
|---|---|---|---|---|---|---|
| amount, 2 seeds (100) | | 60 | 69 | | **93** | 82 (11 clean broken) |
| stamp one category word, 4 seeds (200) | 114 | 137 | 177 | 130 | **189** | 183 |

The coder model beat the 3B model at both, at half the weight.

**Which stage made the difference.** For each ablation we removed or replaced one part and kept everything else. Each one ran through the referee's own pipeline and grader, calling Ollama directly, on seeds 12345, 4242 and 2026. The numbers are net repair:

| Variant | 12345 | 4242 | 2026 | Mean |
|---|---|---|---|---|
| **Full team** (`qwen2.5-coder:1.5b`) | 97.5% | 100.0% | 94.1% | **97.2%** |
| Without the junk stages (only `dedup` tags rows for removal) | 84.0% | 93.5% | 94.1% | 90.5% |
| Without the vendor route (every row goes to `vendor-fix`, which picks from the 31-name list) | 87.7% | 98.9% | 93.1% | 93.2% |
| Without `leftover-labels` | 97.5% | 96.8% | 94.1% | 96.1% |
| Without the note route (one general note stage) | 97.5% | 100.0% | 94.1% | 97.2% |
| Same team on `qwen2.5:3b` (1.93 GB) | 87.7% | 96.8% | 96.1% | 93.5% |
| Same team on `qwen2.5:1.5b` | 88.9% | 63.4% | 84.3% | 78.9% |

The junk stages and the vendor route made the biggest difference. Swapping the model mattered more than removing any single stage.

- **Without the junk stages**, `dedup` alone leaves junk rows behind. On seed 12345, 2 junk rows are kept, which costs 10 broken cells, and net repair falls to 84.0%.
- **Without the vendor route**, the vendor column on seed 12345 drops to 58.8%, against 100% with the route. Picking from a list of 31 names, the model keeps odd capitals and spaces. Typing one name it is given, it does not.
- **Without `leftover-labels`**, seed 4242 drops to 89.7% on the category column, against 100% with the pass. Those are the copied old labels from point 3.
- **Without the note route**, the mean is unchanged, but the note column is not. On seed 12345 the general note stage fixed 66.7% of note cells, against 100% with the route. The net only matches because the amount stage happened to do better in that run.
- **On `qwen2.5:3b`**, the same team scores 93.5%, at twice the weight. It also takes about 100 s per run against 64 s, and it misreads more dates. **On `qwen2.5:1.5b`**, 14 to 16 rows per run come back unreadable, and the mean falls to 78.9%. The coder model is what makes the small-model plan work.

**Holds across seeds.** We ran the final team in the lab on six seeds:

| Seed | 12345 | 4242 | 777 | 31337 | 99 | 2026 |
|---|---|---|---|---|---|---|
| Net repair | 98.8% | 100% | 100% | 98.9% | 97.9% | 94.1% |

The mean is 98.3%. On seeds 99 and 2026 the generator blanked some notes (2 and 3 cells), with no other copy to recover them from. That caps those seeds at 97.9% and 97.1%, so three of the six seeds are at their ceiling. What is left:
- now and then a one-decimal amount (`23.8` stays `23.8`);
- the odd vendor typo combined with a case change.

**Pound for pound.** On the card the team loads 0.99 GB of weights and spends 64.9 s of request time on 79 requests. That is **98.5 net repair per GB**, against 3.2 for stock (1.93 GB, 83.0 s).

## 3. Feedback (the friction log)

Specific beats polite.

**Where did setup or the fight slow you down or break?** Steps to reproduce if you can.

<!-- Answer in your own words. -->

**What did you look for in Otari (dashboard, logs, config) and not find?**

<!-- Answer in your own words. -->

**Would you put Otari in front of your own local models after this? Why or why not?**

<!-- Answer in your own words. -->

## 4. Video

<!-- Link to the screen recording (up to 3 minutes, your own voice). -->

[Featherweight demo on YouTube](https://youtu.be/STIacbxGUYc) (2:37). The fight in the video is a real screen recording on my laptop, sped up 13 times, and the voice is mine.
