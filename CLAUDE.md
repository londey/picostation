# picostation

The console's hardware: a main board with an RP2350B (the game) and a
Lattice ECP5 running pico_gs2 (the GPU), described in atopile and laid out in
KiCad. `docs/hardware-design.md` is the design and the reasons for each part;
read it before changing the board.

## Layout

- `hw/`: the atopile project. `main.ato` wires the blocks; `modules/*.ato`
  holds one file per block, `modules/interfaces.ato` the buses the standard
  library lacks (SDRAM, QSPI, SD, the ECP5's config port, pico_gs2's links).
  `layouts/default/` is the KiCad board atopile keeps in step.
- `docs/`: design notes.

## Commands

- `cd hw && ato build`: checks the design and updates the KiCad board. CI
  runs it. atopile is pinned to 0.15.9 (`ato.yaml`), the last open-source CLI
  release on PyPI; 0.16+ is a browser app.
- `ato create part --search <MPN>` adds a part from LCSC (needs `ato auth
  login`); `ato add atopile/<package>` adds one of atopile's packages.

## Conventions

- Every part and passive lives inside a block's module; `main.ato` only
  connects modules.
- Logic levels and rails carry voltage assertions (`assert x.voltage within
  3.3V +/- 5%`); passives need tolerances or nothing matches them.
- The GPU's interfaces come from pico_gs2's `docs/design/host-interface.md`
  and `board/top.sv`; when they disagree with this board, pico_gs2 wins.
- Markdown: one sentence per line.
