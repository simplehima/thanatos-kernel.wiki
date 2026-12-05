## Before you start

- **Phone:** Galaxy A55 5G, SM-A556E or SM-A556B (`a55x`). The installer refuses other devices.
- **ROM:** made and tested on DeathUI. Other A55 ROMs that use the stock Samsung vendor (One UI 6/7 based, kernel 6.1) should work, but are not tested.
- **Bootloader:** unlocked, with a custom recovery: [H-Death Recovery](https://github.com/simplehima/h-death-recovery) or TWRP.
- **On your PC:** keep a copy of your stock `boot.img` packed as an Odin tar. On this phone the recovery uses the kernel from `boot` too. If a kernel doesn't boot, Odin is the only way back. See [[Rescue and Restore]].
- **Battery:** above 30%.

## Pick a zip

Download from [Releases](https://github.com/simplehima/thanatos-kernel/releases/latest).

| File | Use it if |
|---|---|
| `Thanatos-<ver>-<linux>-KSUN-A55-<date>.zip` | You want root. KernelSU Next is built in. |
| `Thanatos-<ver>-<linux>-Vanilla-A55-<date>.zip` | You don't want root. |
| `susfs_guard_lkm-...ko` | Optional. You don't need it: the KernelSU Next manager has its own copy. |
| `SHA256SUMS.txt` | Checksums to verify the download |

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

## Root (KSUN zip)

Install the **KernelSU Next manager v3.4.2 or newer** ([releases](https://github.com/KernelSU-Next/KernelSU-Next/releases)). Older managers show the kernel as unsupported. Then see [[Root and SUSFS]].

## Updating to a new Thanatos version

Flash the new zip the same way. You don't need to restore the old kernel first.

## Coming from Magisk or another root

- **Magisk-patched boot or init_boot:** restore your stock images before flashing the KSUN zip. Running two root solutions at once causes boot loops.
- **Another KernelSU kernel:** your KernelSU modules and app profiles stay.
