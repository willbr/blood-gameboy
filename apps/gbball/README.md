# gbball

A ball the d-pad moves around a Game Boy screen. It is the example for the experimental
`--target gameboy`, which needs [RGBDS](https://rgbds.gbdev.io) on `PATH`.

```sh
blood build gbball.main --target gameboy -o gbball.gb
```

The build also writes `gbball.gb.asm` and `gbball.gb.sym`.

Supported: `u8`, `u16` and `bool` locals, fixed `[u8; N]` arrays, constant byte tables, loops, comparisons,
addition, subtraction, multiplication, shifts, `&`, `|`, `^`, `rotate_left` and `rotate_right` on bytes,
`to_u8` and `to_u16`, and calls with scalars and up to two arrays. Overflow, bounds and shift checks stay on; a failed one
halts the program with 1, 2 or 3 in `hTrap`. Anything else, division and recursion included, fails the build. Hardware is
reached through an `extern service` with `gb_peek` and `gb_poke`, as `main.blood` shows.
