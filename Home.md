![Thanatos kernel](https://raw.githubusercontent.com/simplehima/thanatos-kernel/main/thanatos/banner.png)

**Thanatos** is a custom kernel for the **Samsung Galaxy A55 5G** (SM-A556E / SM-A556B, codename `a55x`, Exynos 1480), made for the DeathUI port ROM and H-Death Recovery.

By Hima ([@Hima_Simple](https://t.me/Hima_Simple)). Support group: https://t.me/GalaxyA55Global

## For users

| Page | What it covers |
|---|---|
| [[Installation]] | Which zip to pick, backing up, flashing, first boot |
| [[Root and SUSFS]] | The three root managers (KernelSU, KernelSU Next, SukiSU Ultra), SUSFS root hiding, other hiding modules |
| [[Rescue and Restore]] | Going back to your old kernel, what to do when nothing boots |
| [[FAQ and Known Issues]] | Common questions, issues that are not caused by the kernel |

## For developers

| Page | What it covers |
|---|---|
| [[Building]] | Toolchain, WSL/Linux setup, building all variants, packing the zip |
| [[Vendor Module Compatibility]] | Why the KMI matters on this phone and how the CRC check works |
| [[Testing a Build]] | The on-device checklist every release must pass |
| [[Contributing]] | Branches, commit style, pull requests, release steps |

## Current release

See [Releases](https://github.com/simplehima/thanatos-kernel/releases/latest). The README shows the current Linux, KernelSU, KernelSU Next, SukiSU Ultra and SUSFS versions.

**v1.2** has 8 zips: Vanilla (no root), KernelSU (tiann) 3.3.1, KernelSU Next 3.4.2 and SukiSU Ultra 3.0.0. Each one also comes in a Permissive version. See [[Installation]] to pick one.
