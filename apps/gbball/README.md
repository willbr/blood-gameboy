# gbball

A ball the d-pad moves around a Game Boy screen. It is the example for the experimental
`--target gameboy`, which needs [RGBDS](https://rgbds.gbdev.io) on `PATH`.

```sh
blood build gbball.main --target gameboy -o gbball.gb
```

The build also writes `gbball.gb.asm` and `gbball.gb.sym`.

Supported: `u8`, `u16` and `bool`, structs, tuples and fixed arrays of these and of each other, constants of any
of them, loops, comparisons, addition, subtraction, multiplication, division, remainder, shifts, `&`, `|`, `^`,
`!`, `rotate_left` and `rotate_right` on bytes, `to_u8` and `to_u16`, and calls, with `mut` parameters and returned
structs. Overflow, bounds, shift and divisor checks stay on; a failed one halts the program with 1, 2, 3 or 4 in
`hTrap`. Anything else, recursion, enums and signed numbers included, fails the build. Hardware is reached through an
`extern service` with `gb_peek` and `gb_poke`, as `main.blood` shows.

A `u64`, which every index is, keeps 16 bits: a sum, difference or product of `u64`s that needs more halts the program as
an overflow, where another target would carry on.

The same service turns on interrupts: `gb_on_vblank`, `gb_on_stat`, `gb_on_timer`, `gb_on_serial` and
`gb_on_joypad` each take the `@c_symbol` address of a `@c_fn` with no parameters, one handler to an interrupt.
`gb_wait` sleeps until a handler has run, and returns at once if one has since the last wait. A handler
cannot interrupt another. It shares data with the program through memory, where only a single byte is sure to be read or
written whole.
