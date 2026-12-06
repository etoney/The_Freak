# The Freak

Dynamic EQ by Castle Danger Music Company — six bands (bell / low shelf / high shelf), each with a static gain plus a
depth that cuts or lifts when its range strays from its own recent average. Part of the Mix System: The Master
prescribes and sets it over Castle Danger Link.

- JUCE 8.0.15, VST3 / AU, universal macOS (arm64 + x86_64, macOS 11+) and Windows
- `controls.txt` — every control explained; `readme.txt` — installing by hand
- CI builds on every push to `main`; release zips land on the `downloads-macos` / `downloads-windows` branches
- Local headless checks: `cmake -B build -DFREAK_TESTS_ONLY=ON && cmake --build build --target TheFreakSnapshot && ./build/TheFreakSnapshot_artefacts/Release/TheFreakSnapshot snaps`

## Update checker

When the plugin window opens, the plugin checks <https://castledangermusic.com/wp-content/uploads/cdm/plugin-versions.json> on a background thread (at most once a day, shared by every Castle Danger plugin on the computer). If that file lists a newer version for this plugin, a small **UPDATE** lamp appears on the Castle Danger plate; clicking it opens the download page on castledangermusic.com. The plugin never downloads or installs anything, and stays silent when offline. The code is `Source/CDUpdate.h`, identical in every Castle Danger plugin.

**Releasing:** after a new build is downloadable on the site, raise this plugin's `version` in `wp-content/uploads/cdm/plugin-versions.json` on the site (CD Connect `write_file`). Don't raise it before the download is live, or users will be sent to the old build.

To turn the check off on a machine, create an empty file named `no-update-check` in `~/Library/Application Support/Castle Danger/` (macOS) or `%APPDATA%\Castle Danger\` (Windows).
