# Logbook — March 2026

## Saturday 7th

### Clock source parameterization (PV)

- Merged [parameterize Timestamped on clock source #11][11]
- Closed [#10][i10]

## Sunday 8th

### Timing GADT (PV)

- Merged [add Timing GADT singleton for clock source selection #12][12] — measureDuration with Monotonic/WallClock

## Tuesday 10th

### Org migration (PV)

- Merged [switch CI to NixOS runners with cachix-action #14][14]
- Closed [#13][i13]

## Friday 13th

### New combinators (PV)

- Merged [add foldTracer combinator #16][16] — streaming accumulation via foldl library
- Merged [add shareTracer combinator #17][17] — shared mutable cell via IORef
- Closed [#15][i15]

## Wednesday 19th

### Prometheus support (PV)

- Merged [feat: add Foldl.Extra and Prometheus text format modules #20][20]

[11]: https://github.com/lambdasistemi/contra-tracer-contrib/pull/11
[12]: https://github.com/lambdasistemi/contra-tracer-contrib/pull/12
[14]: https://github.com/lambdasistemi/contra-tracer-contrib/pull/14
[16]: https://github.com/lambdasistemi/contra-tracer-contrib/pull/16
[17]: https://github.com/lambdasistemi/contra-tracer-contrib/pull/17
[20]: https://github.com/lambdasistemi/contra-tracer-contrib/pull/20
[i10]: https://github.com/lambdasistemi/contra-tracer-contrib/issues/10
[i13]: https://github.com/lambdasistemi/contra-tracer-contrib/issues/13
[i15]: https://github.com/lambdasistemi/contra-tracer-contrib/issues/15
