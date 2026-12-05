The KSUN build has **KernelSU Next** in the kernel. You manage root with the KernelSU Next manager app.

## Manager

- Install KernelSU Next manager **v3.4.2 or newer**. The manager and the kernel must speak the same interface; older managers show "unsupported".
- Grant root per app in the Superuser tab. Shell (`com.android.shell`) needs root too if you use `adb shell su`.

## SUSFS (root hiding)

SUSFS hides root traces (mounts, paths, kernel symbols, uname, cmdline) from apps. With KernelSU Next 3.4.x, SUSFS is not built into the kernel. It is a separate module (`susfs_guard_lkm`) that the manager ships and loads.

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
