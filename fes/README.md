# FES port

This repository builds Time Pilot (arcade) for the FES DE25 against the FES MiSTer shell
(fes-system/fes ADR 0011). Upstream: https://github.com/MiSTer-devel/Arcade-TimePilot_MiSTer. Port work is on `fes`. Port files live under `fes/`; every edit to
an upstream file is marked `FES:` with its reason.

## Not a plain fork

Upstream's history holds Time Pilot's game ROMs as source files, and builds made with
them. `master` here is upstream's history without those files, without upstream's
built cores (`releases/*.rbf`) and without `7za.exe`, rewritten by `fes/mirror.sh`:
the same commits, authors and dates under new ids, each ending with the id of
the upstream commit it came from. Commits on `fes` from before the rewrite end
with their old id.

## Changes from upstream

- `rtl/ram_rom/spram.sv` and `rtl/ram_rom/dpram_dc.sv` are new inferred RAMs
  under GPL-3.0-or-later. Upstream's VHDL files carry no licence, and
  `dpram_dc` wraps an Altera RAM mode that the Agilex 5 does not have. Both
  ports use one clock, as every instance here does.
  `dpram_dc_2w`, in the same file, is for a RAM written from both ports: it
  leaves a read of a word that the other port is writing undefined, as
  upstream's settings did, so that Quartus Pro can use block RAM.
- `rtl/jtframe_frac_cen.v` is jotego's current file, under GPL-3.0-or-later.
  Upstream's older copy carries no licence.
- The "60Hz Adjust" option is gone, with its PLL retuning. It slowed the game
  by about 1% for screens that need exactly 60 Hz. FES shows the native rate.
- `Arcade-TimePilot.sv` takes emu's ports from `sys/emu_ports.vh`, as newer
  upstream cores do. Upstream lists an older set by hand.
- `Arcade-TimePilot.sv`, `rtl/TimePilot_CPU.sv`, `rtl/TimePilot_SND.sv` and
  `rtl/hiscore.v` declare a few signals before their first use, because Quartus
  Pro refuses or mistypes them otherwise.
- `rtl/cpu/T80/T80.vhd` spells out a nine-bit mask that upstream wrote with
  four bits, and `T80s.vhd` instantiates with `entity work.T80`.
- `rtl/custom/k503.sv` defines `MISTER_K503` itself. Upstream sets it in the
  project file, whose macros the FES build does not take, and without it the
  sprite logic is clocked by a pixel counter bit.
- Pad: fire is the bottom button (A). Coin is R, and Start and Select start one
  and two players.

The FES shell supplies `arcade_video`, `arcade_sync_fix` and `screen_rotate`,
and FES turns the picture itself, so upstream's `sys/` versions and its DDR3
framebuffer are not built.

High scores are not saved on FES yet. ROM sets are never part of this
repository; the player supplies them.
