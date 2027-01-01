# OpenWrt builds for the NanoPC-T6 and T6 LTS

This repository runs [one manual workflow](https://github.com/uncompensated/openwrt-builder/actions/workflows/build.yml).
It reads [uncompensated/openwrt](https://github.com/uncompensated/openwrt) on a
GitHub-hosted Ubuntu runner. It never pushes to the source fork. Commits and
pull requests do not start builds here.

## Start a run

1. Open **Actions → NanoPC-T6 firmware → Run workflow**.
2. Select `nanopc-t6-lts-submit` under **Use workflow from** for submission builds.
3. Choose the OpenWrt source and device separately. The runner can only see
   commits already on GitHub.
4. Choose **check** to generate and verify the configuration or **build** to
   do the same checks and compile firmware. Press **Run workflow**.

| Purpose | OpenWrt source | Device profile |
| --- | --- | --- |
| Original T6 baseline | `main` | `friendlyarm_nanopc-t6` |
| LTS development | `rockchip/nanopc-t6-lts` | `friendlyarm_nanopc-t6-lts` |
| LTS submission | `rockchip/nanopc-t6-lts-submit` | `friendlyarm_nanopc-t6-lts` |
| Regression check on the development branch | `rockchip/nanopc-t6-lts` | `friendlyarm_nanopc-t6` |

For a repeatable source selection, replace the branch with a full lowercase
commit SHA reachable from one of these branches. The LTS build requires a revision
that defines that profile. The initial baseline is
`396cb9911d3bb5602696c0963861c1ebc3672c72`.

## Using GitHub CLI

Run these commands from any directory with an authenticated GitHub CLI.
The first one requests a configuration check only. Change `mode=check` to
`mode=build` when you want firmware.

```bash
repo=uncompensated/openwrt-builder
gh workflow run build.yml --repo "$repo" --ref nanopc-t6-lts-submit \
  -f mode=check -f source=rockchip/nanopc-t6-lts-submit -f profile=friendlyarm_nanopc-t6-lts
gh run list --repo "$repo" --workflow build.yml --limit 5
```

Use the run ID from the matching row. Each run has its own download directory.

```bash
read -rp 'Run ID? ' run_id
gh run watch "$run_id" --repo "$repo" --exit-status
gh run download "$run_id" --repo "$repo" --pattern '*' --dir "run-$run_id"
```

## Inspect the result

Open the run summary and download its artifact within 14 days. For a failed
run, inspect the failed step and any available log. A configuration check
produces no firmware.

- `source.txt` records the builder commit, OpenWrt commit, device and run URL.
- `openwrt.config`, `diffconfig.txt` and `defconfig.log` describe the generated configuration.
- A full build adds `build.log`, verified `*.img.gz` files, the corresponding
  firmware metadata, `SHA256SUMS` and any available manifests and build information.

Run `sha256sum -c SHA256SUMS` inside the directory containing the downloaded
images. Confirm the expected source and device before hardware testing.
Passing the build checks does not establish that the board boots.

The workflow uses the OpenWrt core tree and its default device packages,
without extra package feeds or a custom package list. Each run starts on a
fresh runner. No repository secrets or local toolchain are required.
