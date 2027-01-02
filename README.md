# NanoPC-T6 LTS on OpenWrt 25.12.7

This branch builds the [four-file release backport](https://github.com/uncompensated/openwrt/commit/5985bdc20b17aba7ce2662810e875d5fbc0de9b9).
The LTS profile lists only `kmod-r8169`, like the standard T6 on this release.
The builder selects WireGuard separately and verifies the kernel package
against the official Rockchip ARMv8 manifest.

Select `nanopc-t6-lts-25.12.7-r8169` in the manual firmware workflow.
Choose `check` to check the configuration or `build` to also compile and
verify the SquashFS and ext4 images. Artifacts are retained for 14 days.
