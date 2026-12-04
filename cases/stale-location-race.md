# "No GPS signal" next to the blue dot

**Area:** iOS · Swift · SwiftUI
**Question it answers:** how do you fix a bug you can't reproduce on demand?

## What happened

On the Map's first view, the card sometimes said « Aucun signal GPS : dernière position connue » while the blue dot showed a live position. On the Simulator it happened 3 times in a row, then not at all.

## Confirm the cause before fixing

The first guess (a race between two loads) was plausible but unproven, so it wasn't fixed yet. Temporary timestamped logs on 4 launches showed the sequence:

```
.621 load#568 start isFallback=true      the Map opens before the GPS fix
.853 fix arrived                          ~0.2 s later
.863 load#836 start isFallback=false     a second load, for the live position
.080 load#836 done  centerIsFallback=false
.081 load#568 done  centerIsFallback=true   ← the older answer lands last and wins
```

Whichever answer came back last won. In 2 of the 4 runs, the fallback answer came back last, and those were exactly the runs with the wrong card. It was worse than a wrong label: the late answer also replaced the spots, so the map could show spots near an old position.

## The fix

Number the loads; only the latest may show its answer.

```swift
/// Several loads of the same thing can be in flight; only the one started last may show its answer.
struct LatestLoad {
    private(set) var current = 0

    mutating func start() -> Int {
        current += 1
        return current
    }

    func isLatest(_ load: Int) -> Bool { load == current }
}
```

```swift
let load = spotsLoads.start()
let loaded = try await RegsAdvisorService.spots(lat: center.latitude, lon: center.longitude,
                                                species: species, access: access)
// A newer load started meanwhile (the live fix arrived, the species changed): its answer wins.
guard spotsLoads.isLatest(load) else { return }
spots = loaded
```

About 25 lines. It also covers a quick double change of species or bank/boat mode, which had the same race.

## Proving it

A race that shows up "sometimes" can't be proven fixed by trying a few times. So the check made it happen **every time**: a temporary 1-second delay on the fallback answer only. Before the fix, that would always show the wrong card. After it, the card was right in 3 of 3 runs. The delay was then removed, and the small helper has a unit test.

## Other options, and why not

- **Cancelling the older task:** SwiftUI's `.task` would do it for one trigger, but loads here start from several places (first view, live fix, species, mode). A counter covers them all and is trivial to test.
- **Waiting for the GPS fix before the first load:** a slower first view for everyone, and no answer at all when there's no signal on a lake.

## What it shows

Measure first, change one thing, then prove the fix under the worst case on purpose.
