# Tahoe Switch

A reversible dark appearance profile for Ubuntu 24.04 with GNOME Shell 46 and Ubuntu Dock. Run as your normal desktop user. Cloning the repository does nothing to your desktop.

## Preview first

```sh
./tahoe preview
xdg-open preview.html
```

Running `./tahoe` alone also previews. The terminal lists the settings that would change. The browser shows a desktop mockup with real icons and wallpaper. Scroll down for upstream window examples. Neither view is a live GNOME session.

The first preview needs internet access, Git, curl, unzip, tar, xz, gtk-update-icon-cache, glib-compile-schemas and Ubuntu's system Python with PyGObject. It downloads pinned sources and runs the upstream icon installer inside the ignored .cache directory. Subsequent previews reuse those downloads. No sudo or GNOME Tweaks needed.

## Switch on

Only run this when you are ready to change the current account.

```sh
./tahoe apply
```

Sign out and back in to load the extensions. The profile uses the MacTahoe dark GTK and Shell styles, blue wallpaper, icons and cursor, left window controls, a centered 48px bottom dock, User Themes and Blur my Shell. It keeps your favorites, dock auto-hide preference, fonts and shortcuts. The extensions run as part of GNOME Shell. Blur can increase GPU use. Login screen and system files stay unchanged.

The GTK 4 stylesheet forces dark styling even if you later toggle light mode. Sandboxed and custom-drawn apps can differ. The upstream prebuilt theme was generated for GNOME 48, so some details may differ on 46. Both extension releases declare GNOME 46 support. Existing conflicting files block installation.

## Switch back

```sh
./tahoe restore
```

Sign out and back in again. Restore removes the links installed by this profile and restores recorded preferences that still match the profile. Keep the private profile directory at `~/.local/state/tahoe-switch` (or under XDG_STATE_HOME) until restore completes. It holds the installed assets and before.json backup, and is removed on restore. The repository can move independently.

## Test and distribute

Run `./test-switch` to exercise preview, conflict handling, apply and restore with a temporary home and an isolated GLib keyfile backend. This does not run an actual GNOME Shell session. Push or clone this Git repo without .cache or any user settings. On another Ubuntu 24.04 GNOME desktop, run preview first.

## Sources

- [MacTahoe GTK and wallpaper](https://github.com/vinceliuice/MacTahoe-gtk-theme)
- [MacTahoe icons and cursors](https://github.com/vinceliuice/MacTahoe-icon-theme)
- [User Themes](https://extensions.gnome.org/extension/19/user-themes/) and [Blur my Shell](https://extensions.gnome.org/extension/3193/blur-my-shell/)

The prepare script pins the Git commits and verifies SHA-256 checksums for both extension archives. Third-party assets retain their upstream licenses.
