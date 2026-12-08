# Log

What was done, in order, including what didn't work. Newest at the bottom.

## 2026-11-16

- **Fresh Omarchy install.** The top screen was upside down and the bottom screen wasn't detected. An external monitor was used meanwhile.
- **Top screen:** `transform = 2` on eDP-1.
- **Bottom screen:** not detected when booting with the keyboard on it (`failed to retrieve link info, disabling eDP`), and lifting the keyboard without a reboot didn't help. Booting with the keyboard lifted made eDP-2 appear. It was placed at `0x900` below eDP-1, both at scale 2.
- **Touch:** the bottom touchscreen was bound to `raydium_i2c_ts` (`invalid packet crc`). Rebinding it to `i2c-hid` live fixed touch and pen, and a modprobe blacklist made it permanent. The blacklist was confirmed after a reboot.
- **Sensors:**
  - Only `hid_sensor_prox` loaded. The ISH rejected linux-firmware's `ish_ptl.bin` (`cmd 2 failed 10`).
  - The ASUS-signed firmware was found in the Windows DriverStore (`ishheciextensiontemplate.inf…/FwImage/0004/`).
  - First attempt used the wrong file name (CRC without the final XOR). With the right name (`ish_ptl_59b8d9f2_c68ec386`), reloading `intel_ish_ipc` brought up accel, als, hinge and prox.
- **Rotation:**
  - Installed `iio-sensor-proxy`.
  - Tried burakgon's `ACCEL_MOUNT_MATRIX` and removed it, because upright read as `bottom-up`.
  - Wrote `zenbook-duo.lua` (layouts) and the `zenbook-duo-rotate` daemon.
  - Verified sideways in both directions, including touch and pen.
  - Later added a 1 s debounce, lock/unlock, retries when Hyprland isn't ready, and re-applying the layout after a config reload.
- **External monitor:** unplugging it froze the machine (xe WARNING storm). Stopped using it.
- **Keyboard dock:**
  - The daemon watches USB `0b05:1cd7` and turns eDP-2 and its digitizer off while docked.
  - If the kernel logs port-B errors after re-enabling, eDP-2 is marked unsafe for the boot.
  - burakgon's "<20 s after boot" guard was not copied. Docking the keyboard at ~15 s to type the LUKS password is fine when the panel was already lit, so the kernel error messages are the real signal.
- **Brightness:**
  - The keys changed `intel_backlight` but nothing visible happened (OLED ignores PWM).
  - Added `xe.enable_dpcd_backlight=1`, after which the top screen works.
  - Added mirroring to eDP-2: the daemon follows `intel_backlight` changes through udev backlight events and re-syncs after enable and resume. Verified.
- **Dual boot:** added the Windows entry with `limine-scan`, and set `timeout: 4`. **Verified** by the user: Windows boots from the Limine menu.

## 2026-11-17

- **Boot menu:** it still didn't show, because an Omarchy migration added `quiet: yes`. Set `quiet: no`, and the menu now shows.
- **Brightness keys:**
  - They sent plain F5/F6. Fn and Fn+Esc did nothing.
  - burakgon's `keyboard-hid-asus` explains why: the keyboard isn't in the `hid-asus` table, and the hotkeys come on report `0x5a`.
  - Installed his DKMS driver (`zenbook-duo-hid-asus` 1.6). All keyboard interfaces moved to `asus`, and the `asus::kbd_backlight` and `asus::micmute` LEDs appeared. Key test pending.
- **Undock test after that:**
  1. eDP-2 failed (PHY B / Port B PLL / DDI BUF B errors, Hyprland froze ~30 s), and the daemon marked it unsafe. This boot had the keyboard docked 9 s after power-on, which is the xe #9196 case. It is not related to `hid-asus`. The fix is burakgon's `display-edp2-tcss`, not installed yet.
  2. The keyboard didn't reconnect over Bluetooth. Re-pairing fixed it. Booting Windows in between probably replaced the pairing.
- **Project:** started this repository to keep everything reproducible.
- **Bottom screen fix (xe #9196):**
  - burakgon's `display-edp2-tcss` would build vanilla kernel.org `xe` and drop the 27 `xe`/`i915` patches the Omarchy kernel carries.
  - Wrote `zenbook-duo-omarchy-xe` instead: vanilla `v7.2.15` + Omarchy's `xe`/`i915` patches from omarchy-pkgs `326470ed` (= linux-omarchy 7.2.15-1) + burakgon's 3 TCSS patches.
  - Without the TCSS patches, the rebuild matched the stock `xe.ko` exactly (same functions and parameters). With them, the only additions are the TCSS functions and the `zenbook_duo_edp2_tcss` parameter, and `build.sh` now checks this on every build.
  - Gotcha: some Omarchy patches use `c/` `i/` diff prefixes instead of `a/` `b/`.
  - Took restore point snapper #5 first, then installed via DKMS + `MODULES+=(xe)` + `limine-update`.
  - **Verified:** rebooted with the keyboard lying on the bottom screen (USB attach at ~9 s). `xe.zenbook_duo_edp2_tcss=Y`, eDP-2 stayed `connected`, the daemon kept it off while docked, and lifting the keyboard brought it back with no PHY B / Port B PLL errors.
- **Four more issues** (all checked against burakgon first):
  - **Lid close:** logind did suspend, but with the keyboard docked the laptop woke 2 s later (08:56:42 → 08:56:44) and logind re-suspended ~30 s after. Same wake loop as burakgon's `power-kbd-lid-wake`. Installed his sleep hook. **Verified:** lid closed 09:48:21 with the keyboard docked, one suspend, asleep until the lid opened at 09:53:31, keyboard wakeup re-enabled after.
  - **Ghost / flickering cursor:** installed burakgon's `display-psr-et-off` (PSR debug `0x20`, Panel Replay SU stays on). **Verified** by the user: flicker gone.
  - **Palm rejection:** libinput reported the touchpad as external, so Hyprland's `disable_while_typing = true` did nothing. Installed burakgon's `touchpad-palm` quirk (needs a re-login). **Verified** by the user: palm rejection works.
  - **Fn+Esc:** a key capture showed Fn+Esc arriving as `KEY_FN_ESC`, but burakgon's driver only toggles Fn-lock for ROG keyboards, and its Duo re-init forces media keys on every connect and resume. Wrote `fn-lock.patch`: a `zenbook_duo_fn_lock` module parameter (default `Y` = F1–F12), toggled by Fn+Esc and re-sent on re-init. Bumped the DKMS package to 1.7 (1.6 removed). **Verified** by the user: F-keys by default, Fn+Esc toggles.
  - Not applied: burakgon's `touchpad-motion` (Bluetooth jump fix as a libinput Lua plugin; not yet confirmed that Hyprland loads libinput plugins) and `touchpad-accel` (KWin-only LD_PRELOAD).
- **Upside-down boot screen:** Plymouth's disk password screen (and the boot text) were upside down at power-on; the lock screen after sleep was fine. burakgon only fixed the KDE login screen. Checked Linux 7.2.15 `drm_connector.c`: `video=<connector>:panel_orientation=` goes through `drm_connector_set_panel_orientation()`, so the property is attached and Plymouth's DRM renderer (which reads `panel orientation`) can follow it. Added the parameter (`boot-orientation` step).
- **Bluetooth keyboard at the disk password:** no Bluetooth in the initramfs. The user chose to keep docking the keyboard for it; documented as a known issue.
- **10-bit colour:** both panels were at `bpp=18`, dithered (DSC supported by the panels but not used). Installed burakgon's `display-dsc-10bit` service. After toggling eDP-2, it came up with DSC but only `bpp=24`: Hyprland requests 8 bpc by default. Added `bitdepth = 10` to the monitors in `zenbook-duo.lua` → `XRGB2101010`, `bpp=30` on both panels, no dithering, DSC on, Panel Replay SU still on, no kernel errors. Reboot check pending: at boot the service must run before Hyprland's first modeset.
- **Reboot check (10:18):**
  - Disk password screen upright. ✅
  - The top screen was upside down again: `transform = 2` added another 180°. Removed the extra 180° for eDP-1 in all orientations (normal 2→0, left-up 3→1, right-up 1→3). Touch needed no change. Both screens upright in every orientation.
  - Then the **mouse pointer** on the top screen was upside down and moved the wrong way (going down reached the bottom screen via the top edge). debugfs showed eDP-1's primary plane at KMS `rotation=180`, cursor plane at 0. aquamarine 0.15.1 reads `panel orientation` but never sets the plane `rotation`, so the 180° left by fbcon/Plymouth stays; Hyprland itself does not use the property. Fix: `cursor.no_hardware_cursors = 1` in `zenbook-duo.lua`. **Verified** by the user: pointer correct. burakgon has nothing on this (KWin handles rotation itself).
  - 10-bit colour survives the reboot: `bpp=30` on both panels, DSC 10 bpc; no colour glitches seen. ✅
- **Software cursor power test** (on battery, 2 rounds × 20 s still + 30 s of circling the mouse on the top screen per cursor type, RAPL every 0.5 s): package 1.72 W (software) vs 1.95 W (hardware) while moving, psys 17.0 W vs 18.5 W; still: 0.49 vs 0.45 W package (round 2). The differences are smaller than the round-to-round spread (move psys 16.2–19.1 W), so there is **no measurable cost**. Kept the software cursor.
- **burakgon's power modules:**
  - `power-dtt` (performance): not needed. Omarchy installs thermald with `--adaptive`; the MMIO power limits already follow the profile (balanced 42/55 W, performance 55/64 W).
  - `power-profile-sync`: needed. power-saver left asus-wmi and the SoC slider in `balanced` and the Xe GPU in `base`. Omarchy's power-profiles-daemon fork supports `--block-driver`. Installed (`power-profile-sync` step). Verified: power-saver → quiet / low-power / power_saving, PL1/PL2 30/35 W; performance → power-saver no longer snaps back.
  - `power-runtime-pm`: needed (all 9 devices at `on`). Installed (`runtime-pm` step). Idle 60 s before/after, screens on: package 0.50 → 0.45 W, psys 5.75 → 5.46 W, PC10 residency 55 % → 56 %. Small; within noise. Bluetooth keyboard still connected afterwards.
- **pacman hook broke every transaction:** installing a package failed with `hook /etc/pacman.d/hooks/65-zenbook-duo-omarchy-xe-sources.hook line 14: invalid option NetworkAccess`. The option came from burakgon's similar mac80211 hook, whose README says pacman 7.1 runs hooks without network. Arch's pacman `7.1.0.r9` only sandboxes downloads (`DisableSandbox*`, `DownloadUser`), so hooks already have network access and the option is unknown. Removed it from the hook; `install.sh` adds it back only if `libalpm.so` contains `NetworkAccess`.
- **Battery charge limit (`charge-limit`, optional):** ported from the owner's previous Zenbook S14 (Omarchy 4.5.0-3): 80% limit via `asus-wmi` `charge_control_end_threshold`, a bar button for a 24 h full charge, re-applied at boot and after resume. Checks first: `BAT0` has the threshold (was 100), Omarchy only reads the threshold (battery status), burakgon has no module (KDE has a setting), same Omarchy version so the plugin API (`BarIconButton`, `centerSectionRevealHeld`, `bar.run`, `broadcast`) is unchanged. Strings translated to English, plugin id `zenbook-duo.charge-limit`, boost end shown in the locale's short date format.
- **Screen scale couldn't be changed:** `omarchy hyprland monitor scaling 1.25` saved `scale = 1.25` on the eDP-1/eDP-2 lines of `monitors.lua`, but `zenbook-duo.lua` (loaded last, and re-run on every rotation) re-applied each panel with a hard-coded `scale = 2` and positions computed for scale 2 (`0x900`, `900x0`). Now `zenbook-duo.lua` reads each panel's scale from its one-line `hl.monitor` rule in `monitors.lua` (default 2) and computes positions from the logical size (`ceil(2880/scale)` × `ceil(1800/scale)`). Verified at 1.25: eDP-2 at `0x1440`, survives `hyprctl reload`.
- **`limine-menu` made optional:** showing the Limine menu (`quiet: no`, `timeout: 4`) is only needed for dual boot or picking snapshots, so it moved from `all` to the optional steps (`./install.sh limine-menu`).
- **`keyboard-intl` documented as an optional feature:** listed in the README with the other optional steps, in the install example and the status table, with usage and undo. The step now backs up an existing, different `~/.config/omarchy/keyboard-layouts`.

## 2026-11-23

- **xe sources timed out during an `omarchy update`** (linux-omarchy 7.2.15-1 → 7.2.15-4): the pacman hook's clone of `v7.2.15` from `git.kernel.org` hit the 600 s timeout (22:13:05 → 22:23:05), then the DKMS build retried it, and the stock `xe` was left for the new kernel. Cause: `git.kernel.org` advertises only `fetch=shallow wait-for-done`, without `filter`, so `--filter=blob:none` is silently ignored and the "few MB" sparse clone downloads the whole tree (104 MB after 4 min here, over a Tailscale exit node at ~140 ms RTT). `kernel.googlesource.com` and `github.com/gregkh/linux` both advertise `filter` and have the same `v7.2.15` tag. `build.sh` now clones from googlesource first, checks the commit against `git ls-remote` of kernel.org's `v<version>^{}`, and falls back to `git.kernel.org`. Test with a temporary `ZDX_CACHE`: 3.3 MB clone in 9 s, `--fetch` done in 150 s including a fresh omarchy-pkgs clone, 34 Omarchy patches applied, 19 MB of sources.
- **Rebuild for 7.2.15-4 after the fix:** with the exit node off, installed the new `build.sh` in `/usr/src`, ran `--fetch` (3.89 MB from googlesource; its "Sending approximately 5.57 GiB" line is only the server's estimate), `dkms install -k 7.2.15-4-omarchy` and `limine-update`. `make.log`: `checked against …/7.2.15-4-omarchy/kernel/drivers/gpu/drm/xe/xe.ko.zst: only the TCSS fix differs`. Installed as `updates/dkms/xe.ko.zst` with the `zenbook_duo_edp2_tcss` parameter. **Reboot check verified:** after rebooting on 7.2.15-4-omarchy, `zenbook_duo_edp2_tcss` reads `Y`, `xe` loads from `updates/dkms`, and there are no PHY B / Port B PLL / DDI BUF B errors in the kernel log (checked on 2026-11-23 and again on 2026-11-24). On 2026-11-24 the user powered on with the keyboard docked, then lifted it after boot, and eDP-2 came up fine.
- **DKMS modules for 7.2.15-4 are unsigned:** `Failed to sign module … sign-file: error while loading shared libraries: libcrypto.so.4`. The `sign-file` shipped in `linux-omarchy-headers` 7.2.15-4 links against OpenSSL 4, but the system has `openssl` 3.6.5, so neither `xe` nor `hid-asus` got signed (`modinfo -F signer` empty; on 7.2.15-1 both were signed with the "DKMS module signing key", `/var/lib/dkms/mok.key`). An Omarchy packaging issue, not this project's. **No effect today:** Secure Boot is disabled, `module.sig_enforce=N`, lockdown `[none]` (`CONFIG_LOCK_DOWN_KERNEL_FORCE_NONE=y`), so the kernel loads unsigned modules (it only marks itself tainted). **It matters if Secure Boot with signature enforcement is ever enabled:** the unsigned `xe` would be refused and the stock driver used, so re-sign once the headers' `sign-file` works again (`dkms install --force …`).
- **`hid-asus` keys verified:** the user tested the brightness and other Fn keys, the keyboard backlight and the mic-mute LED several times, and all work (the "key test pending" from 2026-11-17). Status set to ✅ in the README.

## 2026-11-30

- **Bar showed Bluetooth off after a hibernate:** after resuming from hibernation (07:07), the bar's Bluetooth icon was crossed out, and clicking it three times (three `rfkill unblock` in the journal at 07:07:33–42) changed nothing.
  - The radio itself was fine: `bluetoothctl show` → `Powered: yes`, a scan found devices, and bluetoothd had already tried to reconnect the Anker speaker at 07:07:26.
  - Kernel: on restore, `btintel_pcie` 7.2 does a function-level reset and `device_reprobe()`. `BT reprobe failed` is logged because probing is blocked until resume finishes. The deferred probe then succeeds, so a new `hci0` loads its firmware 0.5 s later. bluetoothd removed and re-added the adapter (`Battery Provider Manager destroyed/created`).
  - Bar: Quickshell 0.3.2 (`src/bluetooth/bluez.cpp`) creates a new adapter object on `InterfacesAdded`, takes the properties from that signal (`Powered: no`), and subscribes to `PropertiesChanged` only then, with no `GetAll` afterwards. The `Powered: yes` change that followed was lost. `omarchy-bluetooth-power on` found the adapter on and did nothing, so nothing corrected it.
  - Confirmed: a screenshot showed the crossed-out icon while the adapter was on; after `bluetoothctl power off; bluetoothctl power on` the icon was normal.
  - burakgon's repo has nothing on Bluetooth or hibernation.
  - Fix: the `bt-resume` step, a systemd-sleep hook that switches the new `hci0` off and on once after a resume in which it was replaced (detected by the inode of its sysfs directory). Tested as a user with a fake saved inode: replaced → switched off and on in 2.2 s, icon on; same inode → no change after 20 s; rfkill-blocked → left off. **Pending:** test after a real hibernate.
  - Upstream: the proper fix belongs in Quickshell (read the adapter's properties again after subscribing to `PropertiesChanged`).

## 2026-12-01

- **Both screens upside down after a resume:** with the Samsung 4K on HDMI-A-1 (keyboard docked, eDP-2 off), the top screen and the Samsung were both upside down after a suspend/resume. Hyprland showed transform 0 on both, as intended; nothing (Hyprland 0.56.2, aquamarine 0.15.1, kernel 7.2.15-4) had been updated.
  - Cause (`/sys/kernel/debug/dri/0/i915_display_info`): the HDMI output was on **pipe A**, whose primary plane still has the 180° rotation left by `boot-orientation`, and eDP-1 was on pipe B with rotation 0. The stale rotation belongs to the pipe, not to eDP-1. On resume Hyprland re-lit the outputs in another order and the two swapped pipes.
  - Fix: `zenbook-duo-rotate fix-pipes` turns every output off, turns eDP-1 on alone (with a runtime flag `edp1-only` that makes `zenbook-duo.lua` keep eDP-2 off for that moment), so it takes the first free pipe (A), then runs `hyprctl reload` to bring the others back. The daemon runs it 3 s after every resume (`PrepareForSleep false`) when more than one output is on. If eDP-2 was on, the kernel log is checked for port-B errors afterwards, as on undock.
  - Verified by hand: after `fix-pipes`, eDP-1 is on pipe A (rotation 180) and HDMI on pipe C (rotation 0), both upright. **Pending:** check after a real suspend/resume with the HDMI monitor connected.
  - Rejected alternative: drop the kernel parameter and go back to `transform = 2` on eDP-1 with the hardware cursor. Robust, but the disk password screen is upside down again; the user preferred keeping it upright.

## 2026-12-07

- **Disk password screen upside down again after updating to Omarchy 4.6.0** (kernel 7.3.6-11-omarchy, still booting with Limine). The kernel parameter was still on the command line.
  - Cause: Omarchy 4.6 replaced Plymouth with its own splash, sway 1.12 + Quickshell in the initramfs (`omarchy-splash` hook in `/etc/mkinitcpio.conf.d/omarchy_hooks.conf`, config `/usr/share/omarchy/default/splash/sway.conf`). sway calls `wlr_drm_connector_get_panel_orientation` and turns eDP-1 by 180° by default. The boot console's 180° plane rotation is still there (only the top screen was wrong, so eDP-1 kept pipe A), and the two cancel out.
  - Fix: build hook `zenbook-duo-splash`, added after `omarchy-splash` by `/etc/mkinitcpio.conf.d/zenbook-duo-splash.conf`. It writes the image's `/usr/lib/omarchy-splash/sway.conf` as Omarchy's file plus `output eDP-1 transform normal` (mkinitcpio's `add_file` overwrites). Omarchy's own files are not edited. Checked without root: HOOKS order ends `… resume zenbook-duo-splash`, `sway -C` accepts the config. `install.sh` now rebuilds with `omarchy-boot-rebuild` when it exists (Limine and the new systemd-boot).
  - First version broke the splash: after a reboot the LUKS prompt was the plain text one. The hook piped the config into `add_file -`, and since `omarchy-splash` had already put a `sway.conf` with the same mode there, `add_file` ran `cmp` on the pipe first, which used up the input: the image got an **empty** `sway.conf`, so sway never started the Quickshell prompt. Reproduced with mkinitcpio's own `add_file` on a fake BUILDROOT (0 bytes). Fixed by writing to a temporary file first. Checked with a full `mkinitcpio -g` build as user: the image's `sway.conf` is Omarchy's file plus the eDP-1 line, `sway -C` accepts it. The stub `add_file` used in the first check hid the bug.
  - **Verified** by the user after reinstalling and rebooting: the splash's password screen is upright on the top screen. Not checked: the splash's pointer, which may still be upside down (the hardware cursor plane is not rotated).
  - The Hyprland session and the greeter were not affected: Hyprland still uses transform 0 on eDP-1. `monitors.lua` still loads `zenbook-duo.lua`.
- **Removed the `charge-limit` step:** Omarchy 4.6 ships its own battery charge limit: `omarchy-battery-limit` (`on` / `off` / `once` / `toggle`) and a switch in the power panel. It goes through UPower (1.91.5) `EnableChargeThreshold`, which writes 80 to `BAT0/charge_control_end_threshold`. "Once" charges to 100% and turns the limit back on when the battery is full or unplugged, instead of our 24 h boost.
  - Before the switch, Omarchy showed the limit as `on` only because our service had written 80 to sysfs: UPower's `ChargeThresholdEnabled` was `false`. Ran `omarchy-battery-limit on` first (→ `true`, threshold 80), then removed the plugin, its `shell.json` entry and backup, the service, script, sudoers rule and `/var/lib/battery-charge-limit`.
  - Deleted from the repo: `files/battery/`, `files/systemd/battery-charge-limit.service`, `files/omarchy-plugin/`, the `install.sh` step and its README section (see commit `cba07a9` for the old version).
  - **Pending:** check that the threshold is still 80 after a suspend and a hibernate (the old service re-applied it after every resume because ASUS firmware may reset it). If it falls back to 100, the fix goes upstream to Omarchy.
