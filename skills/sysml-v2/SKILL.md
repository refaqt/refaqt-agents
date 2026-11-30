---
name: sysml-v2
description: >-
  Use when you write or review a system model. SysML v2 only (textual, KerML-based): never SysML v1, UML profiles, blocks, BDD or IBD diagrams. Gives v1-to-v2 term mapping.
---
# SysML v2.0 (not SysML v1)

**This skill is SysML v2 only.** The language is SysML v2. The language structure (metamodel), text form, graphical views, and vocabulary are SysML v2. SysML v2 is built on KerML (Kernel Modeling Language). They are not SysML v1. They are not Unified Modeling Language (UML) 2. They are not a SysML v1 profile.

If a source, tool, or training example uses SysML v1, **do not copy it**. Translate to SysML v2 before you write any model. If someone asks for “SysML” without a version, that means **SysML v2**. If someone asks for SysML v1, refuse the v1 form and give the SysML v2 equivalent instead.

See [reference.md](reference.md) for the v1→v2 term map, forbidden constructs, and standard textual examples.

Use this skill when the project uses (or should use) SysML v2 models as the official system description. Use them for trace links and for work across hardware and software.

## SysML v2 only — hard rules

- **Language:** SysML v2.0 as specified by the Object Management Group (OMG), built on **KerML** (Kernel Modeling Language). Not UML, not SysML v1, not a UML profile.
- **Required source form:** Text-serialized SysML v2 (`.sysml`). Graphical views are views of that model, not UML diagrams.
- **Definition vs usage:** Model with `part def` / `part`, `requirement def` / `requirement`, `port def` / `port`, `action def` / `action`, and the rest of the SysML v2 definition/usage pattern. Never `block`, part properties, or v1 stereotypes.
- **No v1 diagrams as the model:** Do not produce block definition diagrams (BDD), internal block diagrams (IBD), parametric diagrams, SysML v1 activity/state-machine diagrams, or UML with stereotypes as system truth.
- **No v1 file format or tooling conventions:** No XML Metadata Interchange (XMI) as the source of the model. No UML profiles. No MagicDraw/Cameo v1 project conventions (`«block»`, flow ports, proxy ports, value properties, constraint blocks).
- **When this skill says “SysML” with no version, it means SysML v2.** Do not mix v1 keywords, relationships, or diagram types into a v2 model.

## Scope

**Owns:**
- SysML v2 model structure (packages, definitions, usages)
- Requirements as SysML v2 model elements with trace links
- Breaking the system into parts, ports, and connections
- Behavior modeling where appropriate (actions, states, flows)
- Viewpoints and views for audiences (operators, firmware, safety)
- Model versioning and export for tooling pipelines
- Mapping model elements to verification items

**Does NOT own:**
- SysML v1 / UML-profile modeling (out of scope; convert to SysML v2)
- Computer-aided design (CAD) or electronics CAD (ECAD) geometry → engineering skills
- Programmable logic controller (PLC) code → `industrial-automation`
- Legal requirements interpretation → `legal-advice`, `product-compliance`
- Replacing architecture decision records (ADRs) and decisions — models complement `docs/decisions/`

## Core principles

- **SysML v2 is the language:** Every artifact this skill produces is SysML v2 (KerML-based). v1 syntax, definitions, and diagram types are defects, not alternatives.
- **Model is not paperwork:** Each model element must help with traceability or analysis.
- **Single source of truth:** Do not copy requirements into issues and models unless you keep them in sync.
- **Open artifacts:** Prefer text-serialized SysML v2 in git so cooperative projects can compare changes (diff) and review.
- **Do not depend on one tool:** Follow the SysML v2 standard. Do not lock the project to one vendor. Record toolchain versions. Do not treat a v1 tool’s local variant as the language.
- **Change with hardware and software:** Model revision aligns with the system baseline.

## Key workflows

### Start the model

1. Define SysML v2 package hierarchy (context, requirements, architecture, verification and validation (V&V))
2. Import needs of the people involved (stakeholders) as `requirement def` / `requirement` usages
3. Split the system with `part def` / `part`, ports, and connections (interface control documents (ICDs))
4. Link verification cases to requirements with SysML v2 `verify` / `satisfy`

### Requirements that set a size

Many requirements set a size in the CAD model: a travel, a work envelope, a
load, a clearance. Give such a requirement a stable name and an `attribute`
with its unit, for example:

```sysml
requirement def TravelRequirement {
    doc /* The X-axis shall travel at least 300 mm. */
    attribute travel_mm : Real;
    require constraint { travel_mm >= 300.0 }
}
```

The CAD parameter that follows from it names it as its source
(`XAxis::TravelRequirement.travel_mm`). In a DOQS repository that is the
`source` column of `cad/params/default.csv`, with `basis` set to
`requirement`. When you rename or remove the requirement, update that row in
the same change, or the check fails.

### Generic parts, realisations and variations

A bought part fills a job: guide the carriage, measure the position, drive the
axis. Model the job, not the brand. A different brand must not change the model
of the job.

- **Generic part:** `abstract part def LinearGuide { ... }`. Its name and its
  `doc` name no brand. Its attributes are the values our design needs from any
  part: height, hole pitch, envelope, gap, ratings. Requirements trace to it with
  `satisfy`.
- **Interface from our side:** the `port def` describes our pocket, holes and
  frame. It is the same for every brand and sits on the generic part. A value
  that differs per brand is an attribute, not a number in the port.
- **Realisation:** one per approved brand, in `architecture/realisations.sysml`
  only: `part def HiwinQe15Guide :> LinearGuide { attribute :>> blockHolePitch = 26 [mm]; }`.
  `:>` specialises, `:>>` sets the value. Cite the data sheet page in the `doc`.
- **Variation:** the parent keeps every approved brand alive with
  `variation part guide : LinearGuide { variant part hiwin : HiwinQe15Guide; ... }`.
  A named configuration picks one: `part :>> guide = guide::hiwin;`.

Full example: [reference.md](reference.md#generic-parts-realisations-and-variations).
In a DOQS repository, follow `doqs/docs/requirements-to-cad.md`.

### Change impact

When a requirement or interface changes:

1. Query trace links (elements that depend on the change)
2. Notify owning skills via issues/log
3. Update views and regenerate docs if automated

### Review checklist

- [ ] Language is SysML v2 only (no v1 keywords, stereotypes, or diagram types)
- [ ] Definitions and usages used correctly (`def` vs usage)
- [ ] IDs stable and meaningful
- [ ] No requirements with no links (orphan requirements)
- [ ] Interfaces have units and constraints
- [ ] No brand in an abstract part: brand names appear only in realisations
- [ ] Safety-related requirements tagged for `product-compliance`
- [ ] Export readable for people who do not use the modeling tool (HTML/PDF/SysML v2 views)

## Terminology and standards

- **SysML v2.0 (OMG)** on **KerML** — this is the only SysML this skill uses
- SysML v2 constructs: `package`, `part def`/`part`, `item def`/`item`,
  `port def`/`port`, `connection`, `attribute`, `requirement def`/`requirement`,
  `action`, `state`, `constraint`, `view`/`viewpoint`
- Relationships in SysML v2 form: specialization `:>`, redefinition `:>>`,
  typing `:`, `satisfy`, `verify`, `allocate`, `connect`, `flow`
- International Council on Systems Engineering (INCOSE) model-based systems engineering (MBSE) patterns expressed in SysML v2, not SysML v1

Do not use SysML v1 terms as if they were SysML v2: `block`, BDD, IBD, flow port,
proxy port, full port, value property, constraint block, `«stereotype»`, XMI,
UML profile. Map them via [reference.md](reference.md).

## Cross-links

| Need | Skill |
| --- | --- |
| Compliance evidence | `product-compliance` |

## Practical constraints

- SysML v2 tooling is still new and incomplete. Record known limits. Do not switch to SysML v1 because a v2 tool is incomplete. Use a smaller SysML v2 model instead.
- Small teams may model only critical subsystems. Do not require a full model on the first day.
- Community contributors need generated views. Raw KerML alone may not be enough.
