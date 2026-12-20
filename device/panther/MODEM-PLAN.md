<!-- SPDX-License-Identifier: MIT -->
# Modem plan (panther / gs201): the Pixel 7 Pro's S5300 on the Pixel 7

Status (2026-12-20): **M0, M2 and M3 passed: the modem boots to ONLINE.**
This plan takes the Pixel 7 Pro's stages (`device/cheetah/MODEM-PLAN.md`) to
the Pixel 7 and says what differs. With the board file's modem node
(linux-omamobile, `gs201-panther: add the modem node, disabled`), the
`modem-cpif-test` overlay, the 7 Pro's `omamobile-modem` and
`tools/phone-provision -d panther`, the CP reached ONLINE in 9 s over a
Gen3 x2 link, with no UFS error-handler pass and the six NV partitions
unchanged (section 5). Not run yet: M4 (SIT, the SIM) and M5 (the network).
The device package doesn't ship the modem policy yet (section 2), so the
stack is started by hand.

## 1. Same as the Pixel 7 Pro (checked offline)

| Item | Evidence |
|---|---|
| Stock's modem fragment (`fragment@modemif`: `cpif`, `cp_shmem`) | identical, 472 lines, to the 7 Pro's in the same factory image (`CP3A.261005.002.A1`), board 0x30406 against 0x30306, with phandles masked |
| The `s5100_*` pin groups (the control lines' pin states) | identical, 576 lines |
| PCIe GEN4A_0, its PHY and the HSI1 pin controller | in `gs201.dtsi`, shared by every gs201 board |
| The board file's modem node | the 7 Pro's and the 7a's, unchanged (eleven lines on `gph0`, `gph1`, `gpa0`, `gpa8` 2-4; three memory regions); no conflict with the Pixel 7's other `gpa8` lines (1, 5, 6) |
| The overlays (`modem-link-test`, `modem-cpif-test`, `modem-cpif-pktproc`) | the 7 Pro's, unchanged: they describe the SoC and stock's cpif values, which are the same |
| The vendor chroot | `tools/extract-vendor-chroot -p modem -d panther` reads this phone's own image: 1335 files, 20 MB (2026-12-20, offline) |

## 2. Different from the Pixel 7 Pro

1. **The board id** passed to the modem's firmware is this phone's
   `androidboot.cdt_hwid` (0x30406 family), which `tools/phone-provision`
   reads from `/proc/bootconfig`. Without the right one the 7 Pro's main
   firmware hung after INIT_END (cheetah M4.1h).
2. **No device package support yet:** omamobile-device-panther doesn't
   provide `omamobile-modem-policy`, which `omamobile-modem` depends on. The
   7 Pro's policy is two modprobe files (`pcie_gs201_cp`; `cpif` and
   `shm_ipc` blacklisted, so only the guarded start loads them) and the boot
   target's wants link. These runs used a local build with the two files and
   the `provides`, and no wants link: every start was by hand.
3. **The network:** the 7 Pro passed on a Verizon-network SIM only; this
   phone's SIM is on another network, so IMS, the APNs and VoLTE are new
   ground at M5.

## 3. Rules

- **Never write** `modem_a`, `modem_b`, `efs`, `efs_backup`, `modem_userdata`
  or `persist` from Linux; the storage guard keeps them read-only, and every
  stage checks them unchanged against a fresh read-only backup
  (`tools/nv-backup`) taken before M0.
- **Never touch the modem's BARs from userspace** (a BAR0 read with the link
  down hung the 7 Pro's SoC, cheetah M4.1h).
- **Slot B needs at least 2 retries** before any boot that loads a modem
  overlay: a hang costs a forced restart. Refill them with fastboot and
  `bin/omamobile flash` first.
- One stage per boot; the owner present and asked before every boot.

## 4. Stages (the 7 Pro's, in order)

- **M0, read-only:** partitions unchanged against the backup, the memory map,
  the CP lines on ALIVE / FAR_ALIVE (cheetah M0.1-M0.4).
- **M2, the link** (`modem-link-test`): bind, power only, Gen1 link, the
  endpoint ID, everything off; the UFS counters before and after (cheetah M2,
  M2.5: a modem power-off was followed by one recovered UFS error-handler
  pass on the 7 Pro).
- **M3, CPIF** (`modem-cpif-test`, then `modem-cpif-pktproc`): the boot image
  by the ROM, the main firmware to ONLINE (cheetah M3.3-M3.4).
- **M4, IPC:** `omamobile-sitd` answers, the SIM state read (cheetah M4.1).
- **M5, the network:** registration, data, texts and calls on this phone's
  SIM, one at a time.

Each stage's record goes in [NOTES](NOTES.md) and here, as the 7 Pro's did.

## 5. Results

Kernel `7.3.0-rc6-omamobile-push1-ge0de8cfadd48`: a local build, `omamobile`
at `59e340b49` plus open pull requests (kernel #181 among them) and the
modem node; the default overlays plus the stage's modem overlay. Packages:
omamobile-modem 0.1.29, omamobile-gnss 0.2.13. The baseline for every
`tools/nv-backup --check` is a read-only backup taken the same day.

**Before M0 (2026-12-20).** `--check` against the 2026-10-27 backup:
`modem_a` and `modem_b` the same; `efs`, `efs_backup`, `modem_userdata` and
`persist` different, from the stock recovery boot of 2026-11-05 (the slot B
fallback in SUSPEND-PLAN Z2k). A block compare showed one new F2FS checkpoint
and the root inode's node block on each F2FS partition, and the superblock,
one descriptor block and the journal on `persist`: a mount and a clean
unmount, no file data. A fresh backup became the baseline.

**M0 (read-only): passed.** M0.1: all six `SAME`, each `ro=1` and not
mounted. M0.2: `e8000000-e9ffffff`, `ea400000-eabfffff` and
`f6200000-f6200fff` reserved. M0.3: `gpa0-2/3` and `gpa8-2/4` inputs, low,
`PUD` 0x1; `gpa8-3` input, low, `PUD` 0x3, as on the 7 Pro. M0.4 (on the M2
boot): `gph0-0..5`, `gph1-0..3` and `gph1-6` inputs, low, `PUD` 0x1;
`gph1-4` (eSE reset) an output driven low and `gph1-5` (NFC reset) one driven
high, as the bootloader left them. M0.5: the udev rule that sets the six
read-only, in place.

**M2 (`modem-link-test`): passed.** M2.0: "2 lanes, steps enabled", the PHY
isolated, every line 0. A 60 s direct-read baseline on UFS with the modem
off: no error-handler pass, every counter 0. M2.1: the five ap2cp outputs to
1, and `cp2ap-wakeup` to 1 19 ms after the power-on sequence; after `cp_off`
the outputs back to 0 (`pda-active` stays 1, as stock leaves it). M2.2-M2.4:
"DBI ID 0xa5a5144d", "link up: Gen1 x1 (target Gen1), try 1", LTSSM 0x11,
"secure ATU SMC: 0x0", "endpoint 144d:a5a5 class 000000", then "PHY isolated
(PMU 0x3ec0 = 0x0)" and everything off. No UFS error-handler pass at any
power-off here, unlike the 7 Pro's M2.5 (no read load during these steps).
After: all six `SAME`.

**M3 (`modem-cpif-test`, `omamobile-modem`): passed.** `systemctl start
omamobile-modem-inhibit omamobile-modem`: cbd "Complete normal bootup",
rfsd "Modem is ONLINE", cpif "s5300->state changed (BOOTING -> ONLINE)",
9 s after the start; the link at Gen3 x2 (target Gen3), `faults: 0x0`;
twelve `/dev/umts_*`; no UFS error-handler pass, no oops, no failed unit.
With the modem up, all six `SAME`: rfsd serves the NV from RAM copies.
