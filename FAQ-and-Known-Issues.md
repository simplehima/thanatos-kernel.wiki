## FAQ

**Do I need to wipe data?**
No. Only the kernel inside `boot` changes.

**Does it trip Knox?**
Unlocking the bootloader already tripped it. Flashing Thanatos changes nothing more.

**Will my vendor drivers (camera, Wi-Fi, fingerprint, TEE) still work?**
Yes. Thanatos keeps the GKI module interface, so the phone's own vendor modules load unchanged. Every build is checked against all 324 of them. See [[Vendor Module Compatibility]].

**Does the recovery still work?**
Yes. H-Death Recovery boots on Thanatos, decrypts data, and the TEE starts.

**Which TCP congestion control is used?**
BBR by default; cubic, westwood and reno are available. Check it:
`adb shell sysctl net.ipv4.tcp_congestion_control`

**Can I use Magisk with the Vanilla zip?**
It should work: patch `init_boot` with Magisk as usual. It's not tested; KSUN is the most tested root.

**Which zip should I pick?**
KSUN by default. See [[Installation]].

**What is a Permissive zip?**
A build where SELinux cannot be switched to enforcing (`getenforce` shows Permissive). It turns off a main Android security layer and some banking or integrity checks detect it. Use it only if you need it. See [[Root and SUSFS]].

**Is v1.2 tested on a phone?**
The v1.2 zips are built and CRC-checked. KSUN enforcing is the same kernel code as v1.1, which is device-tested. The new variants (KSU, SukiSU and all Permissive zips) are **not yet device-tested** at the time of release.

**The CRC check says `missing=1`.**
That is `find_in_flight_task_in_one_workqueue`, needed only by Samsung's debug module `sec_debug_ssld_info.ko`. It was the same in v1.1 and does not affect boot. See [[Vendor Module Compatibility]].

**`lsmod` doesn't show SUSFS.**
That's by design: the module hides itself. Use `ksud susfs version`.

## Known issues (not caused by the kernel)

| Issue | Cause | Status |
|---|---|---|
| Camera app crashes on open: `java.lang.RuntimeException: 275 is not exist` | DeathUI's camera app. It crashes the same way on the stock kernel. | ROM bug, reported to the ROM dev |
| `WARNING: drm_kms_helper_poll_disable` in dmesg | Samsung GPU driver; also on the stock kernel | Harmless |
| `sec_debug_ssld_info.ko` does not load | Samsung debug module needs a symbol that neither the stock kernel nor Thanatos has | Harmless, not loaded on stock either |
| No 5 GHz hotspot channels | Vendor Wi-Fi HAL | Not kernel related |
| KSU, SukiSU and Permissive zips are not yet device-tested | New in v1.2 | Testing in progress |

## Fixed

| Version | Fix |
|---|---|
| v1.2 | New variants: official KernelSU 3.3.1, SukiSU Ultra 3.0.0, and a permissive version of every variant. No kernel code changes from v1.1. |
| v1.1 | f2fs deadlock in the base tree: the phone froze with a black screen a few minutes after boot, when Samsung RAM Plus (zram writeback) ran |
