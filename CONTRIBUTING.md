# Contributing

ScreenAtlas is a small, experimental tool kept by one person. Issues and pull requests are
welcome, and replies are best-effort.

## Reporting a problem

Most problems are navigation the scan didn't follow, or a route that taps the wrong thing.
The [bug form](https://github.com/rio-sanjuan/screen-atlas/issues/new?template=bug.yml) asks
for:

- what `screenatlas scan` printed for the screens involved;
- the smallest piece of SwiftUI that shows the pattern;
- your Xcode, macOS and simulator iOS versions.

Please don't post a private app's code or screenshots. A made-up snippet with the same
navigation is enough, and easier to turn into a test.

## Changing the code

```bash
swift build
swift test
swift run screenatlas scan examples/Trailhead/atlas.json
```

- The demo app in `examples/Trailhead` is a test fixture: a change to the scanner that would
  redraw its map shows up as a failing test in `DemoTests.swift`. If the change is meant to
  redraw it, update the test in the same pull request and say why.
- A navigation pattern the scan should follow is best added as a case in
  `ScannerTests.swift`, or to the demo app if it belongs in the picture.
- If a change alters what the demo draws, refresh the pictures in `docs/` from a fresh run
  of the demo.
- Keep to what the README promises: no changes needed in the app being mapped, and nothing
  sent over the network.

## Versions

Releases are tagged `MAJOR.MINOR.PATCH`, with no `v`. While it is at 0.x, a minor version
may change the config format.
