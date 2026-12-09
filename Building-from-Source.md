# Building from Source

You need macOS 14+ and the Xcode Command Line Tools (`xcode-select --install`). Full Xcode isn't required.

```bash
git clone https://github.com/infestacool/Space-Hog.git
cd Space-Hog
scripts/build-app.sh            # dist/Space Hog.app (universal) + .zip + .dmg
scripts/build-app.sh --install  # ...and copy it to /Applications
```

The script builds arm64 and x86_64 release binaries with SwiftPM, merges them with `lipo`, renders the icon from the app's own code, and signs the bundle. It uses the first **Developer ID Application** identity in your keychain (with the hardened runtime) or falls back to ad-hoc signing. Set `SIGN_IDENTITY=-` to force ad hoc.

### Notarizing (maintainers)

Save notary credentials once (you'll need an app-specific password from account.apple.com):

```bash
xcrun notarytool store-credentials space-hog --apple-id <apple-id> --team-id <team-id>
```

Then `scripts/build-app.sh --notarize` notarizes and staples both the app and the DMG. Set `NOTARY_PROFILE` to use a different profile name.

## Project layout

```
Sources/SpaceHog/     SwiftUI app
  Scanner.swift       fts(3)-based scanner: sizes, big files, duplicate candidates
  Suspects.swift      the Menaces rules
  Twins.swift         duplicate finder (lockstep compare, fingerprint cache, APFS clone check)
  Trash.swift         safety checks + move to Trash, Full Disk Access check
  Treemap.swift       squarified treemap
  Strings.swift       every user-facing word
  Theme.swift         colors, fonts, shapes, buttons, background
Support/Info.plist    app bundle metadata
scripts/build-app.sh  build + icon + sign + zip
```

## Developer hooks

```bash
BIN="$(swift build -c release --show-bin-path)/SpaceHog"
SPACE_HOG_HOME=/tmp/fakehome $BIN --selftest /tmp/fakehome            # headless engine check
SPACE_HOG_HOME=/tmp/fakehome $BIN --snapshot-dir /tmp/shots --scan "~" --onboarding --eat --demo-disk 612,1000   # screenshot every screen
$BIN --render-icon icon.png                                             # render the app icon
```

When `SPACE_HOG_HOME` is set, Space Hog treats that folder as home and zapped items go to `<fake home>/.Trash`, never your real Trash. Screenshot runs don't save any settings.
