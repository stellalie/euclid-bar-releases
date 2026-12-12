# How Euclid's speed numbers are measured

The numbers on [lgtm.ninja/euclid](https://lgtm.ninja/euclid/) come from a release build
on a GitHub Actions macOS runner (macOS 15.8.3, Apple M1, virtual), run on 12 December 2026 against v1.7.0.

| Number | What it is |
| --- | --- |
| **1.5 ms** | Worst case of 8 queries (`g`, `gi`, `git`, `reb`, `pull req`, `zzz`, `kctl`, `example7`) over 5,000 clipboard entries plus 5,000 browser-history pages, searched and merged the way the panel does it. |
| **30 ms** | Median time to show the panel, from the app's own `show:` timing, over 5 opens after the first (21-33 ms). The very first open after launch took 141 ms. |
| **60 MB, 0% CPU** | Resident memory and CPU from `ps`, about 30 seconds after launch with an empty config. |

A real Mac is usually faster than a shared CI runner. The app shows the timing of every search in
the panel footer (`[appearance] show_speed = true`), so you can check it on your own data.
