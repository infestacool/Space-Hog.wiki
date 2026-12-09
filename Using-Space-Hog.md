# Using Space Hog

Click **📡 Scan!** to chart your home folder, or **🔭 Pick…** to choose any folder. The chips next to them (`~ home`, `~/Library`, `~/Downloads`, `/Applications`) are shortcuts.

The **Hog-O-Meter** at the top shows how full your whole disk is, and **Zapped** in the corner keeps a running total of what you've sent to the Trash this session.

## ✦ Star Chart

![Star Chart](images/star-chart.png)

A treemap: every block is a folder or file, sized by how much space it takes.

- **Click a folder** to fly into it. Use the breadcrumbs above the chart to go back out.
- **Click a file** to inspect it in the side panel, then **🔭 Find it** (show in Finder) or **⚡ Zap it**.
- **Right-click** anything to inspect it, show it in Finder, make it off-limits, or zap it.
- **Striped blocks** are "space dust": lots of small files lumped together.

## ⚛ Cargo Hold

![Cargo Hold](images/cargo-hold.png)

The 100 biggest single files in the folder you scanned, biggest first.

## ☢ Menaces

![Menaces](images/menaces.png)

Known space hogs, each with a safety rating:

| Rating | Meaning | Examples |
|---|---|---|
| 🟢 **HARMLESS** | Rebuilds itself when needed | App caches, Xcode DerivedData, node_modules, Homebrew downloads |
| 🟡 **CAUTION** | Probably fine, but take a look | iOS simulators, Docker's disk, old Downloads, ML models |
| 🔴 **DANGER!** | Could matter, look closely | Movies, iPhone backups, Xcode Archives, untouched relics |

Click **▸ Show** to see what's inside each one. Where there's a tidier way to clean something up (like `brew cleanup` or `docker system prune`), Space Hog shows the Terminal command with a **copy** button. It never runs commands for you.

## ◐◑ Twin Planets

![Twin Planets](images/twin-planets.png)

Click **Search for twin planets** to find identical files over 20 MB, compared by their actual contents. Space Hog won't let you zap the last copy of a file.

- **It's gentle on your Mac.** It reads candidate files side by side in small chunks, drops a file the moment it differs from the others, skips the system file cache, and runs at low priority. Click **Abort search** to stop at any time.
- **Searching again is fast.** Fingerprints are remembered in `~/Library/Caches/io.github.infestacool.SpaceHog/`, so the next search only reads files that are new or have changed. Deleting that folder is safe.
- **Clones count once.** APFS clones (copies that share the same storage) aren't read twice or counted as wasted space. The group header notes them, since zapping a clone frees nothing.
- **Online-only files are skipped.** Files in iCloud Drive, OneDrive, Dropbox or Google Drive that aren't downloaded to this Mac are left out, and Space Hog never triggers a download.

## ⚡ Zapping

![Zap dialog](images/zap-dialog.png)

Every zap asks first. **⚡ ZAP!** moves the item to the macOS Trash, where **Put Back** works. You get the space back when you empty the Trash. See [[Safety]].

## 🚧 Off-limits folders

Folders the scanner never visits: backup drives, virtual machines, anything you'd rather not see.

- Click **🚧 Off-limits…** (or **Space Hog menu → Off-Limits Folders…**, ⇧⌘E) to add or remove them.
- Or right-click a folder on the Star Chart → **Make Off-Limits**.

They're remembered between launches and apply from the next scan.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| ⌘N | Scan your home folder |
| ⌘O | Pick a folder to scan |
| ⌘↩ | Scan the folder in the path box |
| ⇧⌘E | Off-limits folders |
| ⌘, | Settings (appearance) |

## Appearance

**Deep Space** (dark) is the default. **Sunny** is the light theme: butter-yellow daylight with a slowly turning sunburst. Switch between Deep Space, Sunny and Match System with the button in the top-right corner, **View → Appearance**, or **Settings**.

![Sunny theme](images/sunny.png)

## Updates

At launch, Space Hog asks GitHub whether a newer version is out. If there is one, a **⬆ x.y.z is here!** badge appears in the top-right corner. Click it to open the release page, or choose **Skip This Version** to stop being reminded about that version. You can check any time from **Space Hog → Check for Updates…**, and you can turn off the launch check in **Settings** (⌘,).

The check sends one request to GitHub for the latest version number. Nothing about you or your files is sent, and Space Hog never downloads or installs anything itself.
