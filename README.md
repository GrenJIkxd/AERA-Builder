# AERA-Builder

GitHub Actions builder for **AERA Recovery 16.0 (`aera-16.0` / `bp2a`)**, preconfigured for the **Samsung Galaxy Tab S8 Wi-Fi (`SM-X700` / `gts8wifi`)**.

## Default Workflow Inputs (`AERA Recovery Build`)

Run the workflow from the **Actions** tab (`.github/workflows/Recovery Build AERA.yml`) on the `gts8wifi` branch:

| Input | Default Value |
| --- | --- |
| `MANIFEST_URL` | `https://github.com/AERA-Recovery/android_manifest` |
| `MANIFEST_BRANCH` | `aera-16.0` |
| `DEVICE_TREE_URL` | `https://github.com/GrenJIkxd/android_device_samsung_gts8wifi` |
| `DEVICE_TREE_BRANCH` | `aera_16.0` |
| `DEVICE_PATH` | `device/samsung/gts8wifi` |
| `DEVICE_NAME` | `gts8wifi` |
| `LUNCH_TARGET` | `twrp_gts8wifi-bp2a-eng` |
| `BUILD_TARGET` | `recoveryimage` |

## Build Optimizations

- Runs `slimhub_actions` disk cleanup and allocates **20 GB swap** before syncing sources.
- Uses shallow `repo init --depth=1` and optimized `repo sync` with a `-j2` retry fallback to avoid exhausting GitHub runner disk space.
- Installs `aria2`, `file`, and `uuid-runtime` alongside standard AOSP build dependencies.
- Wraps `source build/envsetup.sh` and `lunch` with explicit exit-code checking.
- Uploads and releases `*.img`, `*.tar`, `*.zip`, and `*.md5` artifacts (creating a fallback `AERA-gts8wifi-odin.tar` if no `.tar` is emitted).

## Expected Outputs

- `AERA-R1.0-Stable-Unofficial-gts8wifi.img.tar` — Odin-flashable recovery archive (`AP` slot)
- `AERA-R1.0-Stable-Unofficial-gts8wifi.img` / `recovery.img` — raw recovery images
- `AERA-R1.0-Stable-Unofficial-gts8wifi.zip` — flashable recovery ZIP (when generated)
- `*.md5` — MD5 checksum files

## Flashing Notes (`SM-X700`)

1. Unlock the bootloader in **Developer Options** and **Download Mode**.
2. Flash a disabled `vbmeta` (`vbmeta_disabled.tar`) if coming from stock verified boot, along with `AERA-R1.0-Stable-Unofficial-gts8wifi.img.tar` in Odin's **AP** slot.
3. Immediately boot into recovery (**Volume Up + Power** with USB connected) after Odin finishes so stock OS does not overwrite recovery.
4. `AERA_INCLUDE_CRYPTO` is set to `false` by default (matching `fox_16.0`); format `/data` if needed or keep an unencrypted `/data` setup.
