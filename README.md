<!-- SPDX-License-Identifier: MIT -->
# huc6280-python

> **Lineage:** 6502-python (its frame) → **huc6280-python** → huc6280-rust → huc6280-rust-fast ·
> pcengine-python pins it · fixes start in huc6280-python and flow down by merges ·
> [family charter](https://github.com/alewman/emulator-lineage/blob/main/docs/charter.md)

The Hudson Soft HuC6280 is the 8-bit processor of NEC's PC Engine (1987), sold abroad as the
TurboGrafx-16, and of the SuperGrafx and the CD-ROM add-ons: a CMOS 6502 relative with a memory
mapper that reaches 2 MB, block-copy instructions and a clock that a program switches between
1.79 and 7.16 MHz. This repository is that processor in plain Python, as a reference: each
instruction is one ordinary method, and every bus cycle the chip makes is one call to the host,
in order. The family's other HuC6280 work is built from it, so it is written to be read and
checked, not to be fast.

**Choose this repository** to learn how the HuC6280 works, to step through a game's code with a
debugger, or to build a machine in Python. For a Rust program use
[huc6280-rust](https://github.com/alewman/huc6280-rust); for the whole console, not only its
CPU, [pcengine-python](https://github.com/alewman/pcengine-python).

## What works, and what does not

**Works.** All 234 defined opcodes and the 22 undefined ones, the eight mapping registers, the
T flag, decimal mode, the block transfers, the clock switch, reset, NMI and the three maskable
interrupt lines (IRQ1, IRQ2 and the timer's) with their disable register. The host sees every
cycle as a read, a write or an idle call. Around the core sit a debugger, a disassembler, state
capture, a trace format and a small host that runs a game card ("HuCard") image without a
console (`python -m huc6280 GAME.pce`).

**Not here.** The chip's other on-die parts: the timer and the interrupt registers' addresses
belong to the machine that embeds this core (pcengine-python), and the sound generator is
[huc6280-psg-python](https://github.com/alewman/huc6280-psg-python). Nor the video chips, the CD
drive, or anything finer than a whole CPU cycle.

**Not known.** Nothing here was run on a real console, and no per-instruction capture from a
real HuC6280 or model traced from its die was found (searched 2026-10-23). The large checks
below come from other emulators, which can show a disagreement but cannot say who is right.
Where sources disagree or are silent the core takes the best-supported reading as a named
default, ten of them switches: where idle cycles fall, whether an interrupt entry takes 7 or 8
cycles, decimal arithmetic on invalid digits, what a speed change costs
([docs/undocumented-behavior.md](docs/undocumented-behavior.md)). In 16 of 12,500 block-transfer
test cases the final registers or memory differ from the corpus for a reason not found. Version
0.4.0 with later work unreleased; not on PyPI; the API may change.

## A short example

```console
git clone https://github.com/alewman/huc6280-python && cd huc6280-python
python -m venv .venv && .venv/bin/pip install -e '.[dev]'   # Python 3.11+, CPython or PyPy
```

```python
from huc6280 import HuC6280

memory = bytearray(0x200000)  # the 21-bit physical address space, 2 MB
cpu = HuC6280(memory.__getitem__, memory.__setitem__)  # read_byte, write_byte
# LDA #$F8; TAM #$02 (map page $F8 at $2000-$3FFF); LDA #$2A; STA $2010
memory[0x0200:0x0209] = bytes((0xA9, 0xF8, 0x53, 0x02, 0xA9, 0x2A, 0x8D, 0x10, 0x20))
cpu.pc = 0x0200
assert [cpu.step() for _ in range(4)] == [2, 5, 2, 5]  # cycles of each instruction
assert cpu.mpr[1] == 0xF8 and cpu.physical(0x2010) == 0x1F0010
assert memory[0x1F0010] == 0x2A
```

The host owns the memory; `step()` runs one instruction and calls the host once for each cycle
it returns. A program's 16-bit addresses pass through the mapping registers (`cpu.mpr`), so the
host sees 21-bit physical addresses: here `$2010` reaches `$1F0010`, where a PC Engine keeps its
RAM. An optional third function receives the idle cycles ([docs/start-here.md](docs/start-here.md)).
pip fetches the one dependency, 6502-python, from GitHub.

## How it is tested, and what each test proves

A test is only as good as the place its expected answers came from, so each is named with it.

| Test | Its answers came from | Passing shows | It cannot show |
| --- | --- | --- | --- |
| Opcode table (`tests/test_tables.py`) | Hudson's software and hardware manuals (DOC) | mnemonic, addressing mode, length and base cycle count of all 234 defined opcodes are the manual's | bus order; that the scanned manual is right (one known error) |
| SingleStepTests `huc6280`: 2,500 cases for each of 256 opcodes, 640,000 | another emulator, Mesen, which generated them | this core and Mesen agree on registers, mapping, memory and every recorded bus cycle, apart from counted exceptions | that either matches the chip; interrupts, the timer; most block transfers are cut off at 500 cycles |
| SingleStepTests `65x02`, Rockwell 65C02 set: 2,089,891 cases on the 209 opcodes the chips share | another emulator, for a different chip | the shared instructions give the 65C02's results | cycles (the HuC6280's differ), the Hudson opcodes |
| Klaus Dormann's 65C02 extended opcodes test, relocated | its author, from the 65C02's documented behaviour | it reaches its success point after 20,936,652 instructions | the Hudson opcodes, `ROR`, cycle counts |
| Directed tests (`tests/test_directed.py`, 137 cases) | Hudson's manuals and Charles MacDonald's hardware notes, whose author says he tested on a console | the code does what those statements say | that the statements are complete |
| Six games replayed against MAME 0.285 (21.0 million instructions) and Mednafen 1.32.1 (20.4 million) | two emulators, run without reading the second's source | no register or mapping difference after any instruction | timing inside an instruction; the games use little decimal mode |
| srg320's HuC6280 written in VHDL, simulated: 627,484 cases | a hand-written hardware description, not traced from the die | addresses, data and direction agree except in four named places | which is right where they differ; its idle cycles fall elsewhere than Mesen's in most opcodes |

Every row gave the result shown; [docs/validation.md](docs/validation.md) counts the exceptions.
The large runs were last made in full on 2026-11-19 (the Mednafen replay and the full VHDL run
on 2026-10-24); since then `src/` has changed only by licence header lines and one docstring.
The quick suite, which has short forms of most rows, gave 1,601 passed, 1 skipped at commit
`b7ec1b2` on 2026-12-22 with the test files fetched, and 869 passed, 728 skipped straight after
cloning. Dormann's test was shown able to fail (two faults put in on purpose both stopped it);
the other rows have no such record. [docs/status.md](docs/status.md) has every command and count.

```console
.venv/bin/python -m pytest -m "not slow"                    # the quick loop: seconds after cloning
.venv/bin/python -I scripts/fetch_references.py --no-tools  # manuals and test corpora
.venv/bin/python -I scripts/run_single_step.py              # all 640,000 cases (minutes on PyPy)
```

The game replays need MAME 0.285 and game images the reader supplies; the Mednafen and VHDL
checks need tools kept outside this repository ([docs/tools.md](docs/tools.md)). Continuous
integration runs the quick loop without fetched files, and the lint, on PyPy 3.11.

## Where it sits in the family

This is one of a family of emulators that keeps three versions of each part. The Python one
(this) is the specification, where hardware behaviour is defined and corrected;
[huc6280-rust](https://github.com/alewman/huc6280-rust) transcribes it line by line and must
match it on every bus cycle; [huc6280-rust-fast](https://github.com/alewman/huc6280-rust-fast)
makes that faster without changing a cycle. A bug found in a Rust version is reported here,
fixed here, and carried down by merges. This core builds on the 65xx frame of
[6502-python](https://github.com/alewman/6502-python) at commit `58d6d32`;
[pcengine-python](https://github.com/alewman/pcengine-python), and through it supergrafx-python
and pcenginecd-python, depends on this core at commit `03d1247`.

## More to read

- [docs/start-here.md](docs/start-here.md): the chip, and the contract between core and host.
- [docs/timing.md](docs/timing.md), [docs/undocumented-behavior.md](docs/undocumented-behavior.md):
  cycle counts, bus shapes, every quirk and contradiction with its evidence.
- [docs/validation.md](docs/validation.md), [docs/status.md](docs/status.md),
  [docs/provenance.md](docs/provenance.md): what is checked, the counts, where behaviour came from.
- [docs/tools.md](docs/tools.md): what is fetched and what each script does.
  [docs/README.md](docs/README.md) indexes the rest, history included;
  [CHANGELOG.md](CHANGELOG.md) lists the releases.

## Licence and credits

MIT licensed ([LICENSE](LICENSE)). Nothing third-party is committed: manuals, test corpora and
source trees are fetched by script; never commit ROMs, traces or fetched files.

The behaviour comes from Hudson Soft's HuC6280 hardware and software manuals, Charles
MacDonald's *TurboGrafx-16 Hardware Notes* (pcetech), Shu's CPU page and the records of
SingleStepTests `huc6280`. The checks are SingleStepTests `huc6280` and `65x02` (MIT), Klaus
Dormann's 65C02 extended opcodes test (GPL-3.0: fetched, converted and run as a program), Chris
Covell's CPU Test (no licence stated; fetched) and the emulators below.

The GPL tools this work used (the Mednafen trace patch, the testbenches for srg320's VHDL and
the Mesen2 driver) left the repository on 2026-11-21 and are found at their documented paths
under one variable per tool repository (emu-tools `docs/contract.md`, section 5): the patch at
`$EMU_TOOLS_GPL2/tools/mednafen/patches/mednafen-trace.patch` (GPL-2.0-only), the testbenches
at `$EMU_TOOLS_GPL/tools/huc6280-python/huc6280_vhdl/` and the Mesen2 probe at
`$EMU_TOOLS_GPL/tools/huc6280-python/vanish_probe.py` (docs/provenance.md). The GPL
emulators named in these documents (Mesen2, Mednafen) and srg320's MiSTer VHDL (unlicensed: run
only, fetched at the pin, never committed) are **run as closed boxes only and their source is
not read** (docs/restart.md): their outputs are detectors and, where marked, closed-box
measurements; none of their code is in this repository (checked with pcengine-python's
`scripts/provenance_check.py`). MAME's BSD-3-Clause CPU and cartridge files and ares (ISC) are
read and cited; the one piece ported from MAME, the harness's HuCard mirroring, carries its
notice ([NOTICE.md](NOTICE.md)). Every source of the core and its provenance:
[docs/provenance.md](docs/provenance.md).
