# Fight card: Otari Fight Night

**featherweight** beat the stock team by **+63.4 points**: net repair 100.0% vs 36.6% on 50 rows (57 messy, 93 problems), preset `medium`. Generated 2026-12-02T20:18:15+00:00.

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
| Net repair | 36.6% | **100.0%** (+63.4) |
| Problems fixed | 43 / 93 | 93 / 93 |
| Clean cells broken | 9 | 0 |
| Cells exactly right (reference) | 76.5% | 100.0% |
| Duplicates kept | 1 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 1 | 0 |
| Rows a model lost or garbled (kept as-is) | 11 | 3 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 14 | 42 |
| Request seconds (including failures) | 80.8 | 68.4 |
| Requests | 12 | 81 |
| Model weights loaded | 1.93 GB | 0.99 GB |
| Net repair per GB | 19.0 | 101.0 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 82.4%, vendor 31.6%, amount 45.5%, category 37.9%, note 33.3%

Repair rate per column, yours: date 100.0%, vendor 100.0%, amount 100.0%, category 100.0%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 81 |
| Errors | 0 | 0 |
| Prompt tokens | 17521 | 42618 |
| Completion tokens | 5950 | 7214 |
| Avg gateway latency (ms) | 6712 | 826 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| junk | qwen2.5-coder:1.5b | 1 | 2 | 0.4 | 0 | 0 |
| dedup | qwen2.5-coder:1.5b | 11 | 55 | 8.7 | 3 | 0 |
| junk-again | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| amount | qwen2.5-coder:1.5b | 7 | 50 | 9.7 | 0 | 0 |
| v-whole-harvest-market | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-corner-grocer | qwen2.5-coder:1.5b | 1 | 1 | 0.7 | 0 | 0 |
| v-fresh-fields | qwen2.5-coder:1.5b | 1 | 1 | 0.7 | 0 | 0 |
| v-daily-pantry | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-blue-fork-bistro | qwen2.5-coder:1.5b | 1 | 1 | 0.5 | 0 | 0 |
| v-taco-lane | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-noodle-house | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| v-sunrise-diner | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| v-metro-transit | qwen2.5-coder:1.5b | 1 | 3 | 0.6 | 0 | 0 |
| v-city-cab-co | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-rapid-rail | qwen2.5-coder:1.5b | 1 | 4 | 0.8 | 0 | 0 |
| v-blue-line-scooters | qwen2.5-coder:1.5b | 1 | 3 | 0.7 | 0 | 0 |
| v-northside-power | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-clearwater-utility | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| v-fiber-net | qwen2.5-coder:1.5b | 1 | 4 | 0.8 | 0 | 0 |
| v-metro-gas | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-maple-court-apartments | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-riverside-lofts | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| v-oak-street-property | qwen2.5-coder:1.5b | 1 | 2 | 0.9 | 0 | 0 |
| v-starlight-cinema | qwen2.5-coder:1.5b | 1 | 1 | 0.7 | 0 | 0 |
| v-vinyl-vault | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-game-den | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| v-riverside-theater | qwen2.5-coder:1.5b | 1 | 2 | 0.6 | 0 | 0 |
| v-greenleaf-pharmacy | qwen2.5-coder:1.5b | 1 | 1 | 0.7 | 0 | 0 |
| v-summit-dental | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-wellness-clinic | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| v-clear-vision-optics | qwen2.5-coder:1.5b | 1 | 3 | 0.7 | 0 | 0 |
| v-paper-trail-supply | qwen2.5-coder:1.5b | 1 | 2 | 0.9 | 0 | 0 |
| v-desk-depot | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| v-print-hub | qwen2.5-coder:1.5b | 1 | 1 | 0.6 | 0 | 0 |
| v-cable-depot | qwen2.5-coder:1.5b | 1 | 6 | 1.1 | 0 | 0 |
| vendor-fix | qwen2.5-coder:1.5b | 1 | 1 | 0.4 | 0 | 0 |
| cat-groceries | qwen2.5-coder:1.5b | 1 | 4 | 0.8 | 0 | 0 |
| cat-dining | qwen2.5-coder:1.5b | 1 | 3 | 0.6 | 0 | 0 |
| cat-transport | qwen2.5-coder:1.5b | 1 | 12 | 1.8 | 0 | 0 |
| cat-utilities | qwen2.5-coder:1.5b | 1 | 7 | 1.1 | 0 | 0 |
| cat-rent | qwen2.5-coder:1.5b | 1 | 4 | 0.7 | 0 | 0 |
| cat-entertainment | qwen2.5-coder:1.5b | 1 | 4 | 0.8 | 0 | 0 |
| cat-health | qwen2.5-coder:1.5b | 1 | 7 | 1.1 | 0 | 0 |
| cat-office | qwen2.5-coder:1.5b | 1 | 9 | 1.5 | 0 | 0 |
| cat-lookup | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-groceries | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-dining | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-transport | qwen2.5-coder:1.5b | 2 | 11 | 1.9 | 0 | 0 |
| syn-utilities | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-rent | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-entertainment | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-health | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| syn-office | qwen2.5-coder:1.5b | 1 | 2 | 0.5 | 0 | 0 |
| date | qwen2.5-coder:1.5b | 17 | 50 | 13.3 | 0 | 0 |
| n-monthly | qwen2.5-coder:1.5b | 1 | 4 | 0.7 | 0 | 0 |
| n-reimbursable | qwen2.5-coder:1.5b | 1 | 6 | 1.1 | 0 | 0 |
| n-shared-with-roommate | qwen2.5-coder:1.5b | 1 | 4 | 0.8 | 0 | 0 |
| n-receipt-attached | qwen2.5-coder:1.5b | 1 | 4 | 0.8 | 0 | 0 |
| n-paid-by-card | qwen2.5-coder:1.5b | 1 | 8 | 1.4 | 0 | 0 |
| n-auto-pay | qwen2.5-coder:1.5b | 1 | 5 | 0.9 | 0 | 0 |
| n-gift | qwen2.5-coder:1.5b | 1 | 3 | 0.6 | 0 | 0 |
| n-empty | qwen2.5-coder:1.5b | 1 | 16 | 2.1 | 0 | 0 |
| note | qwen2.5-coder:1.5b | 0 | 0 | 0.0 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| junk | 255 | 29 | 0.6% | 0.7% | ollama: 1 |
| dedup | 5290 | 898 | 12.4% | 12.7% | ollama: 11 |
| junk-again | 0 | 0 | 0.0% | 0.0% | n/a |
| amount | 5927 | 1135 | 14.2% | 14.2% | ollama: 7 |
| v-whole-harvest-market | 247 | 57 | 0.6% | 0.9% | ollama: 1 |
| v-corner-grocer | 249 | 65 | 0.6% | 1.0% | ollama: 1 |
| v-fresh-fields | 244 | 60 | 0.6% | 1.0% | ollama: 1 |
| v-daily-pantry | 249 | 50 | 0.6% | 0.8% | ollama: 1 |
| v-blue-fork-bistro | 257 | 48 | 0.6% | 0.8% | ollama: 1 |
| v-taco-lane | 307 | 45 | 0.7% | 0.8% | ollama: 1 |
| v-noodle-house | 0 | 0 | 0.0% | 0.0% | n/a |
| v-sunrise-diner | 0 | 0 | 0.0% | 0.0% | n/a |
| v-metro-transit | 354 | 61 | 0.8% | 0.9% | ollama: 1 |
| v-city-cab-co | 248 | 59 | 0.6% | 0.9% | ollama: 1 |
| v-rapid-rail | 421 | 83 | 1.0% | 1.2% | ollama: 1 |
| v-blue-line-scooters | 375 | 67 | 0.9% | 1.0% | ollama: 1 |
| v-northside-power | 310 | 45 | 0.7% | 0.8% | ollama: 1 |
| v-clearwater-utility | 0 | 0 | 0.0% | 0.0% | n/a |
| v-fiber-net | 419 | 83 | 1.0% | 1.1% | ollama: 1 |
| v-metro-gas | 241 | 56 | 0.6% | 0.8% | ollama: 1 |
| v-maple-court-apartments | 320 | 47 | 0.7% | 0.8% | ollama: 1 |
| v-riverside-lofts | 0 | 0 | 0.0% | 0.0% | n/a |
| v-oak-street-property | 308 | 95 | 0.8% | 1.3% | ollama: 1 |
| v-starlight-cinema | 252 | 68 | 0.6% | 1.0% | ollama: 1 |
| v-vinyl-vault | 249 | 61 | 0.6% | 0.9% | ollama: 1 |
| v-game-den | 0 | 0 | 0.0% | 0.0% | n/a |
| v-riverside-theater | 312 | 47 | 0.7% | 0.9% | ollama: 1 |
| v-greenleaf-pharmacy | 249 | 65 | 0.6% | 1.0% | ollama: 1 |
| v-summit-dental | 251 | 53 | 0.6% | 0.9% | ollama: 1 |
| v-wellness-clinic | 306 | 45 | 0.7% | 0.7% | ollama: 1 |
| v-clear-vision-optics | 376 | 67 | 0.9% | 1.1% | ollama: 1 |
| v-paper-trail-supply | 307 | 97 | 0.8% | 1.3% | ollama: 1 |
| v-desk-depot | 0 | 0 | 0.0% | 0.0% | n/a |
| v-print-hub | 241 | 62 | 0.6% | 0.9% | ollama: 1 |
| v-cable-depot | 525 | 121 | 1.3% | 1.6% | ollama: 1 |
| vendor-fix | 462 | 31 | 1.0% | 0.6% | ollama: 1 |
| cat-groceries | 440 | 79 | 1.0% | 1.1% | ollama: 1 |
| cat-dining | 384 | 61 | 0.9% | 0.9% | ollama: 1 |
| cat-transport | 875 | 222 | 2.2% | 2.7% | ollama: 1 |
| cat-utilities | 604 | 126 | 1.5% | 1.6% | ollama: 1 |
| cat-rent | 447 | 75 | 1.0% | 1.1% | ollama: 1 |
| cat-entertainment | 447 | 79 | 1.1% | 1.1% | ollama: 1 |
| cat-health | 619 | 126 | 1.5% | 1.6% | ollama: 1 |
| cat-office | 708 | 160 | 1.7% | 2.1% | ollama: 1 |
| cat-lookup | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-groceries | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-dining | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-transport | 992 | 201 | 2.4% | 2.8% | ollama: 2 |
| syn-utilities | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-rent | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-entertainment | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-health | 0 | 0 | 0.0% | 0.0% | n/a |
| syn-office | 296 | 41 | 0.7% | 0.7% | ollama: 1 |
| date | 12841 | 1419 | 28.6% | 19.4% | ollama: 17 |
| n-monthly | 417 | 75 | 1.0% | 1.1% | ollama: 1 |
| n-reimbursable | 568 | 127 | 1.4% | 1.7% | ollama: 1 |
| n-shared-with-roommate | 437 | 83 | 1.0% | 1.2% | ollama: 1 |
| n-receipt-attached | 430 | 79 | 1.0% | 1.2% | ollama: 1 |
| n-paid-by-card | 674 | 159 | 1.7% | 2.0% | ollama: 1 |
| n-auto-pay | 482 | 97 | 1.2% | 1.3% | ollama: 1 |
| n-gift | 362 | 58 | 0.8% | 0.9% | ollama: 1 |
| n-empty | 1044 | 247 | 2.6% | 3.0% | ollama: 1 |
| note | 0 | 0 | 0.0% | 0.0% | n/a |

Most request time: **date** (19.4%). Most tokens: **date** (28.6%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c, `qwen2.5-coder:1.5b` d7372fd82851
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 42023
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=4242 PRESET=medium ROWS=50 make fight`. Messy file sha256 `6342c9425895`. Team file sha256 `11468fd21b9a`, stock `13571dac3037`.
