# D14 — Fill-cap truncation in the Hyperliquid collector

**Status:** defect recorded, method decision pending
**Recorded:** 2026-12-12
**Scope:** YAAF records built from Hyperliquid fills (`observatory.db`, table `fills`). The sealed GMX v2 set (Arbitrum, separate collector) is not affected.

## What the record claims vs. what it holds

The scorer reads every stored fill of an address, with no time window
(`emit_yaaf_final.py`, `get_fills_from_db` → `fills_to_trades` → `yelden_score`).
The record therefore presents its input as the agent's trading history.

For high-frequency agents, the stored fills are not that history. They are a
daily sample capped at 2,000 fills.

## Cause

`feed_yaaf_hl_fast.py`, line 36:

```python
fills_raw = _post_with_retry({"type": "userFills", "user": address}) or []
```

Hyperliquid's `userFills` returns at most the 2,000 most recent fills and takes
no pagination parameter. The full refresh (`refresh_all.sh`, daily at 03:00)
fetches each address once. An agent that makes more than 2,000 fills between two
fetches loses everything beyond the cap, permanently.

## Evidence

Example address `0xc57c395e36d14ae6012e027b297407f7ab1167c7` (market_maker), fills stored per day:

| day | fills |
|---|---|
| 2026-12-05 | 3,992 (two fetches) |
| 2026-12-06 | 0 (no fetch landed) |
| 2026-12-07 | 1,996 |
| 2026-12-08 | 1,998 |
| 2026-12-09 | 1,997 |
| 2026-12-10 | 1,978 |
| 2026-12-11 | 1,996 |
| 2026-12-12 | 1,985 (latest fill 03:06 UTC, minutes after the 03:00 refresh) |

No duplicates: the table's primary key `(address, t, market, side, price, size)`
holds, and all 47,787 rows of this address are distinct. The uniformity is the cap,
not repetition.

## Affected population

Detection rule: an address with at least one day of ≥ 1,900 stored fills between
2026-12-07 and 2026-12-11 (5 days). The rule is approximate; an address just under
the threshold on every day is not counted.

| profile | addresses at the cap |
|---|---|
| directional (YAAF-scored) | 31 |
| hedger | 17 |
| market_maker | 13 |
| unknown / none | 2 |
| **total** | **63** of 428 addresses with December fills |

Bands of the 31 directional records at the time of recording: 1 PROMISING
(SISTEMA 335.4), 30 EXPERIMENTAL. None VERIFIED, none eligible.
No published VERIFIED or eligibility claim rests on a truncated record.

## Why the history cannot be repaired

`userFillsByTime` paginates by time, but only the 10,000 most recent fills of an
address are available. For an agent above 2,000 fills/day that is a few days.
Fills already lost are unrecoverable. Only collection from now on can be complete,
and only if fetches are frequent enough to stay inside the 10,000-fill window.

## Effect on the score (not yet measured)

Truncation removes fills between fetches. `fills_to_trades` pairs opens and closes;
missing segments produce orphaned or mis-paired trades. The direction and size of
the bias on S_RAW, CF (`√(trades/250)`) and SISTEMA are not measured here.

## Options (decision pending, recorded separately)

1. **Flag**: mark records whose input hit the cap as `truncated` in the served record.
2. **Exclude**: withhold YAAF scoring for capped addresses until collection is complete.
3. **Collect completely**: paginated `userFillsByTime`, at a frequency that keeps each
   address inside the 10,000-fill window. This raises stored volume.

Options 1 and 3 are compatible. Any choice that changes scores requires a re-score
and its own record.

## Reproduction

```sql
WITH d AS (SELECT address, substr(t,1,10) dia, COUNT(*) n
           FROM fills WHERE t >= '2026-12-07' AND t < '2026-12-12'
           GROUP BY address, dia)
SELECT address, COUNT(*) AS days_at_cap FROM d WHERE n >= 1900 GROUP BY address;
```
