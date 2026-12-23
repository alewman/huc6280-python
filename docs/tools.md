<!-- SPDX-License-Identifier: MIT -->
# What is fetched, and the scripts

> Moved from the README on 2026-12-22 (its sections "What is fetched", "Scripts" and the list of
> checks in its status paragraph), with the corrections listed at the end. The counts of each
> check are in [status.md](status.md); what each compares is in [validation.md](validation.md).

## What is fetched

Nothing third-party is committed. `scripts/fetch_references.py` rebuilds the git-ignored
`reference/` directory from two lists, every entry pinned by SHA-256 or by a full commit SHA:

- `scripts/pinned_files.json` (10 files): Hudson's hardware, software and PSG manuals, Charles
  MacDonald's pcetech and SuperGrafx notes and a memory map (all as mirrored in the MiSTer
  TurboGrafx16 repository), Shu's CPU page, Chris Covell's CPU Test and its page, and a GHDL
  bundle (oss-cad-suite, about 750 MB, the one entry of kind "tool").
- `scripts/pinned_repos.json` (7 repositories, sparse where large): SingleStepTests `huc6280`
  and `65x02` (MIT), MAME 0.285's source (the BSD-3-Clause `h6280` files are read; the drivers
  are GPL-2.0+), ares (ISC), the MiSTer TurboGrafx16 VHDL with its timing captures (unlicensed:
  run only, never read, never committed), the HuC assembler, and Klaus Dormann's 65C02 tests
  (GPL-3.0: built and run).

Not fetched since 2026-11-24 and 2026-11-25: Mesen2, the two Beetle PCE ports, Geargrafx and
Mednafen's source. They are closed boxes, run from tool repositories outside this one
([provenance.md](provenance.md), "Closed-box sources removed"). The MiSTer VHDL is the one
closed-box source still fetched here; provenance.md records that it is to move too.

```sh
python -I scripts/fetch_references.py --no-tools   # everything but the tool download (~200 MB)
python -I scripts/fetch_references.py --verify     # check what is present; fetches nothing
python -I scripts/build_referees.py huc6280-vhdl --oss /path/to/oss-cad-suite
```

They need `git` and `curl`; `7z` for games kept as `.7z`; `ca65` and `ld65` from cc65 2.19 for
Dormann's test (`CC65_DIR`, or on the PATH). No sudo. Run anything that reads `reference/` with
`python -I`. Traces go in `tests/mame_traces/` (git-ignored); never commit ROMs, traces or
fetched files.

## The checks, by rung

The README's test table groups these; the project's own name for each is a numbered "rung".

- 0: the opcode map against Hudson's software manual (234 opcodes);
- 1: SingleStepTests `huc6280`, 640,000 of 640,000 cases (emulator tier, masks counted; exact
  with `decimal_formula = "mesen"`, the corpus's own decimal formula, and 1,552 decimal cases
  counted in the default, Mednafen's:
  [issue 0004](issues/0004-decimal-adc-sbc-mednafen-formulas.md));
- 1b: the Rockwell 65C02 corpus, results only, 2,089,891 cases on 209 shared opcodes;
- 2: Dormann's 65C02 extended opcodes test, relocated, to its success trap;
- 3: directed tests for the hardware-verified and manufacturer-tier quirks;
- 4: MAME 0.285 replay of six games, 21.0 million instructions, no register divergence;
- 4b: the same six games against Mednafen 1.32.1, 20.4 million instructions, no divergence;
- 5: srg320's VHDL core under GHDL, 627,484 cases, as a third opinion on the bus.

```sh
python -m venv .venv && .venv/bin/pip install -e '.[dev]'
.venv/bin/python -m pytest -m "not slow"           # the quick loop
python -I scripts/run_single_step.py               # rung 1, whole (PyPy: minutes)
python -I scripts/run_rockwell.py                  # rung 1b, whole
python -I scripts/mame_trace.py GAME.7z --io --seconds 2 && python -I scripts/mame_replay.py tests/mame_traces/GAME
```

## Scripts

| Script | What |
| --- | --- |
| `fetch_references.py` | fetch and verify the pinned files and repositories |
| `build_referees.py` | analyse srg320's HUC6280 VHDL with GHDL; build the testbench kept in emu-tools-gpl |
| `sst_reader.py` | read SingleStepTests huc6280's binary files |
| `survey_sst.py` | cycle counts and bus shapes per opcode in the corpus |
| `run_single_step.py`, `run_rockwell.py` | rungs 1 and 1b over every case, a process per chunk |
| `dormann_to_ca65.py`, `run_dormann.py` | rung 2: translate Dormann's test for ca65, relocated; build and run it |
| `mame_trace.py` | the MAME per-instruction trace and hardware-page read log, and a screen capture |
| `mame_replay.py` | rung 4: replay a MAME trace through the core |
| `build_mednafen.py`, `mednafen_trace.py` | rung 4b: run emu-tools-gpl2's build of the traced Mednafen 1.32.1; record its trace of a HuCard |
| `decimal_tables.py` | record the two decimal `ADC`/`SBC` result tables closed box and check the core against them |
| `run_vhdl.py` | rung 5: SingleStepTests cases through srg320's VHDL under GHDL |
| `emu_tools.py` | find a tool at its documented path under `EMU_TOOLS`, `EMU_TOOLS_GPL` or `EMU_TOOLS_GPL2` |
| `compare_cycles.py`, `opcode_map.py`, `manual_table.py` | **stopped.** They printed four emulators' cycle tables, the opcode grid, and the manual's table compared (docs/timing.md keeps the output of 2026-10-23), by parsing closed-box source that is no longer fetched; each now exits with a message |
| `validation/vanish_rom.py`, `vanish_vhdl.py`, `mednafen_votes.py` | the closed-box probes of [restart.md](restart.md) |

The tools kept outside this repository (the Mednafen build and its trace patch, the VHDL
testbenches, the Mesen2 probe) are found through one environment variable per tool repository;
the README's licence section gives each path.

## Corrections made in the move (2026-12-22)

- The README said 11 repositories were fetched, among them Mesen2, the Beetle ports, Geargrafx
  and "Mednafen's source". `scripts/pinned_repos.json` at `b7ec1b2` has 7, and
  `pinned_files.json` no longer has the Mednafen tarball (commits `234b10a` of 2026-11-24 and
  `684ec86` of 2026-11-25).
- `compare_cycles.py`, `opcode_map.py` and `manual_table.py` were listed as working. Run on
  2026-12-22 at `b7ec1b2`, each exits with "closed-box source, not fetched since 2026-11-24".
  So `pdftotext`, which the README asked for on `manual_table.py`'s account, is not needed.
- The README's install line named the tag `v0.4.0`. The public repository has no tags
  (`git ls-remote --tags origin` prints nothing, 2026-12-22; the tags went with the history
  reset of 2026-11-21), so that command fails. Install from a clone, or by commit.
- Scripts added since the table was written are listed.
