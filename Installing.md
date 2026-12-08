# Installing

## Download and first launch

1. Download **Space-Hog-x.y.z.dmg** from the [latest release](https://github.com/infestacool/Space-Hog/releases/latest). It's a universal app for Apple Silicon and Intel Macs running macOS 14 or later.
2. Open the DMG and drag **Space Hog** onto the **Applications** shortcut.
3. Open Space Hog from Applications. It's signed with a Developer ID and notarized by Apple, so macOS only asks once whether you want to open an app downloaded from the internet. Click **Open**.

   Prefer a zip? **Space-Hog-x.y.z.zip** on the same release page holds the same notarized app.
4. Follow the in-app walkthrough to turn on **[[Full Disk Access]]**.

## Upgrading from Disk Goblin

Space Hog 2.0 is the new name for Disk Goblin 1.0. macOS treats it as a different app, so:

- Install Space Hog as above, then drag the old **Disk Goblin** app to the Trash.
- Your **off-limits (excluded) folders** and **appearance** setting are copied over automatically the first time Space Hog opens.
- Turn on Full Disk Access for **Space Hog**. You can remove the old Disk Goblin entry from that list with the **−** button.

## Updating

Download the new DMG and drag the app onto Applications again, choosing **Replace**. If macOS asks, turn Full Disk Access on again for the new copy.

## Uninstalling

1. Drag **Space Hog** from Applications to the Trash.
2. Optional: remove its settings file at `~/Library/Preferences/io.github.infestacool.SpaceHog.plist`.
3. Optional: remove Space Hog from **System Settings → Privacy & Security → Full Disk Access**.
