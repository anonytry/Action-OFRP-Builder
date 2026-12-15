# Action-OFRP-Builder (sky)

Builds OrangeFox recovery images and flashable zips for Xiaomi `sky` (`fox_12.1` and `fox_16.0`) via GitHub Actions.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `manifest_version` | `16.0` | OrangeFox manifest branch (`12.1` or `16.0`) |
| `device_tree_url` | `https://github.com/anonytry/recovery_sky` | Device tree repository URL |
| `device_tree_branch` | `fox` | Branch to clone |
| `build_type` | `Default` | Optional `FOX_BUILD_TYPE` override (`Default`, `Stable`, `Beta`, `Alpha`) |
| `maintainer_patch_version` | `""` | Optional integer `FOX_MAINTAINER_PATCH_VERSION` |
| `notification_mode` | `quiet` | Telegram notification group (`quiet` or `loud`) |

## Device Settings

- `DEVICE_PATH`: `device/xiaomi/sky`
- `DEVICE_NAME`: `sky`
- `lunch` target: `fox_sky-eng` (`12.1`) / `fox_sky-bp2a-eng` (`16.0`)
- `TZ`: `Asia/Kolkata`

## Running a Build

Go to **Actions -> Recovery Build -> Run workflow**, verify inputs, and start. Artifacts (`OrangeFox-R*.img`, `OrangeFox-R*.zip`, `.md5`) are published to GitHub Releases.

## Disk Space Notes

OrangeFox `fox_12.1` requires ~45 GB while `fox_16.0` can exceed 85 GB across sync and build outputs. The workflow enables `ccache`, offloads `OUT_DIR` to `/mnt` when available on a separate volume, and caps `16.0` parallelism to keep standard runners within memory and disk limits.
