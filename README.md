# FixerMac

[![CI](https://github.com/S3RGI09/FixerMac/actions/workflows/ci.yml/badge.svg)](https://github.com/S3RGI09/FixerMac/actions/workflows/ci.yml)

**A Bash-based macOS diagnostic and maintenance utility.**

FixerMac checks selected macOS system components, reports findings and offers a small set of interactive repair operations. It is designed as a hands-on troubleshooting script, not as a replacement for Apple's built-in recovery and diagnostic tools.

![Version](https://img.shields.io/badge/version-3.3-blue)
![Platform](https://img.shields.io/badge/platform-macOS-lightgrey)
![License](https://img.shields.io/badge/license-GPL--3.0-red)

## What it checks

The current script includes checks for:

- File-system verification of the startup volume.
- Non-Apple kernel extensions reported by the legacy `kextstat` utility.
- Recent system log messages containing the word `error`.
- Available disk space.
- System date and time.

When a finding is recorded, FixerMac can create a `report.md` file in the working directory.

## Repair operations

After the diagnostic pass, the script asks whether you want to attempt repairs. Depending on the selected operation, it can offer to:

- Run `diskutil repairVolume /`.
- Rebuild the kernel extension cache with `kextcache`.
- Remove cache contents from selected system directories.
- Enable network time and configure Apple's time server.

Each operation is interactive. Read every prompt carefully and decline any action you do not understand.

## Requirements and compatibility

- macOS with Bash.
- Administrator privileges for the operations that require them.
- System utilities used by the script, including `diskutil`, `kextstat`, `kextcache`, `systemsetup`, `log` and `curl`.

**Compatibility note:** some kernel-extension utilities and command-line behaviours used by this project are legacy interfaces and may be unavailable or behave differently on recent macOS releases. The time-check implementation also relies on command-line date parsing that may differ between macOS and GNU/Linux. Review the script and test it on the target macOS version before relying on its results.

## Installation

```bash
git clone https://github.com/S3RGI09/FixerMac.git
cd FixerMac
chmod +x fixermac.sh
```

## Run

```bash
sudo ./fixermac.sh
```

The script exits if it is not started with elevated privileges. It first runs its checks, then asks whether to attempt the available repair operations.

## Important safety notice

<blockquote>
FixerMac can make system-level changes. In particular, its cache-cleaning option removes files from `/Library/Caches`, `/System/Library/Caches` and `/var/folders`. This may affect applications or the operating system. Do not run repair operations blindly.
</blockquote>

Before running it:

1. Back up important data.
2. Read the script and understand the commands it executes.
3. Confirm that the detected issue is real and that the proposed repair is appropriate for your macOS version.
4. Keep a working recovery path available.
5. Do not run the script on a machine you do not own or administer.

FixerMac is provided as-is. It does not guarantee that every reported condition is an actual fault or that every repair will succeed.

## Project status

FixerMac is a small maintenance project. Its checks and repair commands may need updates as macOS evolves.

## Contributing

Bug reports and carefully tested improvements are welcome. Include the macOS version and relevant command output when reporting an issue.

## License

GPL-3.0. See [LICENSE](LICENSE).


## Project resources

- [Changelog](CHANGELOG.md)
- [Contributing guidelines](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
