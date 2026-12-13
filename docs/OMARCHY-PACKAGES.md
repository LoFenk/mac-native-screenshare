# Getting Mac Native Screenshare into Omarchy’s package installer

**Start with the Omarchy Package Repository (OPR).** We already have one working Arch package. The next milestone is for someone else to build it using only publicly downloadable sources. Then we can propose it for Omarchy’s catalog.

## What the two installers search

On Omarchy 4.6.1, the menu configuration at `/usr/share/omarchy/default/omarchy/omarchy-menu.jsonc` launches two different programs. You can read both in `/usr/share/omarchy/bin/`.

| User action | Where the name comes from | Who builds the software |
| --- | --- | --- |
| Install → Package | `omarchy-pkg-install` lists configured pacman repositories with `pacman -Slq`. These include Arch and OPR. | Repository builders. Users download a compiled package. |
| Install → AUR | `omarchy-pkg-aur-install` lists the Arch User Repository with `yay -Slqa`. | Normally the user’s computer runs a community recipe. |
| `sudo pacman -U ./file.pkg.tar.zst` | A file the user has already obtained | Whoever supplied the file. This is how revision 9 works today. |

A GitHub Release is a place to host downloads. Uploading there alone leaves both package lists unchanged. A separate named shortcut in the Install menu would also be a separate design request. We can reach the **Package** search without changing that menu or asking for a default installation. See the [Omarchy manual](https://learn.omacom.io/2/the-omarchy-manual/66/other-packages) and [OPR contribution guide](https://github.com/omacom/omarchy-pkgs#contribute-a-package).

## Why there are three codebases and only one install

A **fork** is our copy of another project with its own changes and history. The original project is called **upstream**. A **patch** is a file describing a change. A **pin** selects one exact revision so tomorrow’s upstream changes cannot silently change today’s build.

Follow one connection through the code.

1. The Mac’s built-in Screen Sharing app connects. **NeatVNC** speaks the underlying screen-sharing protocol. Our fork adds Apple text clipboard support, handles the Nettle 4 library API and avoids advertising an unsupported Apple scaling capability.
2. **WayVNC** connects the protocol to the Wayland desktop. Our fork fixes display switches, cursor behavior, held keyboard modifiers, live layout changes and clipboard cleanup. Revision 9 also applies [a separate patch](../wayvnc-fit.patch) when building. It reports the first viewer, supported resize requests and the last disconnect to our supervisor.
3. **mac-native-screenshare** owns settings, network selection, Finder discovery, service lifecycle and Hyprland integration. [mns_session.py](../mns_session.py) chooses the requested size or the fallback. [mns_desktop.py](../mns_desktop.py) creates the temporary display, mirrors it, and restores the laptop. This avoids handing direct control of the physical display mode to a viewer.

The old Omarchy fork was for prototyping. People keep their normal Omarchy installation. The package puts its own WayVNC, control tool and NeatVNC library under `/usr/lib/mac-native-screenshare/`. The executable’s private library search path points to its sibling library directory. Other applications can keep using the system VNC packages. **One package is enough.** The tradeoff is that we must track upstream fixes for both bundled projects and ship rebuilds ourselves.

## What we built

Read [the recipe](../packaging/arch/PKGBUILD) alongside the [Arch PKGBUILD manual](https://man.archlinux.org/man/PKGBUILD.5.en). A PKGBUILD is executable shell code, so review it before running it.

- `pkgname` is the searchable name. `pkgver=0.1.0alpha2` identifies the software version. `pkgrel=9` is our ninth packaging revision of that version. `arch=('x86_64')` includes Intel Macs running compatible Omarchy. It makes no claim about Apple Silicon.
- `depends` lists software needed after installation. `makedepends` includes build tools such as Meson and Ninja. `checkdepends` adds tools for the test suite. `optdepends` describes optional features.
- [dependencies.json](../dependencies.json) identifies both fork commits and their upstream bases. [sources.json](../packaging/arch/sources.json) adds the integration commit and hashes of the three source archives. The release recipe lives in a later commit because it records the hash of that integration snapshot.
- `makepkg` checks the inputs. `prepare()` patches WayVNC, `build()` compiles NeatVNC first and WayVNC against it, `check()` runs tests, and `package()` arranges the files in a staging directory. Pacman then tracks installed files, versions, dependencies and upgrade/removal hooks.
- The **.pkg.tar.zst** is the installable binary. The **.src.tar.gz** is the complete rebuild kit. It includes the three pinned archives, patches, recipe, licenses and checks. GitHub’s automatic source download for the integration repository alone omits the other two projects. **SHA256SUMS** checks that bytes match the expected download. A checksum from the same server cannot establish authorship on its own.

## Getting from revision 9 to a contribution

### 1. Test on the second Intel Mac

Follow the [installation instructions](releases/v0.1.0-alpha.2-r9.md). Record `pacman -Q omarchy hyprland mac-native-screenshare`, the Mac viewer version and display dimensions. Verify discovery, authentication, both clipboard directions, accents, shortcuts, clicks near all four corners, full screen, disconnect, reconnect, workspace restoration, reboot, upgrade and removal. Test the service stopping when the chosen network disappears. Record what was actually tested and where it failed.

Review the version limits before submission. Revision 9 requires Omarchy 4.0.3 through 4.6.x and Hyprland 0.56.2 through 0.57.x. A newer edge build may exceed those caps. An upper bound can prevent users from upgrading their entire desktop. Test the target versions and discuss how to handle future incompatibility with maintainers. Avoid widening the range on guesswork.

### 2. Make the sources available

After a distribution and licensing review, publish a versioned release with the complete source kit, checksums, instructions and test results. Including the binary helps early testers. Keep both upstream licenses, change history references and third-party notices. A published source kit makes the included fork code public, even if the Git repositories stay private. Review the contents before publishing. Keep credentials, local configuration and test logs out.

The current recipe expects its source archives in the same folder. Omarchy builders cannot see this folder or private Git repositories. The [example OPR recipe](../packaging/opr/PKGBUILD.example) uses a planned GitHub release URL and the actual revision 9 source kit checksum. It unpacks the three sources and applies the same patches. The example passed local checksum verification and preparation using the file already on disk. **The URL is prospective.** Verify a fresh anonymous download, check its digest, and build it in OPR’s environment before proposing it. Never replace a release asset behind an existing version.

### 3. Propose one package to OPR

Follow the [maintainers’ current instructions](https://github.com/omacom/omarchy-pkgs#contribute-a-package). Fork `omacom/omarchy-pkgs` on GitHub, clone your fork, and branch from its current `master`. This fork is a place to prepare a contribution to the catalog. It adds no runtime dependency to our app.

From the root of that checkout, the preparation commands are shown below.

```bash
git switch -c add-mac-native-screenshare
bin/add-package mac-native-screenshare --local --scaffold
```

Put the reviewed recipe at `pkgbuilds/mac-native-screenshare/PKGBUILD`. Keep the generated `.omarchy/package.json`. For this alpha I would use `"source": "local"` and `"sync": false` and explain why in the pull request. Our tags encode both a prerelease and a package revision, and each update needs compatibility testing. Once releases use predictable version tags, configure an [upstream watch](https://github.com/omacom/omarchy-pkgs/blob/master/docs/upstream-sources.md) and test its tag matching. OPR can track GitHub directly. An AUR listing is optional.

Check the generated ownership entry in `release/owners.json`. Run the checks on Arch with the documented tools including Docker or Podman. Inspect any changed checksums against the trusted release.

```bash
bin/release-owners mac-native-screenshare
(cd pkgbuilds/mac-native-screenshare && updpkgsums)
tests/pinned-sources.sh
bin/build --package mac-native-screenshare --dry-run
bin/build --package mac-native-screenshare
git status --short
```

The dry run shows the plan. Test the actual result in `build-output/edge/x86_64/` on a disposable or recoverable machine. Commit the recipe, metadata and required ownership changes to your branch. Push the branch to your fork and open one pull request against `omacom/omarchy-pkgs` → `master`. A pull request asks maintainers to review and merge your changes. Include the public sources, fork rationale, test matrix, uninstall behavior, compatibility limits and open risks. Do not commit downloaded archives, compiled packages or credentials to the catalog.

### 4. Explain the sensitive parts clearly

The package gives someone remote control of a logged-in desktop. Its native VNC mode has an eight-byte password limit and leaves display contents, keystrokes and clipboard traffic unencrypted. Restrict it to a trusted private LAN. Never suggest internet exposure. Installation leaves sharing off. Explain the explicit setup prompt, optional firewall rule, user service, Hyprland changes and the privileged pacman transaction hooks. These deserve review even if the demo works perfectly.

A useful PR summary could read as follows.

> Add mac-native-screenshare for x86-64 Omarchy hosts. It lets a Mac use its built-in Screen Sharing client to control an existing Hyprland session. Installation leaves sharing disabled. The package builds two isolated VNC forks for Apple compatibility and output switching. Native VNC traffic is unencrypted and intended for a trusted private LAN only. The attached test results distinguish live hardware checks from automated checks.

### 5. Understand what happens after review

OPR builders test the recipe against edge. Maintainers decide whether to accept it. After merge, OPR’s publishing workflow signs and indexes the package for its applicable channels. Availability can differ between edge, release candidate and stable. Once a user’s configured repository includes it, the Package picker can find it by name. A separate shortcut or default install takes another decision. See [how OPR publishes packages](https://github.com/omacom/omarchy-pkgs#how-a-package-reaches-users).

For future changes, use a new software version for new functionality and normally reset the package revision to 1. Increment the package revision for packaging fixes to the same software version. Keep the fork patches small, compare against upstream regularly, and propose generally useful fixes to WayVNC and NeatVNC separately. Retire patches once the upstream versions provide the tested behavior.

## Where the AUR fits

The [Arch User Repository](https://wiki.archlinux.org/title/Arch_User_Repository) distributes community build recipes. If you later pursue that route, check the [submission rules](https://wiki.archlinux.org/title/AUR_submission_guidelines), verify all dependencies can be resolved on the intended systems, and generate [the metadata file](https://wiki.archlinux.org/title/.SRCINFO) with `makepkg --printsrcinfo > .SRCINFO` whenever the recipe changes. AUR users normally review the recipe and build locally. Our mandatory Omarchy dependency comes from Omarchy’s own repository on this host, so ordinary Arch users may lack it. That is a practical reason to start with OPR.
