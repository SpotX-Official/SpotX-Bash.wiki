# SpotX-Bash FAQ

SpotX-Bash patches the local Spotify desktop client on Linux and macOS. The [README](https://github.com/SpotX-Official/SpotX-Bash#readme) is the canonical command and option reference. This FAQ focuses on behavior, compatibility, and support questions.

## Contents

- [Getting Started](#getting-started)
- [Features and Limitations](#features-and-limitations)
- [Compatibility and Other Mods](#compatibility-and-other-mods)
- [Troubleshooting](#troubleshooting)
- [Linux](#linux)
- [Nix](#nix)
- [macOS](#macos)
- [Advanced and Legacy](#advanced-and-legacy)

# Getting Started

## What does SpotX-Bash do?

SpotX-Bash modifies files in the installed Spotify desktop client to block ads and enable supported client-side features. It does not modify your Spotify account or Spotify's servers.

The project supports Linux and macOS. For Windows, see [SpotX](https://github.com/SpotX-Official/SpotX).

## How do I use it?

For the best SpotX-Bash experience on Linux and macOS, the recommended setup order is:

1. Install Spotify.
2. Run SpotX-Bash using the command in the [README](https://github.com/SpotX-Official/SpotX-Bash#usage).
3. Open Spotify and sign in.

Opening stock Spotify before patching can load remote settings that remain after patching. If Spotify was already opened, it is recommended to quit Spotify and use [Uninstallify](https://gist.github.com/jetfir3/f620e44fc246c1bed45ed040bbfa2d68) for a clean start. It removes Spotify and its local settings, cache and offline downloads:

```bash
curl -sSL https://gist.github.com/jetfir3/f620e44fc246c1bed45ed040bbfa2d68/raw/uninstallify.sh | bash
```

Then reinstall Spotify, run SpotX-Bash, and open Spotify/sign in.

By default, SpotX-Bash applies its free-tier patches. Paid Premium subscribers should use `-p` / `--premium`.

Snap and Nix-managed installations use different workflows. See [Snap](#is-the-snap-version-of-spotify-supported) and [Nix](#how-do-i-use-spotx-bash-with-nix).

## Which Spotify versions are supported?

The latest supported Spotify version is shown at the top of the [README](https://github.com/SpotX-Official/SpotX-Bash#readme). New Spotify releases may require a SpotX-Bash update before they can be patched reliably.

SpotX-Bash rejects clients older than `1.1.59.710`. Historical support remains useful for compatible older systems, but current supported clients are recommended whenever possible.

## What happens after Spotify updates?

A Spotify update replaces files that SpotX-Bash modified, so run SpotX-Bash again after each update. On both Linux and macOS, repatching before opening the updated client is recommended. Your existing data and cache can be kept for a routine update patched before launch. If stock Spotify was opened after an update, the [clean setup above](#how-do-i-use-it) is recommended.

On macOS, blocking Spotify's auto-updater with `-B` / `--blockupdates` is recommended. On Linux, controlling updates through your package manager or installation method is recommended. Knowing when Spotify updates lets you repatch before opening it.

If a brand new Spotify version is newer than the version currently supported by SpotX-Bash, use a supported client until SpotX-Bash is updated. macOS users can use `--installmac` for the current supported build or `--rollback` for the previous supported build.

# Features and Limitations

## Does SpotX-Bash provide free Spotify Premium?

No. SpotX-Bash does not support enabling Premium features such as Premium audio quality, offline music downloads, or remote Jams.

## Can I use SpotX-Bash with a paid Premium account?

Yes. Use `-p` / `--premium` so SpotX-Bash skips modifications intended for free-tier accounts while retaining the applicable client-side patches.

## Does SpotX-Bash provide lyrics?

Spotify provides lyrics to both Free and Premium users, but availability can vary by track, account, market, device, and licensing. SpotX-Bash cannot add lyrics that Spotify does not provide.

The `-l` / `--lyricsbg` option only changes the lyrics background color on supported client versions.

See [Spotify's lyrics support page](https://support.spotify.com/article/lyrics/) for current Spotify-side availability.

## Why can I still get ads with Spotify Connect, AirPlay, or casting?

SpotX-Bash only modifies the local desktop client. When another device is actually playing the media, that playback is handled outside the patched desktop client. Controlling the remote device from the desktop app does not make the remote playback originate from the patched client.

## Can SpotX-Bash change my account region or unlock regional features?

No. SpotX-Bash is not region-limited itself, but it cannot change your account country, subscription entitlement, server-side feature eligibility, or Spotify's regional restrictions.

## Why is a particular feature not included?

The project focuses on ad blocking and selected features already present in Spotify's desktop client. General UI customization and unrelated modifications are outside its scope.

Feature patches also depend on what exists in each Spotify build. See the [Spotify Desktop Client Version Timeline](https://github.com/SpotX-Official/SpotX-Bash/wiki/Spotify-Desktop-Client-Version-Timeline) for some historical client changes.

# Compatibility and Other Mods

## Which platforms does SpotX-Bash support?

SpotX-Bash supports the Spotify desktop client on Linux and macOS.

SpotX-Bash's current Linux desktop path is built around the x86_64 Spotify client payload. Spotify's own Linux page provides Snap and Debian/Ubuntu installation methods and notes that Linux is not an actively supported platform in the same way as its Windows and Mac clients.

Spotify's current [desktop system requirements](https://support.spotify.com/article/supported-devices-for-spotify/) list macOS 13 or later. SpotX-Bash also retains support for specific older Spotify clients that can run on older macOS releases. See [legacy macOS compatibility](#what-about-older-macos-versions).

## Can SpotX-Bash and Spicetify be used together?

**Combined installations are unsupported.** Both the SpotX and Spicetify teams recommend against using the two together.

If you use both anyway, start with stock Spotify and apply **SpotX-Bash first, then Spicetify**. Both tools modify the same client files, so custom apps such as Marketplace can still disappear or fail to load.

Spicetify can remove `xpui.bak`, the backup SpotX-Bash makes of Spotify's original UI. Running [`spicetify restore`](https://spicetify.app/docs/cli/commands#restore) can bring back the already patched client without restoring that backup. If `xpui.bak` is missing, SpotX-Bash cannot complete `--uninstall`.

Before reporting a SpotX-Bash issue, follow the [Troubleshooting guide](https://github.com/SpotX-Official/SpotX-Bash/wiki/Troubleshooting#run-a-valid-fresh-stock-comparison) to test a clean Spotify installation with SpotX-Bash alone.

## Are there security or account concerns?

SpotX-Bash is an open source script intended to modify only the local Spotify client. Use the copy from the official repository and review the source if you have concerns.

On Linux, SpotX-Bash may request `sudo` when protected client files need to be updated. The Snap helper also uses `sudo` for package rebuild and installation operations.

SpotX-Bash cannot guarantee account safety. Ad blocking may conflict with Spotify's terms, so use the project at your own risk and review the terms that apply to your account and region.

Security issues in SpotX-Bash can be reported privately through the repository's [security advisory form](https://github.com/SpotX-Official/SpotX-Bash/security/advisories/new).

# Troubleshooting

## What counts as a valid fresh-stock test?

For a bug where Spotify behaves differently after SpotX-Bash is applied, compare stock and patched Spotify using the exact same version.

Use this sequence:

```text
full automated cleanup
    |
fresh Spotify install
    |
test the issue on completely stock Spotify
    |
record the exact Spotify version and result
    |
clean up and reinstall the same build without opening it
    |
apply SpotX-Bash and save its exact command/output
    |
test the exact same issue again
    |
confirm the exact same Spotify version is still installed
```

After testing stock Spotify, clean up and reinstall the same build again, then run SpotX-Bash before opening it. This gives the patched test a fresh start on both Linux and macOS, without settings saved during the stock test.

These do not establish a valid stock baseline:

- Spotify worked stock sometime earlier.
- The stock test used an older or different Spotify version.
- Only `--uninstall` was run.
- Only `xpui.spa` or another patched file was restored.
- Old Spotify app or cache state was left in place instead of performing the full cleanup.
- Spicetify was still applied during the SpotX-Bash reproduction.

Use the automated cleanup and complete workflow in the [Troubleshooting guide](https://github.com/SpotX-Official/SpotX-Bash/wiki/Troubleshooting). For a bug report, keep the cleanup transcript, exact Spotify version, written stock result, exact SpotX-Bash command/output, and written patched result.

Screenshots or a short recording can be useful for visual problems, but they are optional supplementary evidence and are not required for a valid stock comparison.

If SpotX-Bash fails before it can patch Spotify, such as during path detection or client installation, a stock-versus-patched comparison may not apply. The bug form allows `N/A` with an explanation in that case.

## Why does SpotX-Bash say Spotify is not found?

SpotX-Bash searches several common Linux layouts and can also follow the installed `spotify` command and Flatpak metadata. If automatic discovery still fails, use `-P <path>` with the client root that contains both the `spotify` executable and `Apps/xpui.spa`.

Common Linux layouts include:

| Installation type | Common client root or handling |
| --- | --- |
| Spotify Debian/Ubuntu package | `/usr/share/spotify` |
| `/opt` style packages, including common Arch/AUR layouts | `/opt/spotify` |
| spotify-launcher | `$HOME/.local/share/spotify-launcher/install/usr/share/spotify` |
| RPM Fusion style packaging | commonly under `/usr/share/spotify-client` |
| Negativo17 Fedora `spotify-client` | `/usr/lib64/spotify-client` |
| Flatpak | discovered from Flatpak metadata and the active `com.spotify.Client` files |
| Snap | use `spotx-snap.sh`, not normal `spotx.sh` or `-P` |
| NixOS or another Nix-managed installation | use [SpotX-Nix](https://github.com/SpotX-Official/SpotX-Nix) rather than modifying `/nix/store` |

RPM layouts are not universal. In particular, the Negativo17 Fedora package is intentionally supported separately from RPM layouts under `/usr/share/spotify-client`.

On macOS, `-P` should point to the directory containing `Spotify.app`. SpotX-Bash normally checks `$HOME/Applications/Spotify.app` and `/Applications/Spotify.app` automatically.

If Spicetify has been applied, run `spicetify restore` before deciding that SpotX-Bash cannot find an otherwise supported installation.

## Why do I get cURL, DNS, or certificate errors?

Errors such as `Failed to connect`, `Could not resolve host`, or certificate verification failures usually indicate a network, DNS, proxy, TLS interception, certificate-store, or system date/time problem rather than a SpotX-Bash patching problem.

The normal official launcher is:

```bash
bash <(curl -sSL https://spotx-official.github.io/run.sh)
```

The script can also be fetched directly from the official GitHub repository:

```bash
bash <(curl -sSL https://raw.githubusercontent.com/SpotX-Official/SpotX-Bash/main/spotx.sh)
```

If one official source is unreachable, try the other. For certificate failures, verify the computer's date and time, check VPN/proxy/security software or TLS interception, and repair the local certificate problem. You can also download `spotx.sh` from the official repository and run the local file with Bash.

Do not disable TLS certificate verification as a normal workaround. Fix the certificate or network problem instead.

## Why does the recommended command fail in my shell?

SpotX-Bash itself is a Bash script. However, in this command:

```bash
bash <(curl -sSL https://spotx-official.github.io/run.sh)
```

`<(...)` is process-substitution syntax parsed by your current shell before Bash starts. A login shell that does not support that syntax can reject the command even though SpotX-Bash itself runs under Bash.

A pipe form avoids process substitution:

```bash
curl -sSL https://spotx-official.github.io/run.sh | bash
```

When passing SpotX-Bash options through the pipe form, use `bash -s --` before them:

```bash
curl -sSL https://spotx-official.github.io/run.sh | bash -s -- -cfh
```

Interactive mode and any automatically shown questions will work with the pipe command when it is run from a Terminal.

For unattended runs, add `--noninteractive` to skip SpotX prompts. Select the actions you need, such as `--installmac` or `--installdeb`. If an action requires sudo, authorize it before starting the run. Both `spotx.sh` and `spotx-snap.sh` exit with an error if they cannot obtain the required sudo access without a password prompt.

Downloading `spotx.sh` and running `bash spotx.sh [options]` is another option. Your login shell does not need to be Bash as long as the invocation you use is valid in that shell and the SpotX-Bash script itself is run by Bash.

## Where is the full troubleshooting procedure?

See the [Troubleshooting guide](https://github.com/SpotX-Official/SpotX-Bash/wiki/Troubleshooting). It defines the clean stock reproduction used by the bug-report form and includes the automated full cleanup command.

# Linux

## How should I install Spotify on Linux?

Spotify's [Linux download page](https://www.spotify.com/download/linux/) provides its Snap and Debian/Ubuntu methods. Other distributions may use community packaging such as Flatpak, RPM packages, AUR packages, or spotify-launcher.

For regular non-Snap installations, install a working stock Spotify client first and then run SpotX-Bash. On APT-based systems, you can also use `--installdeb` to install Spotify from its testing channel. Use `--installdeb --stable` for the stable channel. APT verifies the package against Spotify's signed repository and installs required dependencies. You can install optional packages, such as recommended multimedia codecs, separately. See the [README](https://github.com/SpotX-Official/SpotX-Bash#usage) for examples.

When replacing a Debian installation with existing SpotX backups, the installer confirms that dpkg installed the requested version and checks the Spotify executable and UI archive (`Apps/xpui.spa`) against dpkg's recorded checksums. If installation or verification fails, SpotX keeps the backups.

If the unmodified client cannot install or run correctly on the system, fix that first before troubleshooting SpotX-Bash.

## Is the Snap version of Spotify supported?

Yes, through the included `spotx-snap.sh` helper. A Snap is a read-only image, so the normal `spotx.sh` path does not patch the installed Snap in place.

Clone or download the repository so `spotx-snap.sh` and `spotx.sh` remain in the same directory, then run:

```bash
bash spotx-snap.sh
```

The helper authenticates the original Spotify Snap using signed Snap Store metadata before rebuilding and installing it locally. By default, it stops if it cannot authenticate the source. If you supply a local `.snap` with `--snap-file`, keep its matching `.assert` file beside it.

Store auto-updates stop for the locally rebuilt Snap. To download and apply a fresh Store build, run `bash spotx-snap.sh --download`. The following command returns Spotify to the official `latest/stable` channel and resumes automatic Store updates.

```bash
bash spotx-snap.sh --restore
```

Run `bash spotx-snap.sh --help` for additional options, including `--build-only`. The [README](https://github.com/SpotX-Official/SpotX-Bash#snap--nix) contains the current setup instructions. Options that do not apply to a Snap rebuild, including `-P`, `--installmac`, `--installdeb`, `--rollback`, and `-c`, are rejected by the helper.

Run rebuilds from a local copy of the repository so the helper can find `spotx.sh` beside it. Only rebuilds need that companion script and the unpacking tools. To restore an installed Spotify Snap, the helper needs a running snapd and root or sudo access.

# Nix

## How do I use SpotX-Bash with Nix?

Use [SpotX-Nix](https://github.com/SpotX-Official/SpotX-Nix). It applies SpotX-Bash while the Spotify package is being built and provides a separate `spotify-spotx` package rather than modifying files in the read-only Nix store.

SpotX-Nix supports x86_64 Linux and Apple Silicon macOS. It can be used with NixOS, nix-darwin, or Home Manager, with or without flakes. Follow the [SpotX-Nix README](https://github.com/SpotX-Official/SpotX-Nix#readme) for current configuration examples.

ARM Linux is not supported because Spotify does not provide an ARM Linux client. Intel macOS is not currently supported through SpotX-Nix because Nixpkgs does not package Spotify for Intel macOS. Intel macOS users can continue using regular SpotX-Bash outside Nix.

Do not point the normal SpotX-Bash command at an existing package inside `/nix/store`.

# macOS

## How do I install Spotify on macOS?

The recommended order is to install [Spotify](https://www.spotify.com/download/other/), run SpotX-Bash, then open Spotify/sign in. The [same setup order](#how-do-i-use-it) applies to both Linux and macOS.

On currently supported macOS releases, SpotX-Bash can also download and install the current SpotX-Bash-supported Spotify build before patching it:

```bash
bash <(curl -sSL https://spotx-official.github.io/run.sh) --installmac
```

If your installed Spotify is newer, `--installmac` replaces it with the build currently supported by SpotX-Bash.

To install the previous SpotX-Bash-supported build instead:

```bash
bash <(curl -sSL https://spotx-official.github.io/run.sh) --rollback
```

`-V` is no longer supported. Do not use old FAQ examples that pass a specific version with `-V`.

Apple Silicon users who manage applications through Nix can use [SpotX-Nix](#how-do-i-use-spotx-bash-with-nix) instead.

## Why does macOS report Operation not permitted inside Spotify.app?

On macOS 13+ with Spotify 1.3.9+, opening stock Spotify before patching can trigger app bundle protection. App Management can then block your terminal from changing `Spotify.app`, even if you entered an administrator password. Locked files or folders, sandbox restrictions, and security software can also cause `Operation not permitted`.

SpotX-Bash checks the app, its backup directories, and the executable, SPA and existing backups for immutable or append-only flags before writing. If it finds one, the error names the affected path and flags. Remove that restriction before trying again. On macOS, patching, restore and signing are completed on a temporary app copy before replacing the installed app. This needs space for another app copy and write access to the folder containing `Spotify.app`. Writable installs run without sudo. A `Permission denied` error during the write checks, backup/restore or app replacement gets a sudo retry. Protected installs use sudo for the changes that require it. If access is still denied, the error includes the directory's ownership, permissions and ACL. The `--debug` flag also prints extended attribute names, including `com.apple.macl` when present. That attribute can store access grants, so its presence alone does not establish that App Management denied the write.

For the App Management problem after opening stock Spotify, it is recommended to quit Spotify and use [Uninstallify](https://gist.github.com/jetfir3/f620e44fc246c1bed45ed040bbfa2d68) for a clean start. This removes the app and its local settings, cache and offline downloads:

```bash
curl -sSL https://gist.github.com/jetfir3/f620e44fc246c1bed45ed040bbfa2d68/raw/uninstallify.sh | bash
```

Then reinstall Spotify, run SpotX-Bash, and open Spotify/sign in. On supported Macs, `--installmac` handles installation and patching together.

To keep your local data, replace just `Spotify.app` in Finder and patch the replacement before opening it. This also keeps any server settings saved before patching. For routine updates, repatch before opening the updated app.

> [!NOTE]
> You can also allow your terminal under **System Settings > Privacy & Security > App Management**, quit and reopen the terminal, then rerun SpotX-Bash. This lets the terminal modify other apps too and keeps Spotify's existing data and settings.

If App Management access is already enabled or a fresh copy still fails before its first launch, check the failing path's permissions and locked flags, and any restrictions from the terminal or security software. Reinstalling Spotify will not resolve every cause of this error.

## What about older macOS versions?

Spotify's current desktop requirements list macOS 13 or later. SpotX-Bash retains compatibility logic for older Spotify clients on earlier systems:

| macOS version | Maximum client handled by the current legacy compatibility logic |
| --- | --- |
| OS X 10.11 / macOS 10.12 | `1.1.89.862` |
| macOS 10.13 / 10.14 | `1.2.20.1218` |
| macOS 10.15 | `1.2.37.701` |
| macOS 11 | `1.2.66.447` |
| macOS 12 | `1.2.98.301` |

These are historical client compatibility limits, not Spotify's current supported-system requirements.

On these legacy macOS versions, `--installmac` and `--rollback` cannot automatically install the historical maximum version. The former official legacy DMG links no longer work, and SpotX-Bash has no working official download source for these clients. Install a compatible client manually first, then run SpotX-Bash against it without either installation option.

SpotX-Bash itself requires OS X 10.11 or later. Spotify has also disabled sufficiently old desktop clients, so older operating systems cannot be kept working indefinitely by SpotX-Bash alone.

See the [Spotify Desktop Client Version Timeline](https://github.com/SpotX-Official/SpotX-Bash/wiki/Spotify-Desktop-Client-Version-Timeline) for historical version notes.

## What does codesigning have to do with SpotX-Bash?

Modifying an application invalidates its original code signature. On macOS, SpotX-Bash clears Spotify's extended security attributes and, by default, applies an ad-hoc signature after patching. It then performs a strict deep signature verification before reporting success.

The `codesign` tool is required for the default path and is available with Apple's Xcode Command Line Tools. If it is missing, SpotX-Bash directs you to install the tools with:

```bash
xcode-select --install
```

`-S` / `--skipcodesign` skips the signing step, but it can leave a modified Spotify app that macOS refuses to launch depending on the system's security state. SpotX-Bash does not recommend disabling Gatekeeper or System Integrity Protection as a substitute for normal signing.

See [SpotX-Bash and Code signing](https://github.com/SpotX-Official/SpotX-Bash/discussions/3) for additional background.

# Advanced and Legacy

## What is Developer Mode?

`-d` / `--devmode` enables supported developer features already present in the Spotify desktop client, including Chromium developer tooling and Spotify debugging controls when the installed version contains them.

These controls can change Spotify experiments and local behavior. Use them only if you understand what you are changing. Clearing Spotify's app cache can reset many local experiment changes.

SpotX-Bash's permanent Developer Mode support begins with Spotify `1.1.84.716`. Availability of individual developer controls still varies by client version.

A separate temporary Developer Mode helper is available [here](https://gist.github.com/jetfir3/d66f491d0683e2bdbdf9f60068e9984b).

## What is the old UI option?

This is legacy functionality.

The `-o` / `--oldui` option applies only to the historical UI transition range supported by SpotX-Bash, from Spotify `1.1.93.896` through `1.2.13.661`. Spotify removed the old UI from later clients, and SpotX-Bash warns that the option is unsupported after `1.2.13.661`.

Use the [Spotify Desktop Client Version Timeline](https://github.com/SpotX-Official/SpotX-Bash/wiki/Spotify-Desktop-Client-Version-Timeline) if you need the historical context. Current users should not treat the old UI option as a normal feature of modern Spotify builds.
