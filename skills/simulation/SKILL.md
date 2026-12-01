---
name: simulation
description: >-
  Use when you run, change or start a simulation: finite element analysis (FEA), stress, deflection, thermal, dynamics. Re-run the case that exists with doqs sim; never build the same study again from nothing.
---

# Simulation

A study is a **case**, built once and then kept. The scripts and the config are the source. The
FreeCAD document, the mesh and the solver files are a cache that the case makes again.

The contract is in `doqs/docs/architecture/simulation-and-measurement.md`. The reason is in
`doqs/docs/decisions/2026-12-01_simulations-are-rerunnable.md`.

## First, look for the case

Run `doqs sim list` before you build anything. It shows every case, the requirement it verifies,
and its status: `current`, `stale` (and what changed), `never run` or `broken`.

| The question is | Do this |
| --------------- | ------- |
| Already answered by a case | Change its `case.toml` or `run.py`, then `doqs sim run <module>/<case-slug>` |
| Out of date after a change to parameters or a STEP export | `doqs sim run --stale` |
| New | `doqs sim new <module> <case-slug> --tool freecad-fem` (or `--tool python`) |

Never start a second case, a scratch script or a one-off FreeCAD document for a question that a
case already answers. `doqs sim new` refuses a slug that exists: do not work around it.

## Change a case, do not rebuild it

- A load, a material, the mesh size or a limit: edit `case.toml`.
- How the model is built or solved: edit `run.py`.
- A dimension: change `cad/params/`. `case.toml` lists parameter **aliases**; never copy a value.
- Never change an analysis in the FreeCAD window and save it there. The next run overwrites it.

## Finite element analysis

Start from the `freecad-fem` seed: FreeCAD headless, Gmsh mesh, CalculiX solve. Agents often get
supports, units and the mesh wrong, so:

- Keep the hand-formula check in the seed, or add one that fits your part. A large difference means
  a wrong support, load or unit, not a clever result.
- Run once more with half the mesh size. If the result moves by more than a few per cent, the mesh
  is too coarse. Say so in `summary.md`.
- Every value in `[settings]` has a source: a data sheet, a standard or a design choice. Say when a
  value must still be checked.
- `FreeCADCmd` exits 0 even when the script fails. Read the output; doqs fails the run when
  `outputs.json` is missing.

## Before you call it done

- `doqs sim list` says `current` for every case you touched.
- Commit `case.toml`, `run.py`, `results/<case-slug>/run.json` and `summary.md`. Do not commit
  `results/*/work/`.
- `summary.md` says what the numbers mean and what the study does not check.
- Stop only when the results support every requirement the case verifies, not when the model merely
  runs. If a criterion fails, say so plainly.
