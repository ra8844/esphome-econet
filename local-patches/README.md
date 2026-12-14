# Local patches to upstream-owned files

## Status since 2026-12-14: the device no longer uses these local copies

`tlwh-rtgh-sn.yaml` now loads upstream's `econet_tankless_water_heater.yaml` and the `econet`
component straight from GitHub (remote package, `refresh: 1d`). The channel is one line in the
wrapper's `substitutions:`: `github_ref: v3.8.7` (a release tag) or `github_ref: main` (latest).
To update, change that line, compile on HAOS, then flash. The local `econet_*.yaml` files and
`components/econet` in this repo, and the patches below, are **not read by this device's build**
(checked 2026-12-14: `esphome config` reports `version: v3.8.7`, while the local
`econet_base.yaml` says v3.8.3; the compiled `econet.cpp` hash equals upstream `v3.8.7`).
Since 2026-12-14 15:28 the device follows `github_ref: main` (upstream `ef377c9`, 8 commits after
v3.8.7, mostly HVAC and heat pump). The compiled `econet.cpp` has sha256 prefix `d06a4c84a4c3`
(v3.8.7 is `e00556e124e5`). `sw_version` in HA still says `v3.8.7`, because upstream `main` keeps
that label until its next release: use the `econet.cpp` hash, not `sw_version`, to see what is
built. Observed after that flash: link up and data flowing for 5.8 min, one new
`T177 Wifi Chip Communication Error` alarm-history record 4 s after boot (cause unknown; the
earlier v3.8.7 flash added none). The previous v3.8.7 pin is saved on HAOS as
`.pre-main-20261214-tlwh-rtgh-sn.yaml`.
They stay as a fallback for the old local-file layout (restore the wrapper from
`.pre-dynamic-20261214-tlwh-rtgh-sn.yaml` on HAOS).

Local settings live only in the wrapper: `dst_address: 0x10C0`, the API encryption key,
`ota: password: !remove` plus `encryption:`, pins, Wi-Fi and the sensor overrides. A `logger:
on_message` hook reboots the ESP when upstream logs "Switching dst_address" (newer upstream
code can replace a configured `dst_address`, `econet.cpp` in v3.8.4 and later). HA automation
`automation.tankless_heater_econet_link_down_5_min_alert_iphone_12_pro` alerts when
`microcontroller_connected` stays `off` or `unavailable` for 5 minutes. Neither guard has been
tested against a real address switch.

## Older layout (local package files)

`update-from-upstream.sh upstream-vX.Y.Z` copies upstream's content over
`econet_base.yaml`, `econet_tankless_water_heater.yaml`, `econet_water_heater_base.yaml` and
`components/econet`. This deployment keeps a few local differences in those files. Re-apply
them after every upstream update, before deploying.

## econet_base.yaml: API encryption key and OTA password

HAOS's `/config/esphome/econet_base.yaml` has three lines upstream does not:

```yaml
api:
  encryption:
    key: !secret econet__encryption_key
ota:
  platform: esphome
  password: !secret econet__ota_password
```

Re-apply with (idempotent, fails without changing anything if an anchor moved):

```bash
./update-from-upstream.sh upstream-vX.Y.Z
local-patches/apply-local-patches.sh        # then: git diff econet_base.yaml
```

The values are in HAOS `/config/esphome/secrets.yaml` (`econet__encryption_key`,
`econet__ota_password`). Only the `!secret` references are kept in git.

Checked 2026-11-15: applying the script to an upstream v3.7.0 `econet_base.yaml` reproduces the
HAOS file byte for byte, and on v3.8.3 it adds exactly these three lines.

## tlwh-rtgh-sn.yaml: repo copy vs the live file

`tlwh-rtgh-sn.yaml` is ours; the update script never touches it. The repo copy is the dynamic
wrapper and is byte-identical to the HAOS file (sha256 prefix `89e30dfb6512`, 2026-12-14).

- The `ota:` `password:` line is `password: !remove`. This is a YAML tag, **not a
  password and not a credential**. It deletes the OTA password that `econet_base.yaml` adds
  (`!secret econet__ota_password`), because ESPHome 2026.11 refuses `password` together with
  `encryption`. The OTA encryption key authenticates uploads.
- Do not replace it with a `!secret` reference or delete it: with the line gone, `esphome config`
  fails with "'password' cannot be combined with 'encryption'" (checked 2026-12-14).
- Correction: an earlier version of this section called the HAOS line a 7-character inline literal
  that matched no value in `secrets.yaml`. That was wrong; `!remove` is 7 characters.
