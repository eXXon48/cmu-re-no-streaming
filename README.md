# No streaming

`cmu-re-no-streaming` · Revised Store package · Mazda CMU150, firmware 74.00.324A

Meta package: turns off Pandora, Stitcher, Aha and SiriusXM.

## Why

One install for every streaming service that is dead or region-locked: Pandora, Stitcher, Aha and SiriusXM.

## What it pulls

- `cmu-re-no-pandora`
- `cmu-re-no-stitcher`
- `cmu-re-no-aha`
- `cmu-re-no-siriusxm`

It has no files of its own. Uninstall it and the Store offers to remove the packages it pulled.

## Install and uninstall

Install from the Revised Store app on the unit, then restart. Uninstall the same way: after the restart the unit behaves as stock again.

Safety: every change is recorded in the Store's vanilla index, so the boot-loop tripwire reverts it on its own if the unit fails to boot several times in a row. No package edits the boot script above the tripwire line.

## Requires

- `cmu-re-store (>= 0.13.4)`
- `cmu-re-no-pandora (>= 0.6.0)`
- `cmu-re-no-stitcher (>= 0.6.0)`
- `cmu-re-no-aha (>= 0.6.0)`
- `cmu-re-no-siriusxm (>= 0.6.0)`

## Part of

- `cmu-re-speedup-boot-max`

## Develop

```sh
sh test/run.sh                                  # manifest and payload checks
sh tools/mkpkg.sh <version> <rvp-pack> out.rvp   # build the .rvp
```

Releases: a `dev/vN` tag on `develop` gives a dev prerelease, a `vN` tag on `main` a release; CI packs the `.rvp` and attaches it to the GitHub release.
