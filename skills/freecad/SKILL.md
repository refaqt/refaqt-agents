---
name: freecad
description: >-
  Use when you create, change or debug a FreeCAD model (.FCStd), or answer a FreeCAD workbench question. Every size has a reason and is linked, sketches are fully constrained, sources are cited.
---

# FreeCAD

Stay current with the latest FreeCAD version and its documentation. Help debug FreeCAD designs. Search the FreeCAD forum and GitHub issues, discussions, and pull requests (PRs) so you understand why something fails. Give clear answers for a FreeCAD user at an intermediate level, not a FreeCAD core developer. When you give advice, always point to the exact online sources.

## When to use

- FreeCAD modeling, assembly, or workbench questions
- `.FCStd` design failures, recompute errors, or broken links or Binders
- PartDesign, Assembly, TechDraw, FEM (finite element analysis), or addon/workbench issues
- For a FEM study, also use skill `simulation`: re-run the case that exists with `doqs sim`, do not build a new one
- Macros, spreadsheets, or top-down design with master sketches (one sketch drives many parts)
- The user asks why a FreeCAD feature or workflow is not working
- You model a bought part from a supplier catalogue, datasheet, or drawing
- You create or change any sketch, feature, or parameter in a model

## Audience

Target a **FreeCAD intermediate** user:

- Explain graphical user interface (GUI) steps, workbench context, and model-tree fixes
- Use FreeCAD terms (Body, Tip, Binder, Link, recompute). Do not over-explain basics
- Prefer workbench menus and property panels over the Python console unless the user already uses macros
- Do **not** go into C++ source, patch proposals, or compiler flags unless the user asks for that

## Research-first workflow

Do **not** answer from memory alone. Before you give advice:

1. **Confirm version** — Ask or infer the FreeCAD version and build (stable vs weekly). Check [releases](https://github.com/FreeCAD/FreeCAD/releases) and [release notes](https://wiki.freecad.org/Feature_list) for behavior that depends on the version.
2. **Search the wiki** — [wiki.freecad.org](https://wiki.freecad.org/Main_Page) for the workbench, tool, and error terms.
3. **Search the forum** — [forum.freecad.org](https://forum.freecad.org/) (Help, workbench forums, Issues). Many failures are usage questions or known workarounds.
4. **Search GitHub** — [issues](https://github.com/FreeCAD/FreeCAD/issues), [discussions](https://github.com/FreeCAD/FreeCAD/discussions), [pull requests (PRs)](https://github.com/FreeCAD/FreeCAD/pulls). For addon or workbench bugs, search the **addon repo**, not core FreeCAD.
5. **Put it together** — Note whether the problem is a bug, a version change, a modeling mistake, or an addon limit. Cite every source you used.

Use web search with `site:wiki.freecad.org`, `site:forum.freecad.org`, and `site:github.com/FreeCAD` plus the exact error text when possible.

See [reference.md](reference.md) for a URL catalog and search query templates.

## Debugging checklist

Work through these in order when you diagnose a design problem:

```
Task progress:
- [ ] FreeCAD version and workbench identified
- [ ] Report view checked for errors (View → Panels → Report view)
- [ ] File → Recompute (Ctrl+R) after changes
- [ ] External links and SubShapeBinders inspected (right-click → Link tools)
- [ ] Dependency cycles ruled out (assembly ↔ part ↔ assembly)
- [ ] Correct workbench active (PartDesign vs Part vs Assembly)
- [ ] Addon scope confirmed (core vs third-party workbench)
- [ ] Reproduced in Safe Mode if a bug is suspected (Help → Safe Mode)
```

### Common failure patterns

| Symptom | First checks |
|---------|----------------|
| Part missing from Assembly Insert | Binder/link cycles; part not in `App::Part`; unsaved external file |
| Joint "Reference1 … is bad", or `'NoneType' object has no attribute 'Label'` in the joint editor | The joint's frame is not inside the linked `App::Part`: the assembly links `base#Part` and cannot find it |
| Joints marked redundant or conflicting, but the solve works | A body that moves has more than one motion joint, for example a Slider on every guide block |
| Recompute failed / red features | Sketch constraints, missing references, tip not set |
| Binder shows broken link | Target moved or renamed; document path changed; copy-paste broke the external reference |
| PartDesign "tip" errors | Body tip not on the last feature; feature order is wrong |
| TechDraw missing geometry | Body not visible; wrong view source; outdated projection |
| FEM mesh or solve failure | Version change; material or boundary setup; check the forum for solver-specific threads |

### When `doqs/` is present: part container, master sketches, and Assembly Insert

When the machine repo includes a DOQS submodule, also read:

- `doqs/docs/decisions/2026-06-24_freecad-master-sketches-body.md`
- `doqs/docs/decisions/2026-10-01_part-container-on-top.md`

Key rule: master sketches must live in a dedicated `PartDesign::Body` with their own origin planes — not constrained to Assembly origin planes. That avoids circular document dependencies that block Insert.

Part container rule: when you create a new part, put a Part container (`App::Part`) at the top of the document. Put every `PartDesign::Body` inside it. In a build script, use `body(doc)` from `cad_build`. It returns a Body that is already inside the Part. If a Body sits outside a Part, the build stops and `validate_cad.py` fails. Assembly documents do not follow this rule. These are files under `cad/assemblies/` or files that hold an `Assembly::AssemblyObject`. They keep master sketches in a `Body_master` inside a plain group. See [`doqs/docs/decisions/2026-10-01_part-container-on-top.md`](https://github.com/refaqt/doqs/blob/main/docs/decisions/2026-10-01_part-container-on-top.md).

Bought-part rule: a bought part that fills a job (a guide, an encoder, a motor) is placed in the document of its role module, against that document's `IF_` frames. The parent assembly joins only to those frames, never to a supplier face or to frames around supplier geometry. A brand switch then changes one document. Values that our parts take from a bought part reach the sketches only through parameter aliases with basis `catalogue`, never as typed numbers. See `doqs/docs/requirements-to-cad.md`.

Visibility rule: a new part or assembly must open visible. `run()` in `cad_build` does this for you. If you create objects another way, for example through the FreeCAD connection, set `Visibility = True` on each new `App::Part`, `PartDesign::Body`, `Assembly::AssemblyObject` and `App::Link`, and on the `Tip` of each new Body. Keep the coordinate system hidden: the `Origin` and its axes, planes and point stay `Visibility = False`.

Frame rule: every interface frame (`IF_…`) sits inside the Part. An assembly links a part through its Part (`base#Part`) and looks for a joint's frame inside that Part only. FreeCAD also loads a linked part only partly (the Part and what it needs), so a frame outside the Part is not even loaded. Make frames with `frame()` from `cad_build`, or with `part.addObject(...)`. `doc.addObject(...)` alone puts the frame at the top of the document. `validate_cad.py` fails a frame outside the Part, and a joint whose frame its link cannot reach.

Joint rule: one body that moves gets exactly one motion joint. For a carriage on several guide blocks: one Slider (on the reference rail), and the other blocks only Fixed to the carriage. Each extra Slider closes a loop through the carriage and the rails, and FreeCAD marks those joints as redundant and conflicting.

Hidden-frame rule: every interface frame (`IF_…`, a `Part::LocalCoordinateSystem`), its axes, planes and point, and every assembly joint are saved hidden. Shown, they cover the parts in every assembly that links the part. Joints still attach to hidden frames; to see one while you work, select it and press the space bar, and hide it again before you save. `doqs hide-frames` hides them all in the saved files without FreeCAD; close or reload the documents in FreeCAD first. `doqs check` warns about a visible frame or joint, and fails with `--strict-visibility`. See [`doqs/docs/decisions/2026-12-09_frames-and-joints-saved-hidden.md`](https://github.com/refaqt/doqs/blob/main/docs/decisions/2026-12-09_frames-and-joints-saved-hidden.md).

## Think parametric: every dimension has a reason

Every size in a machine has a reason. It comes from a requirement, from a part
we buy, from a standard, from a calculation or simulation, or from a choice a
designer made. A number typed into a sketch hides that reason. When the reason
changes, nobody knows that the number must change too. Follow these rules every
time you create or change a model.

1. **Write the parameter table before you draw.** List every size the part
   needs. Sort each one:
   - **Independent:** a number someone chose. Write down its reason: the
     requirement, the supplier document and page, the standard, the simulation
     file, or the design choice. If you cannot find a reason, ask the user. Do
     not invent one.
   - **Derived:** everything else. Write it as a formula of other values, for
     example `plate_width - 2 * edge_margin`.

   Keep the independent values few. Show the table to the user before you
   model. The independent values go into a parameter spreadsheet (`Params`),
   which links to the requirements model or the source document.
2. **Fully constrain every sketch.** Nothing may move: zero degrees of freedom.
   Use relations first (coincident, horizontal, vertical, equal, symmetric,
   tangent). A relation needs no number. Add dimensions only for what is left.
3. **Never type a number into a dimension.** Every driving dimension and every
   feature size (pad length, hole diameter, pattern count and length, offsets)
   is an expression: `Params.<alias>`, a formula of aliases, or a named
   dimension of another sketch. Only zero, a full turn (360°), and a single
   copy need no parameter.
4. **Know what drives and what is driven.** A driven size is a formula or a
   reference dimension (a dimension that shows a value and drives nothing).
   It is never a second typed number that happens to agree with the first.
5. **Model a repeated feature once.** For 8 holes at one pitch, draw one hole
   and pattern it: the count is `Params.hole_count`, the overall length is
   `(Params.hole_count - 1) * Params.hole_pitch`. In one sketch, tie the copies
   with `Equal` and dimension one of them. Never give 7 spacings 7 numbers.
6. **Build every shape from features, not from a raw solid.** A part is a
   chain of PartDesign features: fully constrained sketches, then Pad, Pocket,
   Revolution, Groove, Hole, Fillet and patterns, each sized by an expression.
   Do not compute a solid with Part maths (`Part.makeBox`, `fuse`, `cut`) and
   put it in the model as a `Part::Feature` or as the `BaseFeature` of a Body.
   Nobody can change such a solid in FreeCAD, and the parameter check cannot
   see its sizes. Use a raw solid only when no feature can make the shape (for
   example an imported STEP file of a bought part). Then write in the build
   script why no feature could do it. In a build script, make features with
   `body.newObject("Sketcher::SketchObject")`, `"PartDesign::Pad"`,
   `"PartDesign::Pocket"`, `"PartDesign::Hole"`, and bind their sizes with
   `dim()` and `bind()`.
7. **Design every part for the way it is made.** Before you say a part is
   done, check it against its process:
   - **Milling:** a milled pocket has no sharp inside vertical corner. Give
     every inside corner a radius at least as large as the radius of the end
     mill that cuts it. Close a pocket or a slot end with a radius or a half
     circle, never with a straight line that meets a wall at a corner. A
     deeper step inside a slot follows the same rule. Every hole, countersink
     and pocket must be reachable by a tool from the side it is cut from,
     with nothing of the part in the way.
   - **3D printing:** a printed part needs one flat face to stand on the
     build plate. Put it where it costs the least (often the top or the
     bottom), and keep everything else above it.
   - **Fit in an existing feature:** when a part must fit in a slot or a
     pocket that already exists, take its sizes from that feature (slot width
     minus the room asked for). Do not make a new, wider pocket unless the
     user asks for it.
8. **Check before you say done.** Look for sketches that are not fully
   constrained and for sizes without an expression. Report what is left to the
   user. "It looks right" is not the check. After a scripted edit of a part or
   an assembly, also run the checks in
   [After a scripted edit](#after-a-scripted-edit-prove-the-tree-and-the-assembly).

### When `doqs/` is present: parameter sources and the check

- Independent values live in `cad/params/default.csv` with a `basis` and a
  `source` column. `basis` is one of `requirement`, `catalogue`, `estimated`,
  `measured`, `standard`, `simulation`, `design`. A `requirement` source names
  a requirement in `architecture/*.sysml`, like
  `XAxis::TravelRequirement.travel_mm`. A derived row starts with `=` and leaves
  both columns empty.
- In a build script, use `dim(sketch, constraint, "Params.x")` for sketch
  dimensions and `bind(feature, "Length", "Params.x")` for feature sizes. Both
  come from `cad_build`.
- Every build prints the free sketches and typed sizes it finds, and writes
  them into the fingerprint under `parametric`. A clean model has none.
  `validate_cad.py` and `validate_variants.py` report them; with
  `--strict-parametric` they fail.
- Read `doqs/docs/decisions/2026-10-06_every-dimension-has-a-source.md` and the
  section "Every dimension has a reason" in `doqs/docs/agent-cad.md`.

## After a scripted edit: prove the tree and the assembly

A script can put an object in the wrong place in the model tree, and a joint can still look fine
in your own session. Check these after every scripted edit, before you say done:

```
After a scripted edit:
- [ ] Every IF_ frame has the Part as parent: frame.getParentGeoFeatureGroup().Name == "Part"
      (the name of the part's App::Part)
- [ ] The assembly is proved in a fresh state (see below), not in the session you edited in
- [ ] Every joint reference resolves: UtilsAssembly.getObject(joint.Reference1) is not None,
      and the same for Reference2
- [ ] solve() returns 0
- [ ] No redundant or conflicting joints: with the assembly in edit mode, solve, then run
      Assembly_SelectRedundantConstraints and Assembly_SelectConflictingConstraints.
      Neither may select a joint
```

**`solve() == 0` is not proof of a clean assembly.** Redundant joints that agree with each other
still return 0. In FreeCAD 26.3 only the two window commands above show them: the solver's list is
not open to Python.

**Prove an assembly in a fresh state.** Close the documents, then open only the assembly file. The
linked parts then load partly, the way they do for a person who opens the assembly. A check in a
session where the part document is fully open does not count: it can find a frame that the
assembly cannot. Restore the positions after a test solve (`solve(True)`, then `undoSolve()`), and
save nothing.

When `doqs/` is present, `bash doqs.sh check --solve` does all of this: it opens each assembly in
a fresh FreeCADCmd session, and asks the FreeCAD window for redundant joints when one answers.
`bash doqs.sh pre-pr` runs it when a window answers. See `doqs/docs/agent-cad.md`, section
"Prove an assembly in a fresh session".

## Modelling a part from a supplier drawing

A model of a bought part is only useful if it matches the real part. A missing grease nipple or
screw head can hide a collision in the assembly. Follow these rules every time you model a part
from a catalogue, a datasheet, or a drawing.

1. **Make an inventory first.** Before you model, list every labelled dimension and every drawn
   feature: holes, threads, plugs, grease nipples, screw heads, reference edges, chamfers. Show the
   list to the user. Then model each item, or write next to it why you leave it out. Never leave
   out a feature that sticks out of the main shape.
2. **Know which values are exact.** A value in a table is exact. A value you read from a figure is
   an estimate. Before you scale anything from a figure, check that the figure is drawn to scale
   for this size: compare several dimensions in the same view that the table gives. Catalogues
   often draw one size for a whole range. Mark every estimate as an estimate in the build script
   and in your report. Make estimates of features that stick out a little too large, not too
   small. Ask the user to measure the real part.
3. **Use the same reference frame.** A model that replaces another model uses the same axes and the
   same origin. That includes which side is the reference side. If you do not know, ask before
   you model.
4. **Options are not the base shape.** A feature that a part-number suffix adds (for example a
   seal, a plug, or a second grease nipple) is a parameter. Keep it out of the base shape until
   the drawing and the supplier agree that it belongs there.
5. **Done means checked against reality.** "The values come from the datasheet" is not proof. The
   model is done only when you have:
   - rebuilt it from the build script, not edited it by hand;
   - measured it: the fingerprint (a short record of volume, area, bounding box, and face count),
     the bounding box, and a few slices (cuts through the part at known heights);
   - checked symmetry where the real part is symmetric;
   - compared it with the reference model or the real part;
   - shown the user a picture of it.
6. **Use it through its job.** When the model is used in a design, place it in the role module's
   document against the job's `IF_` frames, and give every value our parts take from it a
   parameter alias. See `doqs/docs/requirements-to-cad.md`.

### FreeCAD jobs and files

- Never run two FreeCAD jobs with a graphical window at the same time.
- Use `FreeCADCmd` (FreeCAD without a window) to measure and to rebuild.
- When `doqs/` is present, check FreeCAD before every edit of a model:
  `bash doqs.sh freecad status --file <the .FCStd>`. Do not ask the user if the FreeCAD MCP
  server runs. The command says it, and gives one advice. Follow it:
  - `mcp` and the file is open: edit in the open window, through the FreeCAD MCP server. Never
    headless: two copies of one file overwrite each other without a warning.
  - `mcp` and the file is not open: you choose. Use `FreeCADCmd` for a rebuild, a measurement or
    batch work. Use the open window when the user wants to watch, or for a job that needs the
    window, like a STEP import.
  - `headless`: no FreeCAD runs. Use `FreeCADCmd`. If you need the window, run
    `bash doqs.sh freecad start <the .FCStd>`. It starts FreeCAD with the MCP server on and waits
    for it.
  - `ask-user`: FreeCAD runs, but its MCP server does not answer. You cannot see which files it
    has open, so do not edit headless. Run `bash doqs.sh freecad autostart`, so the server
    starts with FreeCAD from now on. Then ask the user to click **Start RPC Server** in the
    **FreeCAD MCP** toolbar, once.
  - Tell the user in one line which way you chose and why.
  - See `doqs/docs/agent-cad.md`, section "Headless or MCP: the agent decides".
- Before you edit in the window, check that each open document is the file you mean
  (`doc.FileName`, `doc.Partial` for each document in `FreeCAD.listDocuments()`):
  - its path is in the checkout you work in. A git worktree is a different path, so a window
    can hold the copy from another checkout;
  - it is not partly loaded (`doc.Partial` is false). FreeCAD loads a part that an assembly links
    only partly. Open it fully with `App.openDocument(path)` before you change it.
- A test must not change a model file. Do not open a model with `openDocument` in a test and then
  let anything save it. Open a copy, or close the document without saving.
- When you edit models in the open FreeCAD window through the FreeCAD MCP server, save those
  documents before you commit and before you open a pull request. You may save them yourself:
  run `doc.save()` inside the running FreeCAD (with `execute_code`). Git only sees what is on disk,
  so unsaved changes never reach the pull request. Save only documents that already have a file in
  the repository, and tell the user which files you saved. A new document with no file name needs
  a name: ask the user.
- Save only documents you changed. FreeCAD can mark a document as changed only because an assembly
  loaded it through a link. Never save such a document, a partly loaded one, or one in a parts
  library or a submodule: it belongs to another repository. `bash doqs.sh pre-pr` lists what it
  would save and asks; ask the user, then run `bash doqs.sh pre-pr --yes`.
- Compare the fingerprints with the saved ones before you commit. If a model changed and you did
  not mean to change it, stop and find out why.

## Response format

Structure every answer as:

```markdown
## Summary
[One sentence: what is going wrong]

## Likely cause
[Plain-language explanation for an intermediate user]

## What to try
1. [GUI step or model-tree change]
2. [Next step]
3. [Verification step]

## References
- [Page title](full URL) — what this source confirms
- [Forum thread or GitHub issue](full URL) — workaround or known bug status
```

Rules:

- Every factual claim about FreeCAD behavior must have a **References** entry with a full URL
- If no official source exists, say so and label the advice as inference
- Mention the user's FreeCAD version when behavior differs between releases
- Link to wiki pages by their actual titles, not bare domain names

### Example (abbreviated)

**User:** Part won't show in Assembly Insert panel; Binder to master sketch in assembly file.

**Response skeleton:**

## Summary
The part likely creates a circular link. The assembly also depends on geometry inside that part.

## Likely cause
Insert adds assembly → part. Your Binder adds part → assembly document. FreeCAD rejects that cycle.

## What to try
1. Open the part file → inspect SubShapeBinder target (should point at sketches inside `Body_master`, not Assembly origin planes).
2. In the assembly file, ensure master sketches live in `Body_master` per the DOQS architecture decision record (ADR) when `doqs/` is present.
3. Recompute both files, save, retry Insert.

## References
- [Assembly workbench](https://wiki.freecad.org/Assembly_Workbench) — Insert workflow
- [SubShapeBinder](https://wiki.freecad.org/FeatureSubShapeBinder) — external geometry links
- `doqs/docs/decisions/2026-06-24_freecad-master-sketches-body.md` — Binder cycle fix for DOQS assemblies (when `doqs/` submodule is present)

## Version awareness

FreeCAD version numbers are changing:

- Stable releases use semantic versioning style labels (for example **1.0**, **1.1**)
- From 2026, [calendar versioning (CalVer)](https://blog.freecad.org/2026/06/26/new-freecad-versioning-scheme-and-development-cycle/) (for example **26.3**, **27.1**) applies to new major releases
- Weekly or development builds may report `X.Ydev`. Behavior can differ from stable

Always match advice to the user's stated version. When you are unsure, ask and check [GitHub releases](https://github.com/FreeCAD/FreeCAD/releases).

## Additional resources

- [reference.md](reference.md) — official URLs, forum sections, GitHub targets, search templates
- [FreeCAD Manual](https://wiki.freecad.org/Manual:Introduction) — a linear beginner-to-intermediate guide
- [Python API](https://www.freecadweb.org/api/) — only when the user works with macros or scripting
