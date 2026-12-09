# Safety

Space Hog is built so it can't hurt your Mac by accident.

- **Nothing is permanently deleted.** Zapping moves things to the macOS Trash, and Finder's **Put Back** works. The space is only freed when you empty the Trash yourself.
- **Every zap asks for confirmation** and shows the size, the path, and a verdict on what the item probably is.
- **It only reads file sizes.** No uploads and no analytics. The only network request is the update check at launch, which asks GitHub for the latest version number and can be turned off in **Settings**.
- **It never runs commands.** Suggested cleanup commands are shown for you to copy and run yourself.

## What it refuses to zap

- Your home folder and the folder you scanned
- Top-level folders: Desktop, Documents, Downloads, Library, Movies, Music, Pictures, Public, Applications
- Key Library folders: Caches (zap the app folders inside it instead), Application Support, Containers, Group Containers, iCloud Drive and CloudStorage
- Keychains, `~/.ssh` and `~/.gnupg`
- Anything inside an app or photo-library bundle (removing parts can break it)
- Anything outside the folder you scanned, anything already in the Trash, and symlinked paths
- Anything too close to the top of your disk
- The last remaining copy in a Twin Planets group
