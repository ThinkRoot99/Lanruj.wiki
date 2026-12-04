Lanruj comes as a **Flatpak**, from the signed [ThinkOpen Flatpak repository](https://flatpak.thinkopen.ro/), and as an **AppImage**, on the [releases page](https://github.com/ThinkRoot99/Lanruj/releases). Both run on Debian 13, Ubuntu 24.04, Linux Mint 22, Fedora, openSUSE Leap 16, Arch and newer distributions.

## Flatpak (recommended)

You need Flatpak, with Flathub added: the GNOME runtime Lanruj runs on comes from there. Most distributions have both; on Debian, run `sudo apt install flatpak` and follow [flathub.org/setup](https://flathub.org/setup).

For you only, without a password:

```
flatpak install --user https://flatpak.thinkopen.ro/io.github.ThinkRoot99.Lanruj.flatpakref
```

For all users of the computer, with your administrator password:

```
flatpak install https://flatpak.thinkopen.ro/io.github.ThinkRoot99.Lanruj.flatpakref
```

The repository is added by itself, as `thinkopen`. In GNOME Software or Discover, opening the [install file](https://flatpak.thinkopen.ro/io.github.ThinkRoot99.Lanruj.flatpakref) and pressing Install does the same.

### Updates

New versions arrive by themselves: in GNOME Software, Discover, the Linux Mint Update Manager or with `flatpak update`. Your journal in `~/.lanruj` is never touched.

### Installed from the `lanruj.flatpak` file before the repository?

Installations made from the file, up to version 0.5.0, do not get updates. Move them once: uninstall the app **without** `--delete-data`, then install it from the repository.

```
flatpak uninstall io.github.ThinkRoot99.Lanruj
flatpak install https://flatpak.thinkopen.ro/io.github.ThinkRoot99.Lanruj.flatpakref
```

If you installed it for you only, add `--user` to both commands. The `lanruj.flatpak` file on the releases page, from version 0.5.0 on, links itself to the repository.

### The signature

The repository is signed with the "ThinkOpen Flatpak" key, already included in the install files. Fingerprint:

```
53B6 167D BD79 B812 2F37  B488 6B01 D464 E5B9 BC0B
```

## AppImage

1. Download `Lanruj-<version>-x86_64.AppImage` from the [releases page](https://github.com/ThinkRoot99/Lanruj/releases).
2. Make it executable: right-click it, Properties, Permissions, allow running it as a program; or `chmod +x Lanruj-<version>-x86_64.AppImage`.
3. Double-click it. It adds itself to the applications menu.

**Updates.** At the first start, Lanruj asks whether it may check GitHub once a day for a new version. If you say yes, it tells you when one is out and, when you ask it to, downloads it, checks it and replaces the file. You can change your answer at any time in Preferences. Gear Lever and AppImageUpdate can update the file too.

Up to and including version 0.5.0, the AppImage has no such check: download the new version, start it once and delete the old file.

## Uninstalling

**Flatpak:**

```
flatpak uninstall io.github.ThinkRoot99.Lanruj
flatpak remote-delete thinkopen
```

Add `--delete-data` to the first command to remove the Flatpak version's settings too, and `--user` to both if you installed it for you only.

**AppImage:** delete the file, then its menu entry and icons:

```
rm ~/.local/share/applications/io.github.ThinkRoot99.Lanruj.desktop
rm ~/.local/share/icons/hicolor/scalable/apps/io.github.ThinkRoot99.Lanruj.svg
rm ~/.local/share/icons/hicolor/symbolic/apps/io.github.ThinkRoot99.Lanruj-symbolic.svg
```

Your journal stays in `~/.lanruj` and the backups in `~/Documents/Lanruj - copii` until you delete them yourself.

More: [the Flatpak repository, explained](https://lanruj.thinkopen.ro/news/flatpak-repository.html).
