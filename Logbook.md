# Logbook

Development log for contra-tracer-contrib.

---

## 2026-01-29

### Session: Initial release and CHaP compatibility

- Created library with core modules:
  - `Data.Tracer.Intercept` - selective forwarding via partial mapping
  - `Data.Tracer.LogFile` - file and stdout logging with buffering
  - `Data.Tracer.Timestamp` - timestamped event wrapper
  - `Data.Tracer.Throttle` - frequency-based event throttling
- Added compatibility for both Hackage and CHaP contra-tracer versions
- Published to Hackage
- Set up CI with dual testing (Hackage + CHaP)

### Refactoring: Unified Timestamp modules

- Renamed `Timestamp` type to `Timestamped` (more descriptive)
- Merged `Data.Tracer.Timestamps` into `Data.Tracer.Timestamp`
- New generic `timestampTracer` function works with any event type
