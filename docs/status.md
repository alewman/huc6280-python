<!-- SPDX-License-Identifier: MIT -->
# Status

Every rung, its command, its count, and the commit and date it was measured (charter
methodology, "Documents"). Tier: `x-python`, the reference for the HuC6280 core. The numbers
are taken from [validation.md](validation.md) and [restart.md](restart.md) as they stand; this
file re-measures nothing except the quick suite (the last row).

**The commits.** The history before `5cff9e8` was removed on 2026-11-21 (it held GPL-shaped
code, see restart.md and provenance.md), so the commits the rungs were measured at are no longer
on any branch. The rows say "the clean rewrite" for the judges restart.md records "after" the
rewrite of 2026-11-19 (measured on that tree, which `5cff9e8` then committed as one commit; the
later commits change scripts, fetching and documents, not `src/`), and give the original date for
the rest. The judges are emulator tier (detectors): no hardware-captured per-instruction data
exists for this chip and nothing here ran on a real console. "Matches MAME" is not "matches the
hardware".

## Rungs

| Rung | Command | Count | Commit, date |
| --- | --- | --- | --- |
| Quick suite | `pytest -m "not slow"` | 1,601 passed, 1 skipped (CPython 3.14 and PyPy 3.11) | the clean rewrite, 2026-11-19 |
| Quick suite, today | `pytest -q -m "not slow"` | 1,601 passed, 1 skipped (no Mednafen traces), 466 deselected; CPython 3.14.4, the repository's `.venv` | `bee3eca` (the SPDX headers; `src/` as at `5cff9e8` but one docstring path), 2026-12-02 |
| 0. Opcode map against Hudson's software manual (DOC) | `pytest tests/test_tables.py` | 234 defined opcodes and the 22 undefined ones | in the quick suite; first passed 2026-10-24 |
| 1. SingleStepTests `huc6280`, default (Mednafen's decimal formulas) | `python -I scripts/run_single_step.py` | 640,000 of 640,000; 1,552 counted as `decimal_formula`; every mask count as in validation.md | the clean rewrite, 2026-11-19 |
| 1. The same, `--formula mesen` (the corpus's own formula) | `python -I scripts/run_single_step.py --formula mesen` | 640,000 of 640,000, no decimal mask | the clean rewrite, 2026-11-19 |
| 1b. Rockwell 65C02 corpus, results only, both formulas | `python -I scripts/run_rockwell.py` | 2,089,891 of 2,089,891 on 209 shared opcodes (3,195 / 3,164 `decimal_formula`) | the clean rewrite, 2026-11-19 |
| 2. Dormann's 65C02 extended opcodes test, relocated | `pytest tests/dormann.py` (needs ca65: `CC65_DIR`) | success trap at `$5675` after 20,936,652 instructions | the clean rewrite, 2026-11-19 |
| 3. Directed tests (manufacturer and hardware-verified items) | `pytest tests/test_directed.py` | 86 tests | in the quick suite; first passed 2026-10-24 |
| 4. MAME 0.285 replay, six games | `python -I scripts/mame_trace.py GAME.7z --io --seconds 2`, then `scripts/mame_replay.py` | 21.0 million instructions, 0 register or MPR divergences; logs identical to the recorded ones | the clean rewrite, 2026-11-19 |
| 4b. Mednafen 1.32.1 replay, the same six games (closed box, `$EMU_TOOLS_GPL2`) | `python -I scripts/mednafen_trace.py` | 20.4 million instructions, 0 register or MPR divergences | not re-measured since 2026-10-24 |
| 5. srg320's VHDL under GHDL (closed box, `$EMU_TOOLS_GPL`) | `python -I scripts/build_referees.py huc6280-tb --oss DIR`; `scripts/run_vhdl.py --cases 30` | 7,554 cases (30 per opcode), report identical to the recorded one; the full run of 627,484 cases (2,500 per opcode) is from 2026-10-24 | the clean rewrite, 2026-11-19 |
| Downstream: pcengine-python's quick suite on this tree | its `pytest` by `PYTHONPATH` | 253 passed | the clean rewrite, 2026-11-19 |
