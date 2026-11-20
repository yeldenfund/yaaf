# D13 — the stability factor's dispersion term activates, and dominates

Found 2026-11-20 while reading the state of two agents that had entered the
VERIFIED band on 2026-10-27. One of them had left it. The arithmetic behind
that demotion contradicts what D8 recorded about the stability factor.

## What was measured

One address, `0x7d0c59691fec7f3fea385cdc3126c37a41d91b28`, read from
`yaaf_state` at 2026-11-20 03:08:05 UTC, one hundred minutes after the round
that produced it.

| | |
|---|---|
| `ema` | 409.14 |
| `total_trades` | 6669 |
| `round_history` | 8 readings, the window full |
| `sistema` served | 164.14 |

The eight readings, in order:

```
66.68974716402556
65.97411745456230
62.62392317078434
48.88436229765546
46.90802020062284
47.31286675672504
44.94580299866826
17.49896060367409
```

Eleven days earlier, on 2026-10-27, the same address was in VERIFIED at
`sistema` 403.76, with 3 readings, `ema` 434.57 and SF 0.9291. Over those
eleven days the moving average moved 434.57 to 409.14, a fall of 5.8 per cent.
The published score moved 403.76 to 164.14, a fall of 59.3 per cent. The whole
of the difference is the stability factor.

## The arithmetic

```
CF   = min( sqrt(6669 / 250) , 1 )            = 1.000000      saturated
s̄    = 50.104725                               mean of the 8 readings
σ    = 14.970320                               population sd, divided by n
level term      = min( 50.104725 / 45 , 1 )   = 1.000000      saturated
dispersion term = 1 − 14.970320 / 25          = 0.401187
SF   = 1.000000 × 0.401187                    = 0.401187
SISTEMA = 409.14 × 1.000000 × 0.401187        = 164.1417
```

Served: 164.14. The remaining 0.0017 is the rounding of the stored `ema`.

The denominator of the standard deviation is part of the specification whether
or not the specification says so, because the two choices do not agree. With
the sample standard deviation, dividing by n−1, σ is 16.003946, SF is 0.359842
and SISTEMA is 147.23, which is not the number served. The scorer divides by n,
and a reproduction that divides by n−1 will fail by 17 points on this agent.
Recorded here because it is needed to reproduce and was nowhere written down.

## What this falsifies in D8

D8 was recorded as `deferred, with reason`, and it said:

> Its dispersion term never activates, so it reduces to a second level gate on
> a quantity the moving average already carries.

with the evidence line `dispersion reference never reached`.

On this agent the dispersion reference was reached and passed: σ = 14.97
against a reference of 25. The term did not merely activate, it was the whole
of the factor — the level term is saturated at 1, so SF here is the dispersion
term and nothing else. That is the opposite of a second level gate.

What survives from D8: the level term does saturate, and when it does, the
level criticism applies to that term. What does not survive is the claim that
the dispersion term never activates, and the conclusion drawn from it that SF
reduces to a level gate. D8 also recorded ρ(mean score, factor) = +0.9976;
that correlation was measured over a population in which dispersion was
inactive, and it describes a regime this agent has left.

D8 is not withdrawn. It is narrowed by measurement, and the narrowing is dated
here rather than edited into it, because the history of the corrections is part
of the evidence.

## A design question, recorded separately from the fact above

The dispersion term cannot distinguish a trend from noise.

Drop the final reading of 17.50 and the seven that remain are a near-monotone
decline, 66.69 to 44.95. Their mean is 54.7627 and their σ is 9.0859, giving a
dispersion term of 0.636565. Measured against the full window's 0.401187, that
means **61 per cent of the penalty comes from the ordered decline and 39 per
cent from the final collapse.**

So an agent whose score falls steadily — arguably the most informative shape a
record can have — is penalised by a factor named for stability, and penalised
mostly for the falling rather than for the scatter.

Whether that is wanted is a specification question and is left open here. An
accountability layer may well want a deteriorating agent to lose its band. The
observation is that it is currently happening through a term that is not named
for it and was not designed for it, and that a reader of the specification
would not predict it. Nothing in the specification says SF should be blind to
trend, and nothing says it should be sensitive to it.

This paragraph is a question. The section above it is a measurement. They are
kept apart because collapsing them would let a design preference travel under
the authority of an arithmetic check.

## What this does not establish

One agent. The dispersion reference being reachable is an existence claim and
one case settles it; how often it is reached, and how SF is distributed across
the served population, is not settled and is not guessed at here. That
measurement — the distribution of the level term, the dispersion term and
their product over every current record — is the next step and has not been
run.

It also does not establish that this agent's demotion is wrong. Its readings
did fall, from the high sixties to the mid forties and then to 17.5. A score
that dropped would be defensible. What is recorded is which term did the
dropping, and that it was not the term the documentation predicted.

## What is not changed

The scorer, the weights, the window and the thresholds are untouched. The
arithmetic was correct throughout; what was wrong was the recorded description
of how it behaves. No stored value is rewritten, and no band is reassigned.

## Reproduction

```python
import math
h = [66.68974716402556, 65.97411745456230, 62.62392317078434, 48.88436229765546,
     46.90802020062284, 47.31286675672504, 44.94580299866826, 17.49896060367409]
ema, trades = 409.14, 6669
mu = sum(h) / len(h)
sd = math.sqrt(sum((x - mu) ** 2 for x in h) / len(h))      # divided by n
cf = min(math.sqrt(trades / 250.0), 1.0)
sf = min(mu / 45.0, 1.0) * max(0.0, 1.0 - sd / 25.0)
print(ema * cf * sf)                                        # 164.1417...
```

The eight readings are the `round_history` of that address in `yaaf_state`.
They are per-agent data and are published here because the agent's address and
its served score are already public through the API, so the window adds no
identification that a direct lookup does not already give.
