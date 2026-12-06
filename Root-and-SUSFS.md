Thanatos v1.2 has three root builds. Only one root can be active at a time. Vanilla has no root.

| Zip | Root | Manager |
|---|---|---|
| KSU | KernelSU (tiann) v3.3.1 | KernelSU manager v3.3.1 or newer ([releases](https://github.com/tiann/KernelSU/releases)) |
| KSUN | KernelSU Next v3.4.2 | KernelSU Next manager v3.4.2 or newer |
| SukiSU | SukiSU Ultra v3.0.0 | SukiSU Ultra manager v3.0.0 or newer ([releases](https://github.com/SukiSU-Ultra/SukiSU-Ultra/releases)) |

## Manager

- Install the manager that matches your zip. The manager and the kernel must speak the same interface; older managers show "unsupported".
- To switch root: install the new manager and uninstall the old one. Modules usually carry over, but test them.
- Grant root per app in the Superuser tab. Shell (`com.android.shell`) needs root too if you use `adb shell su`.

## Permissive zips

The `-Permissive` zips are built with `CONFIG_SECURITY_SELINUX_ALWAYS_PERMISSIVE=y`. Writes to `/sys/fs/selinux/enforce` are forced to 0, so init cannot switch to enforcing, and `getenforce` shows `Permissive`. The normal zips are enforcing.

**Warning:** this turns off a main Android security layer. Some banking and integrity checks detect it. Use it only if you need it, for example to debug denials or for mods that need it.

## SUSFS (root hiding)

SUSFS v2.3.0 is a loadable module. It works with **KernelSU Next** and **SukiSU Ultra**, loaded by `ksud susfs`. The SukiSU kernel has a SUSFS extension stub, and its manager checks `ksud susfs status`.

**Official KernelSU (KSU zip):** its manager does not integrate SUSFS. Root hiding there relies on the userspace modules below only. SUSFS through `ksud` is not available there, and not tested.

SUSFS hides root traces (mounts, paths, kernel symbols, uname, cmdline) from apps. SUSFS is not built into the kernel. It is a separate module (`susfs_guard_lkm`) that the manager ships and loads. The commands below were tested on KSUN. On SukiSU they should be similar, but the autoload details are not tested.

Turn on loading at every boot, once:

```
su
ksud susfs autoload enable
```

Check it:

```
ksud susfs version     # v2.3.0
ksud susfs variant     # GKI
ksud susfs features
```

The module hides itself from `/proc/modules`, so `lsmod` won't list it. Check `/sys/module/susfs_guard_lkm` or `ksud susfs version` instead.

Load or unload it without rebooting:

```
ksud susfs load
ksud susfs unload
```

The release also has `susfs_guard_lkm-<ver>-<linux>-Thanatos.ko`, built against this kernel. Use it only if the manager's copy ever fails to load:

```
ksud insmod /path/to/susfs_guard_lkm-....ko
```

A plain `insmod` of that file fails with "Unknown symbol" errors. That is expected: the module needs `ksud insmod`, which resolves those symbols.

## More hiding

These run in userspace and work the same on Thanatos as on other KernelSU kernels:

- Zygisk Next or ReZygisk, for Zygisk modules
- Shamiko, to hide root from chosen apps
- TrickyStore and Play Integrity Fix, for Play Integrity
- HideMyApplist, to hide installed root apps

Configure them as their own guides say. The kernel needs no extra setup.
