# FAQ

**I zapped a lot but my free space barely changed.**
Zapped items are in the Trash until you empty it. Also, APFS can share storage between copies ("clones") and keep old data in local Time Machine snapshots, so freeing a file may release less than its size right away.

**Why do Space Hog's sizes differ from Finder's?**
Space Hog counts real on-disk usage in base-10 units (1 GB = 1,000,000,000 bytes), like Finder, and counts hard-linked files once. Finder's "Get Info" sometimes shows logical size instead, which can differ for sparse or compressed files.

**Some folders show 🔒 locked.**
macOS is hiding them. Turn on [[Full Disk Access]].

**Is it safe to zap everything marked HARMLESS?**
Those items rebuild themselves, so yes in general. Apps may be slower the first time while they rebuild caches. Check DANGER! items carefully: they can be irreplaceable.

**macOS says the app is damaged or can't be opened.**
It's not notarized. Right-click the app → **Open**, or use **System Settings → Privacy & Security → Open Anyway**. See [[Installing]].

**Does it scan external drives?**
Yes. Click **🔭 Pick…** and choose the drive (under `/Volumes`). A scan stays on the drive you pick and doesn't wander onto other disks.

**What happened to Disk Goblin?**
It became Space Hog in 2.0. Same engine, new look and name. See [Upgrading from Disk Goblin](Installing#upgrading-from-disk-goblin).

**Where are its settings stored?**
`~/Library/Preferences/io.github.infestacool.SpaceHog.plist` (appearance and off-limits folders).
