# ROMV — ROM / memory viewer

A small Husky Hunter BASIC utility (by Nicola Cowie) that displays a
hex + ASCII dump of paged memory, eight rows at a time, with keyboard
navigation by page and address.

- [`ROMV.BAS`](ROMV.BAS) — plain-ASCII source (editable, LOAD-able on the Hunter)
- [`ROMV.HBA`](ROMV.HBA) — tokenised binary (runs directly from DEMOS)

## What it shows

Each screen prints 8 lines. Every line is one 8-byte window:

```
PP:AAAA  b0 b1 b2 b3 b4 b5 b6 b7  ........
^page    ^bytes (hex)             ^ASCII (printable, else '.')
^addr
```

`PP` is the EPROM page (0–7) and `AAAA` is the 16-bit address. The 8 bytes
are read through the machine-code helper that `GOSUB 9000` POKEs into
RAM at `62981` (it page-switches, copies 8 bytes, and switches back).

## Keys

| Key | Action |
|-----|--------|
| `Enter` | next 8 lines (advance address by 64) |
| `p` | prompt for a new page (0–7) |
| `a` | prompt for a new address (0–65528) |
| `Esc` (code 31) | exit |

Any other key beeps.

## How to run

### On a real Hunter

- **Tokenised:** transfer `ROMV.HBA` and run it from DEMOS (the CP/M shell)
  directly — the `0xF1` magic byte marks it as a runnable tokenised program.
- **ASCII:** transfer `ROMV.BAS`, then `LOAD` / `RUN` it from BASIC.

Transfer uses the project's standard route (HCOM serial).


Note:  Unnumbered REM lines in the source are documentation only — they are skipped during tokenisation and do not appear in the runnable `.HBA`.
