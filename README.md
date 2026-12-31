# Meta Quest 2 (hollywood) — Setup (NUX) Bypass Notes

Notes on skipping the stuck first-time setup (FirstTimeNux / NUX) on a Quest 2 whose bootloader has been unlocked, when the headset hangs at the "Wi-Fi → initial OTA" step.

| Item | Value |
| --- | --- |
| Device | Meta Quest 2 (`hollywood`) |
| Build | `52371960023100150` (Horizon OS v2.10.0) |
| Kernel | `4.19.325-cip132-st16-g78e749c3966f` |
| Slot | `_b` |
| Bootloader | unlocked (`ro.boot.flash.locked=0`, `verifiedbootstate=orange`) |
| Unlock tool | [QuestUnlocker v2.1.1](https://github.com/GoshaByte/Quest3Unlocker/releases/tag/v2.1.1) |
| Result | NUX skipped → guardian setup → home / settings usable |

> Serial numbers and other device identifiers have been redacted from this document.

---

## TL;DR

The setup flow (FirstTimeNux) is driven by the **Oculus preferences SQLite databases** in `/data/oculus/preferences/db/`, not by the NUX app's own database. Writing "NUX complete" flags into those DBs as root, then doing a **hard (SysRq) reboot**, makes the headset skip NUX on the next boot.

---

## 1. Background

After unlocking and wiping the headset:

- The unlock tool had turned **Wi-Fi OFF**, so the initial setup's Wi-Fi list was empty (`svc wifi enable` fixed that).
- `com.oculus.nux.ota` (the day-0 OTA package that runs during setup) had been disabled with `pm disable-user` to prevent an unwanted update.
- With that package disabled, NUX got stuck forever on the **`PRE_OTA/V2_OTA_UPDATE`** step.

Logcat evidence:

```text
I/ReactNativeJS: 'info', 'FirstTimeNux', { step: 'V2_OTA_UPDATE', step_tags: ['OTA'], ... }
W/ActivityManager: Unable to start service Intent { act=nux.ota.GET_NUX_OTA_PROGRESS cmp=com.oculus.nux.ota/.NuxOtaIntentService (has extras) } ... not found
```

`com.oculus.firsttimenux` polls the progress service of `com.oculus.nux.ota`; when the service is missing (or the OTA step can never finish), the flow never advances.

---

## 2. The Method That Worked

### 2.1 Concept

Mark the first-time setup as completed directly in the Oculus shared-preferences store, then hard-reboot.

### 2.2 Databases and keys

`/data/oculus/preferences/db/system.db` (scope 0/1, global):

| key | value |
| --- | --- |
| `first_time_nux_ota_state` | `COMPLETE` |
| `first_time_nux_pre_ota_complete` | `1` |
| `first_time_nux_require_ota` | `0` |

`/data/oculus/preferences/db/user0.db` (scope 2, per-user):

| key | value |
| --- | --- |
| `first_time_nux_complete` | `1` |
| `first_time_nux_health_safety_complete` | `1` |
| `first_time_nux_reboot_complete` | `1` |
| `first_time_nux_complete_timestamp` | current epoch time in milliseconds (text) |

### 2.3 Formatting notes

- Table: `preference_values(key TEXT PRIMARY KEY, current_value TEXT)`
- **Booleans are stored as `'1'` / `'0'`, not `'true'` / `'false'`.**
- Keys with scope 0/1 live in `system.db`; scope 2 (user-scoped) keys live in `user0.db`.
- Which scope a key uses is recorded in the `preferences` table (`scope` column) of `system.db`.
- File ownership/permissions/context: `system:system` (`1000:1000`), mode `0600`, SELinux context `u:object_r:preferencesstore_db_file:s0`.

Example SQL (run against a pulled copy of each DB):

```sql
-- system.db
INSERT OR REPLACE INTO preference_values(key, current_value) VALUES
  ('first_time_nux_ota_state', 'COMPLETE'),
  ('first_time_nux_pre_ota_complete', '1'),
  ('first_time_nux_require_ota', '0');

-- user0.db
INSERT OR REPLACE INTO preference_values(key, current_value) VALUES
  ('first_time_nux_complete', '1'),
  ('first_time_nux_health_safety_complete', '1'),
  ('first_time_nux_reboot_complete', '1'),
  ('first_time_nux_complete_timestamp', '<epoch_ms>');
```

### 2.4 Procedure (as root)

1. Copy both DBs to `/data/local/tmp` as root and `adb pull` them to the PC.
2. Edit with Python `sqlite3` (see SQL above).
3. `adb push` the edited copies back to `/data/local/tmp`.
4. As root, overwrite the originals and fix ownership/context:

```sh
D=/data/oculus/preferences/db
cat /data/local/tmp/system.db > $D/system.db
cat /data/local/tmp/user0.db  > $D/user0.db
chown 1000:1000 $D/system.db $D/user0.db
chmod 600 $D/system.db $D/user0.db
restorecon $D/system.db $D/user0.db
rm -f $D/system.db-journal $D/system.db-wal $D/system.db-shm
rm -f $D/user0.db-journal  $D/user0.db-wal  $D/user0.db-shm
sync
```

5. **Hard reboot immediately** so the preferences service cannot flush its in-memory (old) values back over the edited DBs:

```sh
echo b > /proc/sysrq-trigger
```

`/proc/sysrq-trigger` works even when `/proc/sys/kernel/sysrq` is `0`. A root daemon's `reboot -f` is not available in toybox (`reboot [-p] [command]` only), and `adb reboot` is a graceful shutdown that should be avoided here.

### 2.5 Android settings applied as well

```sh
adb shell settings put global device_provisioned 1
adb shell settings put secure user_setup_complete 1
adb shell settings put global setup_skipped 1
adb shell pm disable-user --user 0 com.oculus.firsttimenux   # stop NUX itself
```

`com.oculus.nux.ota` was left disabled (prevents the day-0 setup OTA).

---

## 3. How Root Was Obtained

The preference DBs are owned by `system` (mode `0600`), so root was required. The temporary root bundled with QuestUnlocker was reused:

- Source: `QuestUnlocker-v2.1.1/Quest2Unlocker-source.zip` → `src/work/run_until_root.py`
- It pushes and runs the bundled `k3_root_success` (a uinput race exploit) and `slide_bin` (KASLR slide helper) from `/data/local/tmp`.
- On success a root command daemon listens on **TCP 4455**:

```sh
adb forward tcp:4455 tcp:4455
# then send a shell command line over the socket; output is returned
```

- Identity: `uid=0(root)`, SELinux context `u:r:kernel:s0`.
- **SELinux becomes Permissive while the root daemon is alive**; it returns to Enforcing after reboot.
- Limitations observed for this root daemon:
  - `am`, `settings`, `pm`, `dumpsys` cannot reach binder services (`Can't find service: ...`).
  - `setprop persist.*` is rejected (`SELinux permission check failed`, property service audit `permissive=0`).
  - File operations, `chown`, `chmod`, `restorecon`, `sha256sum`, and writing to `/proc/sysrq-trigger` work.
- To change persistent properties without `setprop`, edit `/data/property/persistent_properties` (protobuf) as root and hard-reboot.

---

## 4. What Did Not Work / Was Not Needed

| Attempt | Result |
| --- | --- |
| Edit `/data/user/0/com.oculus.firsttimenux/databases/RKStorage` (`catalystLocalStorage` → `first_time_nux_history`, set the `V2_OTA_UPDATE` entry to `isCompleted:true`) | No progress. The running app rewrote the DB; even after replacing it while the app was disabled, the flow still landed on `PRE_OTA/V2_OTA_UPDATE` after reboot. |
| Disable `com.oculus.firsttimenux` and launch `com.oculus.vrshell/.HomeActivity` | vrshell stayed in `NUXFlowActive` state and kept the NUX environment; launching FirstTimeNux manually triggered `Launch is blocked because: a Reprojected OS dialog is currently showing`. |
| `pm disable-user --user 0 com.oculus.updater` | Refused: `SecurityException: Cannot disable a protected package: com.oculus.updater`. |
| `am force-stop com.oculus.updater` | Ignored: `Ignoring request to force stop protected package com.oculus.updater`. |
| Edit `/data/system/users/0/package-restrictions.xml` to disable the updater at boot | File is fscrypt-encrypted; the root daemon cannot write it (`Operation not permitted`). |
| `pm suspend --user 0 com.oculus.updater` | Not applied from shell (`new suspended state: false`). |
| Remount `/system` rw to add an init script | `dm-2 is read-only`; `blockdev --setrw` did not help. |

The NUX app-local `RKStorage` keys seen (for reference):

- `first_time_nux_flow_type` = `V2_PRIMARY_USER`
- `first_time_nux_history` = JSON array of `{isCheckpoint, isCompleted, url}` entries such as `/first_time_nux/V2_PRIMARY_USER/PRE_OTA/WIFI`
- `first_time_nux_dumpsys_state` = telemetry JSON

---

## 5. Verifying the Bypass

After the hard reboot:

- `FirstTimeNuxActivity` is no longer in front.
- Top activity becomes `com.oculus.guardian/...GuardianDialogActivity` (normal first-time guardian setup).
- Completing/skipping guardian leads to `com.oculus.vrshell` home and Settings.
- `settings get global device_provisioned` → `1`
- `settings get secure user_setup_complete` → `1`
- `settings get global setup_skipped` → `1`

---

## 6. Side Findings — OTA Blocking

While testing update blocking, the following were observed on this build:

- Persistently setting `persist.debug.oculus.disableota=1`, `persist.ovr.ota.enabled=0`, `persist.debug.oculus.disable_active_ota_override=1`, `persist.ovr.disable_nuxota=1`, `persist.debug.oculus.auto_os_update_feature_gk_override=0` did **not** stop the OS updater's check.
- Putting `auto_up_releases_enabled=0`, `auto_up_critical_enabled=0`, `auto_up_releases_user_selected=1`, `update_before_shutdown_enabled=0` into the preferences DB also did not stop the check.
- Logcat showed the updater still fetched a release response for target build `52371960030000150` and only waited on `Idle=false`.
- Iptables per-UID drops (`iptables -I OUTPUT -m owner --uid-owner 10080 -j DROP`, uid `10080` = `com.oculus.updater`) work while active but do not survive reboot without a persistent root solution.
- **Reliable approach: cut external network access at the router.** In this setup a TP-Link router is kept disconnected from the internet.

---

## Disclaimer

These notes document a personal experiment on an owned device with an unlocked bootloader. Modifying system databases can break the headset or cause data loss; proceed at your own risk. All steps are build-specific (`52371960023100150`) and may not apply to other firmware versions.
