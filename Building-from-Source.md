# Building from source

You need [Flutter](https://docs.flutter.dev/get-started/install)
(stable channel) and [just](https://github.com/casey/just). Linux builds
also need `clang cmake ninja-build pkg-config libgtk-3-dev
libsecret-1-dev`.

```sh
git clone https://github.com/drlholloway/geas
cd geas
just get          # dependencies for the whole workspace
just analyze      # static analysis
just test         # core, CLI and app tests
just cli          # the CLI, as build/geas
just run-macos    # or run-android, run-linux
just icons        # redraw the icon and regenerate the platform icon sets
just screenshots  # redraw the wiki screenshots, from sample data
```

## Layout

- `packages/geas_core`: pure Dart: the task and list models, the file
  format, the merge, the GitHub sync client and the local store. Shared by
  the app and the CLI, and where most tests live.
- `apps/geas_cli`: the `geas` command-line tool.
- `apps/geas`: the Flutter app (Riverpod, go_router).
- `packaging/`: the icon script and the Linux AppImage files.

Tests never touch GitHub: they use an in-memory fake of the GitHub client.

## Releases

Tagging `vX.Y.Z` (matching `apps/geas/pubspec.yaml`) runs
`.github/workflows/release.yml`, which builds the Android APK, the macOS
zip, the Linux AppImage and tarball, and the CLI binaries, and publishes a
GitHub Release with that version's section of `CHANGELOG.md`.

`TODO.md` in the repo has the design decisions, the sync design and the
plan.
