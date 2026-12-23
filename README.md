# Chrysalis

A debloated, storage-optimized **in-place upgrade** from Windows 10 to Windows 11 for a
QEMU virtual machine, built around Windows Setup's supported "keep files, settings and
applications" upgrade path.

> **This is not an official Microsoft product.** It is a local, user-built customization
> layer that runs on top of genuine Microsoft installation media. Microsoft's licensing
> and activation requirements still apply. The project never ships, patches or bypasses
> Windows activation.

---

## The one hard rule

`Invoke-Upgrade.ps1` will only ever start `setup.exe` in **upgrade** mode
(`/auto upgrade`). It refuses to run if the command line does not contain `upgrade`, or if
it contains clean-install switches (`/m:`, `Format`, `DiskPart`-style arguments). No
script in this project formats a partition, deletes a profile, or resets Windows.

If your edition/build cannot be upgraded in place (for example a non-NTFS system
partition, an edition downgrade, or mismatched installation media), pre-flight or the
launcher **stops** and explains why instead of continuing destructively.

## Storage requirement - what is realistic

You asked that the finished Windows 11 install never exceed the Windows 10 footprint.
That is the design goal, and the project fights for it aggressively:

- debloat provisioned/installed AppX, optional components, languages, consumer content
- `DISM /StartComponentCleanup /ResetBase`
- delete `Windows.old` once the upgrade is verified (QEMU snapshot is the real rollback)
- CompactOS system-file compression
- update/Delivery Optimization/temp/log/dump caches
- capped System Restore, optional hibernation/reserved-storage savings

**It cannot be guaranteed in advance.** A Windows 11 in-place upgrade initially grows the
volume, and some of the baseline is user data and third-party apps that must be kept.
`Compare-Footprint.ps1` measures the result against the baseline and, if the target is
missed, prints the largest remaining consumers instead of silently deleting more
components. See `docs/03-storage-strategy.md`.

## What is preserved

In-place upgrade keeps files, apps, drivers, accounts, registry and settings. The project
additionally preserves the QEMU virtual hardware configuration: no disk is created,
migrated or reformatted. TPM 2.0 / Secure Boot are added to the **existing** VM only if
missing (see `docs/05-qemu-compatibility.md`).

## Requirements

| Where | Requirement |
|---|---|
| VM | Windows 10 2004+ (build 19041+), 64-bit, 4 GB RAM, 2+ vCPU |
| VM disk | GPT + UEFI recommended (required for Secure Boot), 64 GB+ total, **20 GB+ free** |
| Media | Genuine Windows 11 x64 ISO (same or higher edition than Win10) |
| Host | QEMU with `qemu-img`; `swtpm` + OVMF Secure Boot firmware if the VM lacks TPM/Secure Boot |
| Host tooling | `xorriso`, `bsdtar`/`7z` for optional ISO rebuild; ~20 GB free workspace |
| Guest tooling | Windows PowerShell 5.1 (built in), Administrator account |

> The host path used for media work and QEMU backups needs roughly 20 GB free
> (ISO copy + extracted tree + new ISO + qcow2 snapshot metadata).

## Repository layout

```
config/
  upgrade.psd1          paths, upgrade behavior, safety switches
  debloat.psd1          A=Safe / B=Optional / C=MustRetain removal matrix
  optimize.psd1         storage cleanup, services, privacy, language settings
  unattend.xml          Windows Setup unattend for the upgrade pass
  PostInstallTask.xml   one-time SYSTEM task template registered during Setup
src/
  lib/Common.psm1       shared logging, config, measurement, safety helpers
  Preflight/            inventory, compatibility, baseline storage report
  Installer/            WPF upgrade wizard + guarded setup launcher
  Servicing/            optional offline install.wim optimization
  PostInstall/          debloat, service/privacy tuning, storage cleanup, report
  SetupComplete/        setupcomplete.cmd fallback hook
  Maintenance/          footprint comparison, rollback guidance
host/
  qemu-snapshot.sh      backup / verify / list / rollback the existing disk
  build-media.sh        branded ISO build from genuine media (no setup.exe changes)
tools/
  Launcher/             C# launcher source + build.sh + icon generator
dist/
  Chrysalis.exe   prebuilt launcher (unsigned; see below)
docs/
  01-architecture.md ... 07-troubleshooting.md
```

## Prebuilt launcher (EXE)

`dist/Chrysalis.exe` is a small .NET Framework 4.8 launcher:

- requests administrator rights (manifest) and opens the WPF wizard,
- extracts the embedded PowerShell payload to `C:\Chrysalis`,
- starts `src\Installer\Start-Chrysalis.ps1` with Windows PowerShell 5.1,
- contains no upgrade logic itself and never calls Setup.

It is **unsigned**, so SmartScreen may warn ("More info" > "Run anyway"). It is
built from `tools/Launcher` - review the source rather than trusting the binary.

The payload is embedded at build time. After editing anything in `config/` or `src/`,
rebuild it (Linux with the .NET SDK, or Windows):

```bash
cd tools/Launcher
DOTNET=/path/to/dotnet ./build.sh
```

`build.sh` packs `src/ config/ docs/ host/ README.md` into the EXE, cross-compiles
`net48`, and writes `dist/Chrysalis.exe` plus its SHA-256. The EXE
re-extracts on every run, which refreshes project files but leaves `logs/`,
`selection.json` and `baseline.json` in `C:\Chrysalis` untouched.

## Installation media

Mount a genuine Windows 11 ISO before starting the upgrade. If none is mounted, the
wizard's Confirm page offers to download the ISO configured in `config/upgrade.psd1`
(`Media.IsoUrl`) into `C:\ChrysalisMedia` and mount it automatically. The download is
resumable, streamed to disk, and checked against the expected size (and SHA-256 when
`ExpectedSha256` is set).

The URL currently configured is a **placeholder Windows 10 image**
(`en-us_windows_10_consumer_editions_...iso`): it exercises the download path but is not
valid Windows 11 upgrade media, and the launcher will refuse it. Replace
`IsoUrl`/`IsoFileName` with Windows 11 media and set `AutoFetch = $true` when the real
source is decided.

## Quick start

1. **Copy the project into the VM** (shared folder, `scp`, or the built ISO) and either
   double-click `dist\Chrysalis.exe` (elevation prompt, opens the wizard)
   or open an elevated PowerShell in `custom-win11-upgrade\`.
2. **Run pre-flight (read-only):**
   `powershell -ExecutionPolicy Bypass -File src\Preflight\Invoke-Preflight.ps1`
   - writes `C:\Chrysalis\baseline.json` and a storage report
   - stops if the upgrade cannot preserve apps/files
3. **Shut the VM down and snapshot the disk on the host:**
   `./host/qemu-snapshot.sh backup /path/to/win10.qcow2`
   then `./host/qemu-snapshot.sh verify /path/to/win10.qcow2`
   (Optionally test-boot the snapshot once; rollback is only as good as the backup.)
4. **(If needed) add TPM 2.0 / Secure Boot to the existing VM** - see
   `docs/05-qemu-compatibility.md`. Do not change disk/network/display hardware.
5. **Mount the Windows 11 ISO in the VM** (or attach the customized ISO built with
   `./host/build-media.sh`) and run the wizard:
   `powershell -ExecutionPolicy Bypass -File src\Installer\Start-Chrysalis.ps1`
6. Confirm the preservation checklist and the removal plan in the wizard. It stages the
   post-install payload in `C:\Chrysalis`, then launches Windows Setup in
   upgrade mode. Windows Setup reboots the VM several times.
7. After the first Windows 11 logon, check `C:\ChrysalisReports\` for the footprint
   comparison and removal log. Post-install optimization runs automatically from a
   one-time SYSTEM scheduled task registered during Setup (with `setupcomplete.cmd` as a
   fallback hook); it can take a while and runs in the background. If anything failed,
   re-run it with:
   `powershell -ExecutionPolicy Bypass -File C:\Chrysalis\src\PostInstall\Invoke-PostInstall.ps1 -Force`

Optional offline image optimization (advanced, needs a Windows 11/ADK servicing host):
`powershell -File src\Servicing\Invoke-ImageServicing.ps1 -IsoPath D:\Win11.iso -WorkDir E:\w11-work`
This shrinks `install.wim` before the upgrade and is disabled by default in
`config/upgrade.psd1`; post-install cleanup achieves most of the savings and is the
supported path.

## Rollback

1. QEMU snapshot (primary, exact, offline): `./host/qemu-snapshot.sh rollback <disk> <snapshot> --yes`
2. Windows' own "Go back" (secondary, only while `Windows.old` exists - kept for
   `MinimumDaysToKeep` days if configured)
3. Restore points (tertiary, only for post-upgrade regressions)

See `docs/06-safety-and-rollback.md`.

## Status of the code

These scripts target Windows PowerShell 5.1 on Windows 10/11 and were authored on a Linux
host; they cannot be executed end-to-end in this environment. Run `Invoke-Preflight.ps1`
first - it is read-only and validates most assumptions before anything changes - and treat
the first upgrade as a supervised run with a verified snapshot.
