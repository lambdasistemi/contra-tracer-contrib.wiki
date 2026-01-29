## Wednesday 29th

### Initial release (PV)

- Created `contra-tracer-contrib` library with core modules:
  - `Data.Tracer.Intercept` - selective forwarding via partial mapping
  - `Data.Tracer.LogFile` - file and stdout logging with buffering
  - `Data.Tracer.Timestamp` - timestamped event wrapper
  - `Data.Tracer.Throttle` - frequency-based event throttling
- Merged PR [Add composition tests and Hackage compatibility fixes #1][1]
  - Added composition tests for tracer utilities
  - Fixed Hackage compatibility with `cabal check`

### CHaP compatibility (PV)

Issue: [#2][i2]

- Merged PR [fix: use Tracer constructor for CHaP compatibility #3][3]
  - Added CPP-based compatibility layer for both Hackage and CHaP contra-tracer versions
  - Added `iohk` cabal flag for CHaP builds
  - Dual Nix devshells for testing both APIs
  - CI tests both Hackage and IOHK/CHaP builds

### Timestamp module refactoring (PV)

Issue: [#4][i4]

- Merged PR [refactor: unify Timestamp and Timestamps modules #5][5]
  - Renamed `Timestamp` type to `Timestamped` (more descriptive)
  - Merged `Data.Tracer.Timestamps` into `Data.Tracer.Timestamp`
  - New generic `timestampTracer` function works with any event type
  - Simplified API that composes naturally with `throttleByFrequency`

### Hackage readiness tracking (PV)

- Opened issues to track Hackage-level quality requirements:
  - [#6][i6] - `cabal check` must pass
  - [#7][i7] - Complete Haddock documentation
  - [#8][i8] - Complete package metadata
  - [#9][i9] - Version bounds on all dependencies

[1]: https://github.com/paolino/contra-tracer-contrib/pull/1
[3]: https://github.com/paolino/contra-tracer-contrib/pull/3
[5]: https://github.com/paolino/contra-tracer-contrib/pull/5
[i2]: https://github.com/paolino/contra-tracer-contrib/issues/2
[i4]: https://github.com/paolino/contra-tracer-contrib/issues/4
[i6]: https://github.com/paolino/contra-tracer-contrib/issues/6
[i7]: https://github.com/paolino/contra-tracer-contrib/issues/7
[i8]: https://github.com/paolino/contra-tracer-contrib/issues/8
[i9]: https://github.com/paolino/contra-tracer-contrib/issues/9
