# AVR DIO Driver Skeleton

Bare project for the `MDIO` digital I/O driver: the driver files and a `Main.c`
with an empty main loop, ready to be filled in. Kept as the starting point for
the AVR projects that use this driver.

## Structure

- `Main.c` — empty `while (1)` loop.
- `MDIO_Interface.h` — the driver's public API (pin/port set, get, toggle, init).
- `MDIO_Config.h`, `MDIO_Private.h` — configuration and register-level helpers.
- `MDIO_Program.c` — the implementation.
- `BIT_MATH.h`, `STD_Types.h` — bit macros and fixed-width typedefs.
- `*.gch` — precompiled headers left over from a build; safe to delete.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.

## Build and run

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -I. -o main.elf Main.c MDIO_Program.c
```

Add the application code in `Main.c`; nothing runs as it stands.

## License

MIT, see [LICENSE](LICENSE).
