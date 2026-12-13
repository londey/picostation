# picostation

The hardware of a small retro games console: an RP2350 running the game, and
a Lattice ECP5 running the [pico_gs2](https://github.com/londey/pico_gs2) GPU,
out to HDMI. Its first game is [pico_racer2](https://github.com/londey/pico_racer2).

- [`docs/hardware-design.md`](docs/hardware-design.md): the main board's parts and why.
- [`hw/`](hw/): the board as code, in [atopile](https://github.com/atopile/atopile)
  (0.15.9), laid out in KiCad.

```sh
uv tool install atopile==0.15.9
cd hw && ato build
```
