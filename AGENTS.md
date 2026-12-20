# AGENTS.md: Bluetooth Phone Recorder

## What this project is

A Linux app in C (GTK 4 / libadwaita, PipeWire) that records phone calls over Bluetooth for
podcasts. The computer acts as a hands-free car kit (HFP) through its own Bluetooth stack
(BTstack, in `third_party/btstack`); it does not use BlueZ or bluetoothd. The caller, every
microphone and the mix are recorded on separate, sample-aligned tracks and are also offered to OBS
as PipeWire sources. The repo is public on GitHub.

Docs: `README.md`, `BUILD.md` (full build, test, release and cleaning steps), `docs/` (user and
OBS guides in English and in Norwegian Bokmål under `docs/nb/`, with PDF and HTML exports),
`ACCESSIBILITY.md`, `NOTICE`.

## Build and test

```sh
git submodule update --init --recursive   # BTstack, pinned to a release
meson setup build
ninja -C build
meson test -C build --print-errorlogs      # needs no adapter, phone or sound card
```

- `libsoup3` and `json-glib` are optional: `-Dobs_websocket=disabled` builds without OBS remote
  control.
- Full clean: `rm -rf build build-release build-appimage dist` (recommended before a build someone
  will run).
- Release: `scripts/release.sh` cleans `build-release/` and old archives for the version, builds
  with `--buildtype=release -Dstrip=true`, runs the tests, refuses unstripped binaries
  (`scripts/check-stripped.sh`), checks the version and writes
  `dist/bt-phone-recorder-<version>-linux-<arch>.tar.xz`.
- AppImage: `scripts/build-appimage.sh` (see BUILD.md section 8).

## Conventions

- **Never edit BTstack in `third_party/btstack`.** Fixes go into `patches/`; the build applies them
  to copies in the build folder and stops if a patch no longer applies.
- **The "In call" switch only decides what the caller hears.** It never removes an input from OBS,
  the recording or the monitor (the tests check this).
- **OBS source names stay in English** in every language, so OBS scenes keep working.
- **Firmware is never shipped:** it is read from the system's `/lib/firmware` at run time.
- **Two languages:** English and Norwegian Bokmål (`po/`). Keep the Norwegian guides in
  `docs/nb/` in step with the English ones, and regenerate the PDF/HTML exports when a guide
  changes (`scripts/make-doc-exports.sh`).
- **Accessibility:** screen reader labels, full keyboard control and the text size setting must
  keep working; `ACCESSIBILITY.md` must stay truthful.
- **Licence:** own code is BSD 3-Clause; BTstack makes the program as a whole non-commercial (see
  `NOTICE`).

## Shared rules (all of the owner's projects)

- **Git:** commit after each logical step and push straight after every commit.
- **No long dashes,** in any language: no em dash (U+2014), en dash (U+2013), figure dash (U+2012) or horizontal bar (U+2015). This covers code comments, commit messages, docs, game and UI text, letters and chat. Use a comma, colon, full stop or brackets instead, an ordinary hyphen (-) in compound words, and "to" / «til» or a hyphen in ranges (1990-1995). Only text that must match a real source exactly (real program output, a quoted title) keeps its dashes.
- **Words:** never use the Norwegian word «ærlig» in anything written in the owner's name.
- **Privacy:** never put the owner's name or e-mail address in a User-Agent or any request to an outside service; use a generic User-Agent. Secrets and test-account files are never printed, copied or committed.
- **Texts for the owner or sent in the owner's name:** everything in writing. No phone numbers or "call me" in letters, and never ask for a written reply (the recipients have no other way to reach the owner, so it is not mentioned at all). Only when a contact form demands a phone number, say that all contact is by e-mail only.
- **Writing for the owner:** short sentences, bullet lists, bold lead-ins.
- **Clean builds:** clean the build tree (old outputs and intermediate folders for that target) before every build that someone will run or test, and check that what you hand over is fresh, the expected version and the right variant. Never remove anything the build does not recreate (keystores, downloaded SDKs, third_party/).
- **Databases:** never write directly to a live database and never point a test suite at one. Live changes go only through owner-approved migrations and the project's scripts. One connection per script, no tight query loops.

## Shared rules for projects that ship builds

- **Stripped releases:** every release build is stripped: every ELF, .exe, .dll and .so shipped (bundled libraries and the APK's lib/*/*.so included), enforced by a check in the release script that stops the release.
- **Android signing keys** live in the project under android/ (release *.jks with keystore.properties, and debug.keystore). Debug builds are signed with android/debug.keystore, never the shared ~/.android/debug.keystore. Keys are git-ignored and never committed.
