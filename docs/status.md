<!-- SPDX-License-Identifier: MIT -->
# Status

Every check ("rung"), its command, its count, and the commit and date it was measured (charter
methodology, "Documents"). This repository is the Python specification of the HuC6280: the
reference the Rust versions are compared with. The counts are taken from
[validation.md](validation.md) and [restart.md](restart.md) as they stand; on 2026-12-22 only
the quick suite and the collection counts were measured again (the rows that say so).

**The commits.** The history before `5cff9e8` was removed on 2026-11-21 (it held GPL-shaped
code, see restart.md and provenance.md), so the commits the rungs were measured at are no longer
on any branch. The rows say "the clean rewrite" for the judges restart.md records "after" the
rewrite of 2026-11-19 (measured on that tree, which `5cff9e8` then committed as one commit; the
later commits change scripts, fetching and documents, not the core), and give the original date
for the rest. The judges are emulator tier (detectors): no hardware-captured per-instruction
data exists for this chip and nothing here ran on a real console. "Matches MAME" is not "matches
the hardware".

## Rungs

| Rung | Command | Count | Commit, date |
| --- | --- | --- | --- |
| Quick suite | `pytest -m "not slow"` | 1,601 passed, 1 skipped (CPython 3.14 and PyPy 3.11) | the clean rewrite, 2026-11-19 |
| Quick suite, with the references fetched | `pytest -q -m "not slow"` | 1,601 passed, 1 skipped (no Mednafen traces), 466 deselected; CPython 3.14.4, a new clone and a new virtual environment, 87 s | `b7ec1b2`, 2026-12-22 (the same counts at `bee3eca`, 2026-12-02) |
| Quick suite, straight after cloning (nothing fetched) | `pytest -q -m "not slow"` | 869 passed, 728 skipped (corpora, manual and MAME source not fetched), 466 deselected; CPython 3.14.4, 3 s | `b7ec1b2`, 2026-12-22 |
| 0. Opcode map against Hudson's software manual (DOC) | `pytest tests/test_tables.py` | 234 defined opcodes and the 22 undefined ones | in the quick suite; first passed 2026-10-24 |
| 1. SingleStepTests `huc6280`, default (Mednafen's decimal formulas) | `python -I scripts/run_single_step.py` | 640,000 of 640,000; 1,552 counted as `decimal_formula`; every mask count as in validation.md | the clean rewrite, 2026-11-19 |
| 1. The same, `--formula mesen` (the corpus's own formula) | `python -I scripts/run_single_step.py --formula mesen` | 640,000 of 640,000, no decimal mask | the clean rewrite, 2026-11-19 |
| 1b. Rockwell 65C02 corpus, results only, both formulas | `python -I scripts/run_rockwell.py` | 2,089,891 of 2,089,891 on 209 shared opcodes (3,195 / 3,164 `decimal_formula`) | the clean rewrite, 2026-11-19 |
| 2. Dormann's 65C02 extended opcodes test, relocated | `pytest tests/dormann.py` (needs ca65: `CC65_DIR`) | success trap at `$5675` after 20,936,652 instructions | the clean rewrite, 2026-11-19 |
| 3. Directed tests (manufacturer and hardware-verified items) | `pytest tests/test_directed.py` | 137 cases collected from 85 test functions (`b7ec1b2`, 2026-12-22); it was 86 tests when the rung first passed | in the quick suite; first passed 2026-10-24 |
| 4. MAME 0.285 replay, six games | `python -I scripts/mame_trace.py GAME.7z --io --seconds 2`, then `scripts/mame_replay.py` | 21.0 million instructions, 0 register or MPR divergences; logs identical to the recorded ones | the clean rewrite, 2026-11-19 |
| 4b. Mednafen 1.32.1 replay, the same six games (closed box, `$EMU_TOOLS_GPL2`) | `python -I scripts/mednafen_trace.py` | 20.4 million instructions, 0 register or MPR divergences | not re-measured since 2026-10-24 |
| 5. srg320's VHDL under GHDL (closed box, `$EMU_TOOLS_GPL`) | `python -I scripts/build_referees.py huc6280-tb --oss DIR`; `scripts/run_vhdl.py --cases 30` | 7,554 cases (30 per opcode), report identical to the recorded one; the full run of 627,484 cases (2,500 per opcode) is from 2026-10-24 | the clean rewrite, 2026-11-19 |
| Downstream: pcengine-python's quick suite on this tree | its `pytest` by `PYTHONPATH` | 253 passed | the clean rewrite, 2026-11-19 |

## What has not been rerun, and why that is taken as safe

Rungs 1, 1b, 2, 4 and 5 were last run whole on 2026-11-19, and rung 4b and the full rung 5 on
2026-10-24. `git diff 5cff9e8 b7ec1b2 -- src tests` shows, besides one `SPDX-License-Identifier`
line a file: one docstring in `src/huc6280/_alu.py` (where the Mednafen patch lives), and in
`tests/dormann.py` cc65 found through `CC65_DIR`. No instruction, table or switch changed. The
quick suite, which runs a part of rungs 0 to 5 (not 4b: it has no traces here), was rerun at
`b7ec1b2`. That is an argument, not a rerun: the full rungs are owed at the next change to `src/`.

Shown able to fail: rung 2 only (a wrong `INC A` and swapped `RMB`/`SMB` stop Dormann's program
at its test cases 11 and 16, validation.md). No faults were put into this repository on purpose
for the other rungs; huc6280-rust's seeded faults exercise its own checks against this core, not
this core's checks.

## Upstream and downstream (2026-12-22)

- **Upstream.** 6502-python (the frame) is pinned at `58d6d32` (`pyproject.toml`). Its `main` is
  `e434b65`; between the two, its `src/` differs by licence header lines only, so nothing waits.
- **huc6280-rust** transcribes this repository at `684ec86`. Since `684ec86`, `src/` here has
  gained only the licence header lines (`bee3eca`): no behaviour waits to be carried.
- **pcengine-python** depends on this core at `03d1247` (its `pyproject.toml`); supergrafx-python
  and pcenginecd-python are built on that board.
- **Not pushed.** `main` is one commit ahead of the public repository: `b7ec1b2` (2026-12-18,
  "fetch_references: fetched files readable by all (0644)", one line in
  `scripts/fetch_references.py`). The documentation branch `docs-2026-12-22` is based on it.

## Owed

- **A release that can be installed by name.** `pyproject.toml` says 0.4.0 and CHANGELOG.md has
  the clean rewrite under "Unreleased", but the public repository has no tags (2026-12-22), so
  nothing can be installed as `@v0.4.0`. Tags are the author's call.
- The three scripts that parsed closed-box source (`compare_cycles.py`, `opcode_map.py`,
  `manual_table.py`) stop with a message; rewriting them from permitted sources or retiring them
  is undecided (provenance.md, "For review").
- The MiSTer VHDL is still fetched here for rung 5; provenance.md records that it is to move to
  a tool repository as Mednafen's build did.
- Open questions about the chip, each with what would settle it: restart.md, "Open".
