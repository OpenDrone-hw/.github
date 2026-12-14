# Contributing to OpenDrone

[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/v3sWmTcx3R)
[![YouTube](https://img.shields.io/badge/YouTube-JustFPV-FF0000?logo=youtube&logoColor=white)](https://www.youtube.com/@justfpv1432)
[![Shop](https://img.shields.io/badge/Shop-opendrone.be-ffb700)](https://opendrone.be/products)
[![Licence](https://img.shields.io/badge/Hardware-CERN--OHL--S--2.0-blue)](https://ohwr.org/cern_ohl_s_v2.txt)

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile/incutec-ondark.svg">
  <img src="profile/incutec-onlight.svg" alt="incutec" width="150">
</picture>

Incutec started OpenDrone in Belgium. The community develops the designs in
public. Incutec handles sourcing, manufacturing, quality control, packing and
shipping for the [shop](https://opendrone.be/products).

## How to contribute

- **Report a problem.** Find the [repository for your model](https://github.com/OpenDrone-hw/.github/blob/main/profile/README.md#hardware).
  Search its issues first. Include the revision, what you tried, what you
  expected and what happened. For help with an order, [contact support](https://opendrone.be/support).
- **Review a design.** A question about a component or a correction to a drawing
  can help as much as a patch. Link to the file so others can follow along.
- **Propose a change.** Share it on [Discord](https://discord.gg/v3sWmTcx3R)
  and check open pull requests before editing the same files as someone else.

Fork the repository and work on a branch. This example uses OpenRX Mono.

```sh
gh repo fork OpenDrone-hw/OpenRX-Mono --clone
cd OpenRX-Mono
git submodule update --init
git switch -c my-change
```

Read the repository's `README.md` and `AGENTS.md` for the design and its checks.
In your pull request, explain what changed, why, and how you checked it.

## Why contribute?

Open designs let people understand, repair and adapt the hardware they own.
Each improvement you share can help the next person build it.

## Two kinds of designs

- **Electronics.** Fork the project and edit its KiCad files on a branch.
- **Mechanical.** Check the repository for the CAD source, STEP files and
  drawings. FreeCAD files use Git. For Onshape, ask for an invitation and
  work on a branch in the document.

Keep supplier contacts, quotes and prices out of public repositories.
Incutec handles sourcing.

[![KiCad](https://img.shields.io/badge/KiCad-10-314CB0?logo=kicad&logoColor=white)](https://www.kicad.org/)
[![KiCad docs](https://img.shields.io/badge/KiCad-documentation-314CB0)](https://docs.kicad.org/)
[![FreeCAD](https://img.shields.io/badge/FreeCAD-1.1-CB333B)](https://www.freecad.org/)
[![FreeCAD docs](https://img.shields.io/badge/FreeCAD-documentation-CB333B)](https://wiki.freecad.org/)
[![Onshape](https://img.shields.io/badge/Onshape-CAD-1A1A1A)](https://www.onshape.com/)
[![Onshape docs](https://img.shields.io/badge/Onshape-learning%20centre-1A1A1A)](https://learn.onshape.com/)

The firmware projects have their own repositories.

[![Betaflight](https://img.shields.io/badge/Betaflight-flight%20controller-E4002B)](https://github.com/betaflight/betaflight)
[![AM32](https://img.shields.io/badge/AM32-ESC-00875A)](https://github.com/am32-firmware/AM32)
[![ExpressLRS](https://img.shields.io/badge/ExpressLRS-radio%20link-6C3FC9)](https://github.com/ExpressLRS/ExpressLRS)

---

# The life of a project

The `status-*` topic describes the design. The [roadmap](https://opendrone.be/roadmap)
shows the stages. For prices and availability, check the exact model in the
[shop](https://opendrone.be/products).

| Stage | What you can help with |
|---|---|
| [Planned](#1-planned) | Compare requirements and parts |
| [In progress](#2-in-progress) | Review drawings and schematics |
| [Alpha](#3-alpha) | Test prototypes and report issues |
| [Beta](#4-beta) | Share findings from the first production batch |
| [Launched](#5-launched) | Document fixes and propose revisions |

Admins and the Incutec team manage the project topics.

## 1. Planned

No design exists yet. The README records the current specification and its
supporting evidence; discussion happens on Discord.

`README.md` states what the project is, why it exists, its constraints and the
decisions supported by current evidence. `AGENTS.md` gives contributors a
concise one-view repository brief without assignments or speculative tasks.
A `research/` folder may collect inspiration: competing products,
teardowns, candidate parts. 

**Propose a project.** Describe what you want to build and why on Discord.
If you have a design or research to share, link it there. Ask an admin about
adding the project to the [roadmap](https://opendrone.be/roadmap).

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
6. Ask an admin for the roadmap entry on opendrone.be. It is one small pull
   request on the site, so a name and a one-line note are all that is needed.

</details>

**Moves on when a KiCad project exists and design work has started.**

## 2. In progress

Review the draft design with its author before editing it.

> [!IMPORTANT]
> Coordinate board edits on Discord. Concurrent changes to the same
> `.kicad_pcb` file are difficult to merge safely.

### Don't start from nothing

| Mechanism | Where | Purpose |
|---|---|---|
| Project template | `hardware-template`, via `File > New Project from Template` | A new board starts from the template |
| Board Setup > Import Settings from Another Board | One-off, from the template | Brings stackup, constraints, presets, rules |
| `.kicad_dru` | Per project, committed, canonical block copied from the template | Custom rules as reviewable text |
| Lib tables | Project-local, `${KIPRJMOD}` relative | Portable paths. Global libraries are never used |
| Shared library | Submodule `hardware/KiCad-Library`, nickname `OpenDrone` | The manufactured-parts catalogue, including exact component PDFs. Its 3D and datasheet paths resolve through the project text variable `OPENDRONE_LIB` |

Use `.kicad_dru` for custom rules. Check the board's stackup before reusing
clearance or track width rules from another project.

### Parts: Reduce, !Reuse!, Recycle?

[OpenDrone-hw/KiCad-Library](https://github.com/OpenDrone-hw/KiCad-Library) is
the catalogue of parts that have actually been manufactured.

Every reusable, datasheet-bearing component used on a board at `status-alpha`
or beyond belongs there, and nothing from a merely planned or in-progress
board does. The catalogue therefore contains only parts that have probably
survived at least one production run while still covering every manufactured
IC, semiconductor, sensor, connector and other non-generic component.

Every orderable physical symbol in the catalogue links to one exact PDF
committed in `KiCad-Library/datasheet/`. The manifest there records its source
URL and SHA-256 digest, and one family document may serve several symbols. This
keeps the evidence identical for every developer without duplicating large
files in product repositories. Generic R/C/L/LED primitives use KiCad's
standard libraries and do not need custom symbols or datasheet entries;
virtual/interface symbols must be explicitly exempted in the manifest. The
shared library's `tools/build-parts-index.py --check` command audits every
alpha-or-later board and fails if a datasheet-bearing manufactured part has not
been promoted.

`PARTS-USED.md` lists every part and which boards use it. Every repo made from
the template carries the catalogue as the git submodule `hardware/KiCad-Library`,
registered in the lib tables as `OpenDrone`. Place parts from `OpenDrone`; import
into the repo's own `lib` only what the catalogue lacks.

```sh
git clone --recurse-submodules <repo>       # new clone
git submodule update --init                 # existing clone, hardware/KiCad-Library empty
git submodule update --remote hardware/KiCad-Library && git add hardware/KiCad-Library
                                            # pull the newer catalogue in, then DRC and commit
```

Pulling a newer catalogue is a reviewed change like any other. If a repo
predates the submodule, add it: `git submodule add
https://github.com/OpenDrone-hw/KiCad-Library.git hardware/KiCad-Library`, then
copy the two `OpenDrone` lib table lines and the `OPENDRONE_LIB` text variable
from the template. A multi-board repo puts the one submodule at its root and
points both at `${KIPRJMOD}/../KiCad-Library`. To browse the catalogue outside a repo, install it through
the Plugin and Content Manager: the
[library README](https://github.com/OpenDrone-hw/KiCad-Library#usage) has the
repository URL.

Manufacturing must remain portable across assembly suppliers. Every orderable
component needs `Manufacturer` and manufacturer part number (`MPN`) fields.
When the part is available from [LCSC](https://www.lcsc.com/), also add its
`LCSC` field so the same BOM supports [JLCPCB](https://jlcpcb.com/)
prototyping; a distributor part number supplements, but does not replace, the
MPN. When a physical part is promoted into the shared library, also commit its
exact PDF, add it to the datasheet manifest and point the symbol's `Datasheet`
field at `${OPENDRONE_LIB}/datasheet/<file>.pdf`.

Read about OpenDrone's longer-term
[production direction](https://opendrone.be/production).

<details>
<summary>Repository structure from here on</summary>

| File | Audience | Contains |
|---|---|---|
| `README.md` | Consumers, curious learners | Renders, one paragraph, where it sits in the product line, what it does and basic specifications |
| `AGENTS.md` | Developers or agents | Architecture, key parts, power, connectors, layout constraints, revisions. |
| `FLASHING.md` | A user at the bench | How to flash this product. |
| `CONTRIBUTING.md` | A contributor | A stub pointing here. |
| `LICENSE` | Everyone | CERN-OHL-S-2.0, identical across repos. |

`AGENTS.md` is [an open format](https://agents.md) most agentic tools read. Keep it up to date with the KiCad files as a technical write-up of the design.

**Single Board.** Examples: [OpenFC-Lite](https://github.com/OpenDrone-hw/OpenFC-Lite), [OpenFC-Lite-Mini](https://github.com/OpenDrone-hw/OpenFC-Lite-Mini), [OpenESC-30x30](https://github.com/OpenDrone-hw/OpenESC-30x30), [OpenESC-20x20](https://github.com/OpenDrone-hw/OpenESC-20x20)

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

**Mechanical.** [OpenFrame-3F](https://github.com/OpenDrone-hw/OpenFrame-3F) and
[OpenFrame-5F](https://github.com/OpenDrone-hw/OpenFrame-5F) have separate repositories.
Start with the README for your frame size and revision.

**Fixtures, jigs and test boards** go in
[OpenDrone-Fixtures](https://github.com/OpenDrone-hw/OpenDrone-Fixtures).
The board's `AGENTS.md` links to its fixtures.

The project directory sits **exactly one level below the repo root**, the shape
every script and doc in the line assumes.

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

Community testers and firmware maintainers try the prototypes.
When reporting a test result, include the hardware revision, firmware version
and enough detail for someone else to repeat it.

## 4. Beta

The first production batch gives builders a chance to check the instructions
against the parts in hand. If something differs, include a photo or point to
the step that needs correcting.

## 5. Launched

The design is stable. Report issues against the revision you have so others
can tell which units are affected.

---

# What opendrone.be reads from a repository

The roadmap uses repository topics to group designs by stage. Keep the README
clear for people who follow a roadmap link straight to the repository.

Keep the `## Specifications` heading in a board README. The site imports the
first two-column table below it. Use plain ASCII and one fact per row.
Several models can share a product page, so name the model when reporting
a discrepancy in [OpenDrone-Web](https://github.com/OpenDrone-hw/OpenDrone-Web/issues).

For the files that belong with a hardware revision, see the
[release guide](https://github.com/OpenDrone-hw/.github/blob/main/RELEASES.md).

# Who can change what

- **Anyone with a GitHub account** can open issues, send pull requests from a
  fork and review changes. A merged contribution leaves your access unchanged.
- **Board maintainers** review design changes and decide what constitutes a revision.
- **Organisation members** join by invitation and can push branches directly.
- **Incutec admins** handle production orders, releases and organisation settings.

# AI usage

You are responsible for what you commit. If you do not personally understand what and why an AI did something, do not commit it.

| | |
|---|---|
| ✅ | Research and datasheet reading, component search and sourcing, BOM work, library management, running ERC, DRC checks and explaining what came back, documentation, and project management. |
| ❌ | It does not (yet) make schematics, place parts or route a board. |

# Licensing

Hardware is licensed [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt), a
reciprocal copyleft licence: modify a board, ship your version, and if someone
asks for your sources you hand them over on the same terms. The point is not to
stop clones but for everybody to share their improvements.

GitHub does not auto-detect CERN-OHL-S, so it reports our repos as
`NOASSERTION`. The `LICENSE` file at the repo root is the authoritative text.

**Names.** *incutec* is a trademark. *OpenDrone* is not.
So: build the designs, sell them, call them what
you like. What you cannot do is present your product as an official incutec
product, or use incutec branding in a way that suggests we made, tested or
support it. Describing what your board is based on is fine and always will be.

**Bundled third-party assets.** A handful of 3D models carry their own upstream
licences, CC-BY-SA-4.0 or GPL, in a notice embedded in the file itself. Those
notices still apply to those files; the repository licence does not replace
them. Where a repo bundles any, it says so in its README.

# Questions

Discord first: https://discord.gg/v3sWmTcx3R

A GitHub issue on the relevant repo works too, and is the right place for
anything that should be findable later.
