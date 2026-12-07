# NetHunter App for Wear OS

**English** | [Українська](README.ua.md)

A fork of the [Kali NetHunter app](https://gitlab.com/kalilinux/nethunter/apps/kali-nethunter-app)
(`com.offsec.nethunter`) adapted for round watch screens. Made for and tested on the Mobvoi
**TicWatch Pro 5** (466×466).

![Home, section menu, Kali Services](docs/screenshots/hero.png)

## What is different from the phone version

- **No rectangular toolbar.** The section title is centred at the top, with a ☰ button above it.
  The title, options menus and the rest of the app keep working through a hidden toolbar.
- **Section menu from the top.** ☰ drops the menu down as a full-screen sheet instead of a side
  drawer (the button turns into ⌃ to close it; back or a swipe also closes it). The item in the
  middle of the screen is full size and highlighted, items towards the edges shrink and fade, as in
  Wear OS. The section options ("Settings") are the last item of this menu.
- **Crown scrolling** with a haptic tick, in the menu and in every section.
- **Layouts fitted to the circle**: Home, Kali Chroot Manager, Kali Services, Custom Commands and
  the other sections keep their content inside the round screen; lists scale towards the centre.
- **Always-on screen.** The app has no ambient mode of its own, so Wear OS used to draw a stock clock
  over a blurred copy of the app when the watch dimmed. Now the watch face's own always-on mode is
  shown instead, and waking the watch (within 5 minutes) brings NetHunter back.
- **Wardriving** has its own round layout: satellites and signal on top, the switches, both
  interfaces in one row, the Kismet button and the GPS log.
- **Background logo fitted to the screen**: the faint NetHunter dragon behind the sections is shown
  whole inside the circle instead of only a part of it.
- Portrait only (no rotation on tilt); background service starts survive the screen dozing during
  the root checks.

![Kali Chroot Manager](docs/screenshots/chroot.png)

## Install

1. Download `NetHunter-Wear-*.apk` from [Releases](../../releases).
2. If the Store build of the NetHunter app is installed, uninstall it first
   (`adb uninstall com.offsec.nethunter`): this build is signed with a different key.
3. `adb install NetHunter-Wear-*.apk`, start it and grant root. To update an earlier release from
   here, `adb install -r` keeps the app data (same key).

The app needs a rooted watch with the Kali chroot, see
[ticwatch-pro5-nethunter](https://github.com/flesh91/ticwatch-pro5-nethunter).

**Signing.** Upstream debug builds are signed with `nethunter-debug.jks`, a key whose password is in
the public repository. Anyone could sign an "update" with it and inherit the app's root grant.
The release APKs here are signed with a private key instead.

## Build

```bash
./gradlew assembleRelease
```

The release APK is unsigned; sign it with your own key (`zipalign` + `apksigner`).

## Related

- [ticwatch-pro5-nethunter](https://github.com/flesh91/ticwatch-pro5-nethunter): Kali NetHunter on the
  TicWatch Pro 5 (Wi-Fi monitor mode and injection, Bluetooth, the Kali chroot).
- [NetHunter-Terminal-Wear](https://github.com/flesh91/NetHunter-Terminal-Wear): the NetHunter terminal
  adapted for the round screen.
- [NetHunter-WatchFace](https://github.com/flesh91/NetHunter-WatchFace): a matching watch face; its
  always-on mode is what shows while NetHunter is open.

## License

GPL-2.0, as upstream ([LICENSE](LICENSE)). The original README is kept in
[README.upstream.md](README.upstream.md). Kali Linux and Kali NetHunter are trademarks of OffSec;
this is an unofficial community fork.
