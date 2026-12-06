## Before you start

- **Phone:** Galaxy A55 5G, SM-A556E or SM-A556B (`a55x`). The installer refuses other devices.
- **ROM:** made and tested on DeathUI. Other A55 ROMs that use the stock Samsung vendor (One UI 6/7 based, kernel 6.1) should work, but are not tested.
- **Bootloader:** unlocked, with a custom recovery: [H-Death Recovery](https://github.com/simplehima/h-death-recovery) or TWRP.
- **On your PC:** keep a copy of your stock `boot.img` packed as an Odin tar. On this phone the recovery uses the kernel from `boot` too. If a kernel doesn't boot, Odin is the only way back. See [[Rescue and Restore]].
- **Battery:** above 30%.

## Pick a zip

Download from [Releases](https://github.com/simplehima/thanatos-kernel/releases/latest).

v1.2 has 8 zips, named `Thanatos-v1.2-6.1.177-<TAG>-A55-20261206.zip`:

| TAG | Root | SELinux |
|---|---|---|
| `Vanilla` | None | Enforcing |
| `Vanilla-Permissive` | None | Permissive |
| `KSU` | KernelSU (tiann) v3.3.1 | Enforcing |
| `KSU-Permissive` | KernelSU (tiann) v3.3.1 | Permissive |
| `KSUN` | KernelSU Next v3.4.2 | Enforcing |
| `KSUN-Permissive` | KernelSU Next v3.4.2 | Permissive |
| `SukiSU` | SukiSU Ultra v3.0.0 | Enforcing |
| `SukiSU-Permissive` | SukiSU Ultra v3.0.0 | Permissive |

`SHA256SUMS.txt` has the checksums to verify the download.

### Which one should I pick?

- **Default: `KSUN`.** It is the most tested one.
- **`KSU`** if you use the official KernelSU manager and modules.
- **`SukiSU`** if you want SukiSU Ultra features.
- **`Vanilla`** for no root, or if you use Magisk.
- **`-Permissive`** only if you know you need it (debugging denials, mods that need it). It turns off a main Android security layer, and some banking or integrity checks detect it. See [[Root and SUSFS]].

Only one root can be active at a time. Flash one zip, not several.

Check the download (optional):

```
certutil -hashfile Thanatos-....zip SHA256      (Windows)
sha256sum Thanatos-....zip                      (Linux/macOS)
```

Compare the result with the line in `SHA256SUMS.txt`.

## Flash

1. Copy the zip to the phone.
2. Reboot to recovery.
3. **Back up boot:** Backup, tick **Boot**, swipe. Keep this backup.
4. Install, pick the Thanatos zip, swipe.
5. Reboot to System.

AnyKernel3 replaces only the kernel inside `boot`. It doesn't touch `init_boot`, `vendor_boot`, `dtbo`, your data or the vendor modules. You don't need to wipe anything.

The first boot takes about as long as a normal boot.

## Check that it worked

- Settings, About phone, Software information, **Kernel version** shows `6.1.x-Thanatos`.
- Or over adb: `adb shell uname -r`.

## Root (KSU, KSUN, SukiSU zips)

Install the manager that matches your zip. Older managers show the kernel as unsupported.

| Zip | Manager |
|---|---|
| KSU | KernelSU manager **v3.3.1 or newer** ([releases](https://github.com/tiann/KernelSU/releases)) |
| KSUN | KernelSU Next manager **v3.4.2 or newer** ([releases](https://github.com/KernelSU-Next/KernelSU-Next/releases)) |
| SukiSU | SukiSU Ultra manager **v3.0.0 or newer** ([releases](https://github.com/SukiSU-Ultra/SukiSU-Ultra/releases)) |

Then see [[Root and SUSFS]].

## Updating to a new Thanatos version

Flash the new zip the same way. You don't need to restore the old kernel first.

## Coming from Magisk or another root

- **Magisk-patched boot or init_boot:** restore your stock images before flashing a root zip. Running two root solutions at once causes boot loops.
- **Another KernelSU kernel:** your KernelSU modules and app profiles stay.
- **Switching between KSU, KSUN and SukiSU:** flash the new zip, install the matching manager and uninstall the other manager. Modules usually carry over, but test them.
