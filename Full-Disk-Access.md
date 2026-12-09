# Full Disk Access

macOS hides some folders from apps unless you give them **Full Disk Access**: Mail, Messages, Safari, other apps' containers, Time Machine settings and more. Without it, those folders show up 🔒 locked on the Star Chart, and big space hogs can hide in them.

Space Hog only **reads file sizes**. It never reads what's inside your files (except to compare possible duplicates in Twin Planets, and never online-only cloud files), never sends your files or anything about them over the network, and only moves things to the Trash when you confirm.

## Turning it on

Space Hog checks on launch and walks you through these steps. You can also open the walkthrough any time from the **Space Hog menu → Full Disk Access Clearance…**

1. Click **Open Full Disk Access settings**. This jumps to **System Settings → Privacy & Security → Full Disk Access**. macOS may ask for your password or Touch ID.
2. Find **Space Hog** in the list and switch it on.
   - Not listed? Click **+** under the list and choose **Space Hog** from Applications, or click **Show the app in Finder** and drag it into the list.
3. Quit and reopen Space Hog. macOS offers to do this for you, or use the **Quit & Relaunch** button.

The walkthrough notices the change by itself and shows **✅ Clearance granted!**

## Troubleshooting

**It's switched on, but Space Hog still says it's missing.**
Make sure the switch is on for the copy you're running. macOS grants access to one exact copy of an app. If the walkthrough shows a "Heads up" message, you're running a copy outside Applications.

**I updated or rebuilt the app and lost access.**
That's expected: Space Hog is signed ad hoc, so macOS sees each new build as a different app. Remove the old entry with **−**, add the new one with **+**, then relaunch.

**I'd rather not grant it.**
Click **Skip for now**. Everything still works. Protected folders just appear 🔒 locked and their sizes aren't counted.
