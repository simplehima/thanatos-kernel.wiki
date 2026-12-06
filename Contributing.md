Contributions are welcome: bug fixes, backports, tested config changes, documentation.

## Before you start

- Read [[Building]] and [[Vendor Module Compatibility]].
- For a bigger change, open an issue first and describe the idea. Kernel changes that break vendor modules can't be merged, so it helps to talk early.
- Ask in the support group: https://t.me/GalaxyA55Global

## Workflow

1. Fork the repo and create a branch from `main`: `fix/f2fs-...`, `feat/...`, `docs/...`.
2. Make the change. Keep each commit to one logical change.
3. Build the variants you touched (all 4, plus `-perm`, for kernel changes) and run `thanatos/tools/crcgate.sh`. `crc_mismatch` must stay 0.
4. Test on a phone, following [[Testing a Build]]. At least boot, recovery, TEE, Wi-Fi and a 15-minute stability run.
5. Open a pull request against `main`. Include:
   - what the change does and why
   - the CRC check output
   - what you tested on the device, and your ROM and firmware version

## Commit messages

Follow the Linux kernel style:

```
subsystem: short summary in the imperative

Explain what was wrong and why the change fixes it. Wrap at about
72 columns. Mention the symptom users saw, if any.
```

Examples: `f2fs: fix double cp_rwsem release in f2fs_expand_inode_data()`, `thanatos: enable ...`.

- Backports from upstream keep the original author and add `(cherry picked from commit <sha>)`.
- No AI tool attribution lines in commits.
- Sign your commits with your real name and email.

## What fits in Thanatos

| Good | Not accepted |
|---|---|
| Bug fixes, especially for Samsung's merged code | Changes that move a KMI CRC (vendor modules break) |
| Upstream stable backports | Overclocking or undervolting beyond what the hardware and vendor support |
| Performance options that keep the KMI (schedulers, TCP, I/O) | Untested "tweaks" without numbers |
| Root and hiding updates (KernelSU, KernelSU Next, SukiSU Ultra, SUSFS) | Changes that need modified vendor modules |
| Documentation | |

## Updating a root submodule

The roots are submodules: `KernelSU-Next`, `KernelSU` (pinned to a tiann tag) and `SukiSU-Ultra` (pinned to a commit). To update one:

```
cd <submodule>
git fetch --tags
git checkout <tag>
cd ..
git add <path>
git commit -m "<submodule>: update to <tag>"
```

Then rebuild that variant and check:
- root works with the matching manager
- `ksud susfs load` still works (KSUN and SukiSU)
- the README badges show the new version

## Releases (maintainer)

1. Everything in [[Testing a Build]] passes.
2. Pack all 8 zips (4 variants, each with `-perm`) with `thanatos/tools/pack_ak3.sh <variant> <version>`, then write `SHA256SUMS.txt`.
3. Update the version badges at the top of `README.md` (Linux, KernelSU, KernelSU Next, SukiSU Ultra, SUSFS) and the [[FAQ and Known Issues]] "Fixed" table.
4. Tag and publish:

   ```
   gh release create vX.Y --target main --title "Thanatos vX.Y" --notes-file notes.md \
     Thanatos-vX.Y-*-Vanilla-*.zip Thanatos-vX.Y-*-Vanilla-Permissive-*.zip \
     Thanatos-vX.Y-*-KSU-*.zip Thanatos-vX.Y-*-KSU-Permissive-*.zip \
     Thanatos-vX.Y-*-KSUN-*.zip Thanatos-vX.Y-*-KSUN-Permissive-*.zip \
     Thanatos-vX.Y-*-SukiSU-*.zip Thanatos-vX.Y-*-SukiSU-Permissive-*.zip \
     SHA256SUMS.txt
   ```

5. Announce in the Telegram group.

## License

GPL-2.0, like the Linux kernel. By contributing you agree that your changes are released under the same license.
