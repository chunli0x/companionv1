# Walking — simulation results

The Companion walks on four legs. Before assembly, we built a physics
simulation of the walker and tuned the gait in it. Everything on this page is
simulation only.

## Task and measurement

**Task.** Walk 50 cm forward on a flat floor without falling, finishing within
15° of heading.

**Measurement.** Each gait runs the same 20 randomized trials — a fixed seed
list, with floor friction and chassis mass varied trial to trial — and we
report the mean with a 95% confidence interval. We never compare on a lucky
run.

## Result

| Gait | Success | Falls | Time to 50 cm (mean ± 95% CI) |
|---|---|---|---|
| Scripted baseline | 18/20 | 0 | 15.62 s ± 0.93 |
| Tuned gait | 18/20 | 0 | 9.62 s ± 0.64 |

The tuned gait reaches 50 cm about **6 seconds faster** than the scripted
baseline, at the same success rate, with non-overlapping confidence intervals.

## What we learned, honestly

1. First we optimized for speed only. It produced a fast gait that veered off
   heading, and success dropped to 12/20. Speed without steering is not a win.
2. The steering correction's direction had to be measured, not assumed — the
   obvious direction was the wrong one.
3. Reliability did **not** improve. The tuned gait is 18/20, same as baseline;
   the two failures are both heading failures. Faster, not straighter.

## Caveats

- **Simulation only.** Nothing here is a sim-to-real claim.
- Mass, leg length, servo, and floor parameters come from the frame spec, not
  measured off the real robot.
- Steering uses ground-truth heading from the sim. The real robot has an
  inertial sensor with drift, so the deployed controller must use that noisy
  estimate instead.

## Next

Measure the real robot, re-fit the sim, close the sim-to-real gap.
