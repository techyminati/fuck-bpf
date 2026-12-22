# Fuck-BPF aka Android 17 QPR2 BPF Reverts to support <= 4.19 kernels

![GitHub Stars](https://img.shields.io/github/stars/techyminati/fuck-bpf?style=social)
![Patches](https://img.shields.io/badge/Patches-36-brightgreen?logo=git)
![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Kernel Support](https://img.shields.io/badge/Kernel-4.4%20|%204.9%20|%204.14%20|%204.19-green.svg)

## Overview

This repository contains patches to revert "Bpf Requirements" in AOSP to enable legacy kernels devices (<=  4.19) boot Android 17. The patches are based on the AOSP tag `android-17.0.0_r2`.

## Background

Since Android 16 QPR2, Google enforces strict BPF requirements that prevent booting on kernels older than version 5.4, and Android 17 tightens them further. This change rendered numerous devices unable to run these releases, particularly affecting:

- Devices with kernel 4.19 and older kver.

Also, Many devices in the market lack publicly available kernel sources, making it impossible to backport BPF support or upgrade to newer/latest upstream, other than this, sometimes it's infeasible to upstream kernel source due to certain factors (like some oplus devices). The mandatory BPF requirements created a hard compatibility barrier, causing boot failures & splash loop on these devices.

## Solution

This repository provides source-level reverts/patches that reverse the BPF requirements, allowing Android 17 to boot on devices without full BPF support. The patches implement fallback mechanisms and remove hard dependencies on BPF functionality.

## Current Status

**Tested Configurations:**
- **Kernel 4.19** - Android 17 QPR2 boots successfully
- **Kernel 4.14** - Android 17 QPR2 boots successfully

**Supported Kernels:**
Support has been added for all kernel versions: **4.4, 4.9, 4.14, and 4.19**. As of now, AOSP by default supports kver >=5.4 .

**Important Notes:**
- If you have tested on 4.9 or 4.4 kernels, please let us know your results!
- Unfortunately, it's not possible to support kernels older than 4.4 at this time.
- If you manage to make older kernels work, please submit a PR!

## Usage

### Use Auto Patch Script
1. Clone this repo in root of your source tree
2. Run command:
```
./fuck-bpf/apply.sh --mb
```

### Manual Application
Patches can be applied manually to specific components:

```bash
cd /path/to/android/source/component
git am /path/to/this/repo/component/*.patch
```

### Prerequisites

- You have Android 17 tree with proper blob patches
- Basic knowledge of Git & Android build system
- Common sense :D


## Contributing

Contributions are welcome. When submitting patches:

1. Follow the existing patch naming convention (0001-description.patch)
2. Ensure patches apply cleanly with `git am`
3. Test on target hardware before submitting
4. Include clear commit messages explaining the change

## Credits

* Patches in this repository are derived from work by multiple contributors, all credits goes to the original author of patches.
* This repository is curated & maintained by [Aryan Sinha](https://github.com/techyminati)

## License
This repo is licensed under Apache License 2.0

## Disclaimer

These patches modify core Android system components. Use at your own risk. Thoroughly test on target hardware before deploying to release. 
