<!-- SPDX-License-Identifier: MIT -->
# Modem plan (panther / gs201): the Pixel 7 Pro's S5300 on the Pixel 7

Status (2026-12-20): **nothing has run on the phone yet.** This plan takes
the Pixel 7 Pro's stages (`device/cheetah/MODEM-PLAN.md`) to the Pixel 7 and
says what differs. The kernel side is a pull request to come
(`gs201-panther: add the modem node, disabled`), and this branch adds the
bring-up overlays and the vendor chroot's `-d panther`.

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
2. **No device package support yet:** omamobile-device-panther starts no
   `omamobile-modem-boot.target`, so every stage is run by hand.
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
