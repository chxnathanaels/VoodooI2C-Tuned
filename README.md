# VoodooI2C-Tuned

A fork of [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) with a tuned VoodooInput, built for the ThinkPad T14 Gen 4 touchpad on macOS Sequoia, Tahoe, and Big Sur It should also help any I2C-HID precision touchpad where slow or tiny finger movements feel sticky or the cursor lags behind the finger.

VoodooI2C itself is unchanged. The only difference is the bundled `VoodooI2C.kext/Contents/PlugIns/VoodooInput.kext`, which is built from [`Dependencies/VoodooInput-Tuned`](Dependencies/VoodooInput-Tuned) (VoodooInput 1.1.7 plus the patch in that folder) instead of the stock acidanthera release.

## Download

- **[`Release/VoodooI2C-2.9.1-T14G4.zip`](Release/VoodooI2C-2.9.1-T14G4.zip)**: the official VoodooI2C 2.9.1 binaries with only the tuned VoodooInput swapped in. Contains `VoodooI2C.kext` and `VoodooI2CHID.kext`. This is the tested build.
- **`VoodooI2C-*-RELEASE.zip` / `DEBUG.zip`** (Actions artifacts / [Releases](../../releases)): built by CI from this fork's source (upstream master plus the tuned VoodooInput), with all satellites.

To install, replace `VoodooI2C.kext` and `VoodooI2CHID.kext` in `EFI/OC/Kexts`. The config.plist entries are the same as for stock VoodooI2C.

## What the tuned VoodooInput changes

VoodooInput emulates a Magic Trackpad 2, which has a much finer grid than a small laptop pad. On the T14 Gen 4, one physical step equals about 6 MT2 units. Slow movement therefore reached macOS as "0, 0, jump" steps. Sequoia suppresses those, so micro-slides felt sticky and the cursor fell behind the finger.

- **Per-finger smoothing (default 4).** Each finger runs through a light filter, `f += (raw - f) * k / 16`, which turns stepped input into continuous motion.
  - Large jumps (more than 400 units) snap straight through instead of being filtered.
  - The filter resets when a finger lifts or a finger ID changes, so windows don't jump during two-finger drags.
- **Palm rejection off.** Contacts the pad flags as palm are reported as normal fingers. On a small pad, palm flags are mostly false positives that eat real touches.

## Runtime tuning

| Setting | Boot-arg | Live sysctl |
|---|---|---|
| Smoothing (1–16; 16 = off; lower = smoother) | `vismooth=4` | `sudo sysctl debug.vi_smooth=4` |
| Re-enable palm rejection | `-vipalm` | `sudo sysctl debug.vi_palm=1` |
| Contact size/pressure values | `vicontact=20,20,10,5` | `debug.vi_contact` |

Credit for VoodooI2C goes to the VoodooI2C team and for VoodooInput to acidanthera; the tuning is by [@chxnathanaels](https://github.com/chxnathanaels). Licensed GPL-2.0, same as upstream.

---

*Original VoodooI2C README follows.*

[![release](https://img.shields.io/github/release/alexandred/VoodooI2C.svg)](https://github.com/VoodooI2C/VoodooI2C/releases)
[![circleci](https://circleci.com/gh/VoodooI2C/VoodooI2C.svg?style=shield&circle-token=:circle-token)](https://github.com/VoodooI2C/VoodooI2C/releases)
[![Gitter chat](https://img.shields.io/gitter/room/nwjs/nw.js.svg?colorB=ed1965)](https://gitter.im/alexandred/VoodooI2C)

## What is VoodooI2C?

VoodooI2C is a project consisting of macOS kernel extensions that add support for I2C bus devices. The project is split into two main components: the **core** extension and various other **satellite** extensions.

### The Core

The core is the `VoodooI2C.kext` kernel extension. This kext is intended to be installed by anyone whose computer requires some form of I2C support. It consists of I2C controller drivers and is responsible for publishing device nubs to the IOService plane.

### The Satellites

The satellites are a collection of various kernel extensions that implement support for a specific type of I2C device. An example of a satellite kext is `VoodooI2CHID.kext` which adds support for I2C-HID devices. Usually a user will install one satellite kext per class of I2C device.

## Current Status

The following Intel I2C controllers are fully supported:

1. `INT33C2` and `INT33C3` - Haswell era
2. `INT3432` and `INT3433` - Broadwell era
3. `pci8086,9d60`, `pci8086,9d61`, `pci8086,9d62` and `pci8086,9d63` - Skylake era
4. `pci8086,a160`, `pci8086,a161`, `pci8086,a162` and `pci8086,a163` - Kaby Lake era
5. `pci8086,9de8`, `pci8086,9de9`, `pci8086,9dea` and `pci8086,9deb` - Cannon Lake/Whiskey Lake era
6. `pci8086,a368`, `pci8086,a369`, `pci8086,a36a` and `pci8086,a36b` - Coffee Lake era
7. `pci8086,2e8`, `pci8086,2e9`, `pci8086,2ea`, `pci8086,2eb`, `pci8086,6e8`, `pci8086,6e9`, `pci8086,6ea` and `pci8086,6eb`- Comet Lake era
8. `pci8086,34e8`, `pci8086,34e9`, `pci8086,34ea` and `pci8086,34eb` - Ice Lake era
9. `pci8086,a0e8`, `pci8086,a0e9`, `pci8086,a0ea`, `pci8086,a0eb`, `pci8086,43e8`, `pci8086,43e9`, `pci8086,43ea` and `pci8086,43eb` - Tiger Lake era
10. `pci8086,51e8`, `pci8086,51e9`, `pci8086,51ea`, `pci8086,51eb`, `pci8086,7acc`, `pci8086,7acd`, `pci8086,7ace`, `pci8086,7acf`, `pci8086,54e8`, `pci8086,54e9`, `pci8086,54ea` and `pci8086,54eb` - Alder Lake era
11. `pci8086,7a4c`, `pci8086,7a4d`, `pci8086,7a4e` and `pci8086,7a4f` - Raptor Lake era

The following device classes are fully supported:

1. I2C-HID devices
2. ELAN devices
3. FTE devices

Note that there is sometimes an overlap between device classes. For example, some ELAN devices may also be I2C-HID devices.

## Releases

The latest version is ![release](https://img.shields.io/github/release/alexandred/VoodooI2C.svg) and can be downloaded on the [release page](https://github.com/alexandred/VoodooI2C/releases).

## Compatibility

Please check the [compatibility page](https://github.com/alexandred/VoodooI2C/wiki/Compatibility) on the VoodooI2C wiki to find out if your device is compatible. If it is not on the list but you still suspect VoodooI2C may work for you, contact us on our [Gitter page](http://gitter.im/alexandred/VoodooI2C).

## Documentation and Troubleshooting

Please visit the [documentation site](https://voodooi2c.github.io/) for further information how to install and troubleshoot VoodooI2C. 

## License

This program is protected by the GPL license. Please refer to the `LICENSE.txt` file for more information

## Contributing

We are looking for competent C++, OS X kernel, Linux kernel, I2C, HID etc developers to help improve this project! Here are the guidelines for contributing:

* Fork this repository and clone to your local machine
* Create a new feature branch and add commits
* Push your feature branch to your fork
* Submit a pull request upstream
