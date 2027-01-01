# Findings

<!-- GENERATED FILE — do not edit by hand. -->
<!-- Regenerate with: uv run python -m report.insights -->

_Auto-generated from `warehouse.duckdb` on 2027-01-01 15:21 UTC, covering 23 destinations × 12 months. Numbers reflect whatever real data the warehouse currently holds (coverage varies by source — see the coverage table below)._

## Does the score match conventional wisdom?

An external check: for each destination, the model's monthly scores are compared against the *conventionally-recommended* time to visit (mainstream travel-guide consensus, encoded in `report/reference.py`) — signals the model never sees. This is a sanity check, not a target the model is tuned toward.

- **Directional agreement:** for **7/8** destinations the recommended months average a higher travel score than the rest of the year (mean margin **+3.2** points).
- **Peak month in the recommended window:** **6/8** (exact), rising to **7/8** allowing a ±1-month tolerance.

| Destination | Recommended window | Rec. avg | Off-season avg | Margin | Peak month |
|---|---|---:|---:|---:|---|
| Bangkok (BKK) | cool, dry season | 75.3 | 74.2 | +1.1 | Jan ✅ |
| Cape Town (CPT) | Southern-Hemisphere summer & autumn | 64.2 | 61.1 | +3.1 | Jan ✅ |
| Rio de Janeiro (GIG) | the dry Southern-Hemisphere winter | 65.9 | 63.4 | +2.6 | Jan ✗ |
| Tokyo (HND) | cherry-blossom spring & autumn foliage | 71.4 | 71.7 | -0.3 | Jun ≈ |
| New York (JFK) | late spring & crisp autumn | 73.5 | 65.9 | +7.6 | Sep ✅ |
| Reykjavik (KEF) | the short Icelandic summer | 68.0 | 60.9 | +7.2 | Jul ✅ |
| Lisbon (LIS) | spring & early-autumn shoulder season | 76.1 | 74.0 | +2.2 | Sep ✅ |
| Sydney (SYD) | late summer, autumn & spring | 77.2 | 74.7 | +2.5 | Feb ✅ |

Where the model diverges it's explainable rather than random: Tokyo's peak lands in June because the weather-comfort formula weights mild temperature above the rainy-season precipitation penalty, and Lisbon skews to peak summer because the model optimizes weather comfort over the crowd-avoidance that drives the shoulder-season guidance. Both are documented limitations in the README, surfaced here by the validation rather than hidden by it.

## Best month, by destination

| Destination | Top month | Score | Confidence | Leading real signal |
|---|---|---|---|---|
| Amsterdam (AMS) | Aug | 69.4 | 80% | few holiday spikes |
| Barcelona (BCN) | Aug | 67.1 | 80% | warm seas |
| Bangkok (BKK) | Jan | 79.1 | 78% | good fares |
| Paris (CDG) | Sep | 67.4 | 90% | few holiday spikes |
| Cape Town (CPT) | Jan | 74.3 | 100% | mild weather |
| Cancun (CUN) | Feb | 83.7 | 80% | good fares |
| Bali (DPS) | Jul | 70.0 | 80% | few holiday spikes |
| Dubai (DXB) | Jan | 49.1 | 68% | good fares |
| Buenos Aires (EZE) | Nov | 80.3 | 70% | good fares |
| Rome (FCO) | Sep | 74.8 | 80% | few holiday spikes |
| Rio de Janeiro (GIG) | Jan | 73.4 | 100% | good fares |
| Hong Kong (HKG) | Nov | 70.6 | 80% | good fares |
| Tokyo (HND) | Jun | 81.0 | 100% | few holiday spikes |
| Honolulu (HNL) | Sep | 81.8 | 80% | good fares |
| Istanbul (IST) | Sep | 74.0 | 80% | few holiday spikes |
| New York (JFK) | Sep | 82.3 | 100% | good fares |
| Reykjavik (KEF) | Jul | 70.4 | 100% | few holiday spikes |
| Los Angeles (LAX) | Sep | 81.6 | 80% | good fares |
| London (LHR) | Sep | 67.8 | 70% | few holiday spikes |
| Lisbon (LIS) | Sep | 83.0 | 100% | few holiday spikes |
| Marrakesh (RAK) | Apr | 70.0 | 70% | good fares |
| Singapore (SIN) | Sep | 79.3 | 80% | good fares |
| Sydney (SYD) | Feb | 84.3 | 100% | good fares |

## Signal coverage

Which signals are backed by real data vs. a neutral model default, per destination (● real · ○ default). `data_confidence` is the weight-weighted share of the score backed by real data.

| Destination | Weather | Demand | Price | Holiday | Air quality | Sea temp | Confidence |
|---|---|---|---|---|---|---|---|
| Amsterdam (AMS) | ● | ○ | ● | ● | ● | ● | 80% |
| Barcelona (BCN) | ● | ○ | ● | ● | ● | ● | 80% |
| Bangkok (BKK) | ● | ● | ● | ○ | ● | ○ | 78% |
| Paris (CDG) | ● | ● | ● | ● | ● | ○ | 90% |
| Cape Town (CPT) | ● | ● | ● | ● | ● | ● | 96% |
| Cancun (CUN) | ● | ○ | ● | ● | ● | ● | 80% |
| Bali (DPS) | ● | ○ | ● | ● | ● | ● | 80% |
| Dubai (DXB) | ● | ○ | ● | ○ | ● | ● | 68% |
| Buenos Aires (EZE) | ● | ○ | ● | ● | ● | ○ | 70% |
| Rome (FCO) | ● | ○ | ● | ● | ● | ● | 80% |
| Rio de Janeiro (GIG) | ● | ● | ● | ● | ● | ● | 98% |
| Hong Kong (HKG) | ● | ○ | ● | ● | ● | ● | 80% |
| Tokyo (HND) | ● | ● | ● | ● | ● | ● | 100% |
| Honolulu (HNL) | ● | ○ | ● | ● | ● | ● | 76% |
| Istanbul (IST) | ● | ○ | ● | ● | ● | ● | 80% |
| New York (JFK) | ● | ● | ● | ● | ● | ● | 100% |
| Reykjavik (KEF) | ● | ● | ● | ● | ● | ● | 100% |
| Los Angeles (LAX) | ● | ○ | ● | ● | ● | ● | 80% |
| London (LHR) | ● | ● | ● | ● | ● | ○ | 83% |
| Lisbon (LIS) | ● | ● | ● | ● | ● | ● | 100% |
| Marrakesh (RAK) | ● | ○ | ● | ● | ● | ○ | 68% |
| Singapore (SIN) | ● | ○ | ● | ● | ● | ● | 76% |
| Sydney (SYD) | ● | ● | ● | ● | ● | ● | 98% |

## Hemisphere sanity check

Peak months should invert across the equator — Northern-Hemisphere destinations peaking in mid-year, Southern in the local (Dec–Feb) summer half.

- **Northern**: 15/20 peak in the Apr–Sep half.
- **Southern** (CPT, GIG, SYD): 3/3 peak in the Oct–Apr (local summer) half. ✅
