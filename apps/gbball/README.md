# gbball

A ball the d-pad moves around a Game Boy screen. It is the example for the experimental
`--target gameboy`, which needs [RGBDS](https://rgbds.gbdev.io) on `PATH`.

```sh
blood build gbball.main --target gameboy -o gbball.gb
```

The build also writes `gbball.gb.asm` and `gbball.gb.sym`.

Supported: `u8`, `u16` and `bool` locals, fixed `[u8; N]` arrays, constant byte tables, loops, comparisons,
addition, subtraction, `&`, `|`, `^`, and calls with scalars and up to two arrays. Overflow and bounds checks stay on; a failed one halts
the program. Anything else, recursion included, fails the build. Hardware is reached through an `extern service` with
`gb_peek` and `gb_poke`, as `main.blood` shows.
