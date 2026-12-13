# Mac Native Screenshare developer package

Version 0.1.0alpha2-9 allows Omarchy 4.0.3 through 4.6.x and Hyprland 0.56.2 through 0.57.x on x86-64. Hyprland 0.57.2 passed configuration verification with the add-on hooks and Omarchy 4.6.1 defaults. Revision 9 adds Fit receiving screen. Use the built-in macOS Screen Sharing viewer in full screen with scaling on. The host uses 1920×1200 unless the viewer requests a different size. The last disconnect restores the physical desktop. Existing installations retain their display choice. Select option 6 in `mac-native-screenshare display` to enable Fit after upgrading.

Revision 7 follows system keyboard layout changes, accepts composed Mac accents, and provides terminal Option+Up by default. Live keyboard changes wait for key release and do not disconnect the viewer. An idle virtual keyboard is refreshed on a layout change so active desktop input methods receive the new map. No personal keyboard overrides are required.

Revision 5 adds `reset-password [PASSWORD]`: supply a 1–8-character printable ASCII password while sharing is stopped, or omit the argument to generate one. Existing settings and passwords survive the upgrade.

Revision 4 added a terminal display menu and a guide that can be shown/hidden, plus confirmation before applying a scoped UFW rule during setup. Run `mac-native-screenshare display` to choose normal or temporary desktop sizing, or `display --guide` to read the instructions. Physical scale 1 or 2 remains supported; optional virtual outputs use scale 1.

The package contains private modified WayVNC/NeatVNC components, a `mac-native-screenshare` command, a disabled user unit, and scoped cleanup hooks for upgrade/removal. It coexists with stock WayVNC/NeatVNC. Installing it does not start sharing, enable startup, create credentials, change desktop configuration, or alter firewall rules.

## Install and configure

On a supported host with the declared dependencies available:

```bash
pacman -Qip ./mac-native-screenshare-0.1.0alpha2-9-x86_64.pkg.tar.zst
sudo pacman -U ./mac-native-screenshare-0.1.0alpha2-9-x86_64.pkg.tar.zst
mac-native-screenshare setup --fit
mac-native-screenshare password
mac-native-screenshare start
mac-native-screenshare status
```

Run the add-on commands as the logged-in desktop user, without sudo. Setup requires an explicitly selected trusted private LAN and acknowledgement that native VNC desktop/input/clipboard transport is unencrypted. Avahi must already be active. Interactive setup offers the scoped UFW rule after showing it and receiving confirmation; sudo may ask for your login password. `firewall --apply` repeats that prompt later. `--skip-firewall` or noninteractive setup prints guidance only. Confirmed firewall rules remain administrator-managed, and mDNS access must be available. Do not expose this preview to the internet.

Read **USAGE.md** before configuration. It covers startup, larger virtual displays, recovery, password rotation, firewall guidance, upgrades, and removal. It also explains why the original lab hook must be retired before adopting this package on the development host. The package does not migrate that working lab automatically.

For deliberate removal:

```bash
mac-native-screenshare remove
sudo pacman -R mac-native-screenshare
```

Upgrade hooks stop sharing before replacing files and retain settings/startup preference. Removal hooks clean configured regular users after dropping privileges. Cleanup failures abort the transaction so the recovery tools remain available. Unrelated edits and unrecognized files are preserved. Administrator-created firewall rules remain separately managed.

See RELEASE_SCOPE.md for targets and acceptance gates, and sources.json for exact commits/archive hashes. Licenses are under `/usr/share/licenses/mac-native-screenshare/`. Project contact: Paul Stoica <paul@totallynormal.io>. The project-specific implementation, tests, packaging, and documentation were produced using OpenAI Codex at Paul's direction. His commit identity is not a claim of manual authorship or independent code review. Upstream authors retain credit for their code. Endorsement and production readiness are not implied.
