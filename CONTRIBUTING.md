# Contributing to OpenDrone

[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/v3sWmTcx3R)
[![YouTube](https://img.shields.io/badge/YouTube-JustFPV-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@justfpv1432)
[![Shop](https://img.shields.io/badge/Shop-opendrone.be-ffb700)](https://opendrone.be)
[![Licence](https://img.shields.io/badge/Hardware-CERN--OHL--S--2.0-blue)](https://ohwr.org/cern_ohl_s_v2.txt)

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile/incutec-ondark.svg">
  <img src="profile/incutec-onlight.svg" alt="incutec" width="150">
</picture>

Incutec, a startup in Belgium, started OpenDrone and sells its products on
[opendrone.be](https://opendrone.be). The designs are open and the direction
belongs to the people who work on them. Incutec handles production, quality
control, sourcing, packing and shipping, and the legal responsibility for a
product sold. If Incutec disappears, the files stay yours.

## Two kinds of designs

| | Electronics | Mechanical |
|---|---|---|
| Authored in | KiCad | Onshape or FreeCAD, whichever the repo declares |
| The Repository | The design itself | The CAD source, plus the exports suppliers get: STEP and drawings |
| Version Control | git | git, or Onshape's own versions and branches |
| Getting access | Fork the repo | Fork the repo. Onshape documents are by invite |

A repository holds design files only. Sourcing (suppliers, prices, quotes, RFQs, contacts) is handled by Incutec and never lives in OpenDrone repositories.

Tools:

[![KiCad](https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![FreeCAD](https://img.shields.io/badge/FreeCAD-1.1-CB333B)](https://www.freecad.org/)
[![Onshape](https://img.shields.io/badge/Onshape-CAD-1A1A1A)](https://www.onshape.com/)

The firmware is upstream open source:

[![Betaflight](https://img.shields.io/badge/Betaflight-flight%20controller-E4002B)](https://github.com/betaflight/betaflight)
[![AM32](https://img.shields.io/badge/AM32-ESC-00875A)](https://github.com/am32-firmware/AM32)
[![ExpressLRS](https://img.shields.io/badge/ExpressLRS-radio%20link-6C3FC9)](https://github.com/ExpressLRS/ExpressLRS)

## How to contribute

You don't need permission. Say what you are doing, then do it.

**1. Say it on Discord** what you want to change: someone may already be on it.

**2. Fork it and change it.**

```sh
gh repo fork OpenDrone-hw/<repo> --clone   # your own copy, cloned locally
cd <repo>
git checkout -b my-change                  # work on a branch, not on main
```

**3. Open a pull request.** Say what you changed and why.

**4. Someone reviews it.** Discuss it in the product's Discord channel.

Reading a schematic and asking "why is this pull-up 10k" is a real contribution.

# The life of a project

Every repo starts as a copy of
[hardware-template](https://github.com/OpenDrone-hw/hardware-template). Its
`status-*` topic says how far along it is and drives the roadmap on
opendrone.be (see [What opendrone.be reads](#what-opendronebe-reads-from-a-repository)).
Admins move the status.

| | Stage | Buyable | What is real | What it needs |
|---|---|---|---|---|
| 1 | [Planned](#1-planned) | no | The specification | Research, parts, opinions |
| 2 | [In progress](#2-in-progress) | no | The design | Drawing, review |
| 3 | [Alpha](#3-alpha) | preorder only | The board | Flying it, breaking it |
| 4 | [Beta](#4-beta) | yes, first batch | The product | Reports from real use |
| 5 | [Launched](#5-launched) | yes | All of it | Revisions |

## 1. Planned

No design exists yet. `README.md` holds the specification, why it exists, its
constraints and prior art; `AGENTS.md` a short repository brief. A `research/`
folder may collect competing products, teardowns and candidate parts. Open
questions are GitHub issues. Discussion happens on Discord.

**Proposing one.** Anyone can: a paragraph of what and why on Discord. If it
holds up, an admin creates the repo, or transfers yours into the organisation.

<details>
<summary>Starting a new product repo</summary>

1. `Use this template` on
   [hardware-template](https://github.com/OpenDrone-hw/hardware-template).
2. Clone it with `git clone --recurse-submodules`. The template carries the
   shared library as the submodule `hardware/KiCad-Library`, see
   [Parts](#parts-reduce-reuse-recycle).
3. Write the specification into `README.md`. The template README is the
   planned-stage skeleton: fill the brackets, keep the section order.
4. Fill `AGENTS.md` with verified repository facts. Omit sections that do not
   yet apply; do not add assignments, TODOs or speculative decisions.
5. `gh repo edit OpenDrone-hw/<repo> --add-topic status-planned` (admin), and
   the shared topics `open-hardware`, `kicad` (or `cad`), plus one for the
   product kind: `esc`, `flight-controller`, `receiver`, `vtx`, `remote-id`,
   `aio`, `charger`, `frame`.
6. Ask an admin for the roadmap entry on opendrone.be.

</details>

**Moves on when a KiCad project exists and design work has started.**

## 2. In progress

The design is being drawn. Prototypes may be ordered. Schematics may change.

> [!IMPORTANT]
> KiCad files cannot be merged. If two people edit the same `.kicad_pcb`, one
> of them loses their work: claim a layout on Discord first.

### Don't start from nothing

| Mechanism | Where | Purpose |
|---|---|---|
| Project template | `hardware-template`, via `File > New Project from Template` | A new board starts from the template |
| Board Setup > Import Settings from Another Board | One-off, from the template | Brings stackup, constraints, presets, rules |
| `.kicad_dru` | Per project, committed, canonical block copied from the template | Custom rules as reviewable text |
| Lib tables | Project-local, `${KIPRJMOD}` relative | Portable paths. Global libraries are never used |
| Shared library | Submodule `hardware/KiCad-Library`, nickname `OpenDrone` | The manufactured-parts catalogue, including exact component PDFs. Its 3D and datasheet paths resolve through the project text variable `OPENDRONE_LIB` |

`.kicad_dru` holds custom rules only: for example ESCs run 2 oz outer
copper and need 0.16 mm clearance and track width on the outer copper layers.

### Parts: Reduce, !Reuse!, Recycle?

[OpenDrone-hw/KiCad-Library](https://github.com/OpenDrone-hw/KiCad-Library) is
the catalogue of parts that have been manufactured: every non-generic part of a
board at `status-alpha` or beyond, each with one exact datasheet PDF in
`datasheet/`. `PARTS-USED.md` lists every part and the boards that use it.
Every repo carries it as the submodule `hardware/KiCad-Library`, nickname
`OpenDrone`. Place parts from it first; import into the repo's own `lib` only
what it lacks. Details: the [library README](https://github.com/OpenDrone-hw/KiCad-Library#usage).

```sh
git clone --recurse-submodules <repo>       # new clone
git submodule update --init                 # existing clone, hardware/KiCad-Library empty
git submodule update --remote hardware/KiCad-Library && git add hardware/KiCad-Library
                                            # pull the newer catalogue in, then DRC and commit
```

Every orderable component carries `Manufacturer` and `MPN` fields, plus `LCSC`
when the part is on [LCSC](https://www.lcsc.com/), so the BOM works with any
assembler.

<details>
<summary>Repository structure from here on</summary>

| File | Audience | Contains |
|---|---|---|
| `README.md` | Consumers, curious learners | Renders, one paragraph, where it sits in the product line, what it does, basic specifications and how to flash it |
| `AGENTS.md` | Developers or agents | Architecture, key parts, power, connectors, layout constraints, revisions. |
| `CONTRIBUTING.md` | A contributor | A stub pointing here. |
| `LICENSE` | Everyone | CERN-OHL-S-2.0, identical across repos. |

Keep [`AGENTS.md`](https://agents.md) up to date with the KiCad files.

```
<repo>/
├── README.md  AGENTS.md  CONTRIBUTING.md  LICENSE
├── .gitignore  .gitattributes
├── images/                     # README renders
└── hardware/                   # the KiCad project, exactly one level down
    ├── <project>.kicad_pro / .kicad_sch / .kicad_pcb
    ├── <project>.kicad_dru            # committed
    ├── fabrication-toolkit-options.json
    ├── fp-lib-table  sym-lib-table    # project-local only
    ├── lib.kicad_sym  lib.pretty/  lib.3dshapes/
    ├── KiCad-Library/ # shared catalogue and datasheets, git submodule
    ├── production/    # gitignored working exports
    └── tools/         # board-specific scripts only
```

Mechanical repos (OpenFrame) have one directory per size or variant with the
CAD source, STEP files and drawings. Fixtures, jigs and test boards go in
[OpenDrone-Fixtures](https://github.com/OpenDrone-hw/OpenDrone-Fixtures).

**Commit:** schematic, PCB and project source; project-local libraries; the
`hardware/KiCad-Library` submodule pointer; `.kicad_dru`;
`fabrication-toolkit-options.json`; the four root files; `hardware/tools/`;
`images/`.

**Ignore:** backups, autosave, locks, `*.kicad_prl`, `*.net`, `fp-info-cache`,
`.history`, local or legacy `datasheets/` caches, working `production/`,
`*.glb`, `export/`, analysis
dumps, and vendor-specific agent files.

</details>

**Moves on when boards have been made** and are in the hands of testers.

## 3. Alpha

Produced and in community testing; the shop may offer a preorder. Ask for a
sample if you want to help test. `images/` gets real renders, the repo gets
its first `rev*` tag with the schematic PDF and STEP attached (fab sets are not
published), and its parts join the shared library. Between alpha and beta a
board usually gets a [JustFPV](https://www.youtube.com/@justfpv1432) video;
contributors are named in it if they want.

One board revision is one tag and one GitHub release:
[RELEASES.md](https://github.com/OpenDrone-hw/.github/blob/main/RELEASES.md).

**Moves on when the design is settled, tested and reviewed enough to sell.**

## 4. Beta

On sale, first production batch. `README.md` reads as a product page,
`AGENTS.md` describes the board in the box.

**Moves on when the design stops changing between batches.**

## 5. Launched

Buyable, design will not change. A change from here is a new product.

# What opendrone.be reads from a repository

A maintainer runs the imports for specifications and downloads.

| Fact | Where it lives in the repo | How the site gets it |
|---|---|---|
| Status | The `status-*` topic | Fetched live: roadmap column, whether the page shows a price, and the README status badge itself (`opendrone.be/api/status/<Repo>.json`, a shields.io endpoint) |
| Product page | The repo's `homepage` field | `https://opendrone.be/products/<handle>`; several repos may share one page |
| Specifications | The first two-column table under `## Specifications` in `README.md` | Imported by `sync:specs` at release. Plain ASCII, one fact per row: `2-6S`, `20 x 20 mm`, `4x DShot`; the site sets the marks. |
| Downloads | Release assets, named `<Repo>-<rev>.step`, `<Repo>-<rev>-schematic.pdf` | Imported by `sync:downloads` when the downloads chapter is switched on |
| Provenance | Commits and contributors | Fetched live: latest commit, the contributors chapter on the product page |

A repo appears on the roadmap and vote ballot once an admin adds it to
[OpenDrone-Web](https://github.com/OpenDrone-hw/OpenDrone-Web)
(`app/lib/roadmap-data.ts`, `content/copy/roadmap.json`). Intros, pin
call-outs and box contents are editorial and live on the site. Keep the
`## Specifications` heading and table shape when restructuring a README.

# Board rules

Every KiCad board repository follows these. A board's `AGENTS.md` lists only
what differs.

- **Never text-edit** `.kicad_sch`, `.kicad_pcb` or `.kicad_dru`. Use KiCad or
  the pcbnew API. kicad-skip loses KiCad 10 content: use a full S-expression
  parser, `kicad-cli sch upgrade --force`, then an ERC and netlist diff.
- **Close KiCad** before a script writes: it overwrites files on save and
  reads the library tables only at start.
- **Agents edit metadata only** (part numbers, datasheet links, text
  variables). They never change nets, wiring, routing, placement, footprints
  or a value that changes the circuit: a person does that by hand.
- **One person holds a layout at a time.** KiCad files do not merge: claim it
  on Discord first.
- **Run ERC and DRC** before every pull request, DRC with
  `--schematic-parity --refill-zones`. A new finding type or a higher count
  needs review before merge.
- **Project-local libraries only.** Place parts from `hardware/KiCad-Library`
  first, else import into `hardware/lib` with easyeda2kicad and fix its output
  by hand. A library update is its own reviewed commit, then DRC.
- **No suppliers, prices or quotes** in a repository.

On macOS `kicad-cli` is in `/Applications/KiCad/KiCad.app/Contents/MacOS/` and
`KPY`, KiCad's Python, is
`/Applications/KiCad/KiCad.app/Contents/Frameworks/Python.framework/Versions/Current/bin/python3`.

# Who can change what

| Role | How you get it | What it lets you do |
|---|---|---|
| **Anyone** | A GitHub account | Open issues, open pull requests from a fork, review anyone's pull request, argue on Discord. |
| **Contributor** | One merged pull request | Named in the contributors chapter of the product page. How you work does not change. |
| **Board maintainer(s)** | Named in that repo's `AGENTS.md`| You hold the board. You approve or refuse design changes to it, decide what constitutes a revision. |
| **Organisation member** | Invitation, after sustained contribution. | Push branches directly instead of working from a fork |
| **Admin** | Incutec Staff | Releases, fab orders, secrets, org settings. Anything with money or legal exposure attached. |

# AI usage

You are responsible for what you commit. If you do not personally understand what and why an AI did something, do not commit it.

| | |
|---|---|
| ✅ | Research and datasheet reading, component search and sourcing, BOM work, library management, running ERC, DRC checks and explaining what came back, documentation, and project management. |
| ❌ | It does not make schematics, place parts or route a board. |

# Licensing

Hardware is [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt), reciprocal
copyleft: ship a modified board and you share its sources on the same terms.
GitHub reports it as `NOASSERTION`; the `LICENSE` file is authoritative.

**Names.** *incutec* is a trademark, *OpenDrone* is not. Build the designs,
sell them, name them as you like, but do not present them as incutec products.
Saying what your board is based on is fine.

**Bundled third-party assets.** A few 3D models keep their upstream licence
(CC-BY-SA-4.0 or GPL), noted in the file; the repo README says so.

# Questions

Discord first: https://discord.gg/v3sWmTcx3R. A GitHub issue on the repo is
the place for anything that should be findable later.

# How a problem gets fixed

One issue per problem, on the repository of the product. Others who hit it add
what they saw to the same issue.

| On the issue | Means |
|---|---|
| `known-issue` | A problem in something people already have. A wish does not get it |
| `next-revision` | Planned change, listed on [opendrone.be/changes](https://opendrone.be/changes) |
| `S1` | Safety: fire, smoke, burnt part, injury or loss of control |
| `S2` | Does not work, cannot be fitted, or breaks in normal use |
| `S3` | Rough fit or finish, missing part, unclear guide, or one function fails while the rest works |
| `S4` | Wish |
| Milestone, such as `rev3.4` | The revision that gets the fix |
| Closed, with a comment "Check passed: ..." | The fix is in the files and was checked |
| Milestone closed | That revision is on sale |
