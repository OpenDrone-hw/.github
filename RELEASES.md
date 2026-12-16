# OpenDrone release standard

OpenDrone release policy is public product policy. Individual product
repositories remain the source of their designs, revisions, validation
commands, and product-specific scripts.

## Design reports

Every release runs ERC and DRC, including schematic parity and refilled zones.
The reports do not need to be empty. OpenDrone boards intentionally carry some
findings that have been reviewed and accepted.

[`engineering/approved-violations.json`](engineering/approved-violations.json)
records the maximum approved count for each finding type and board. A release
passes when every reported finding is already approved and its count is no
higher than the recorded maximum. Fewer findings pass. A new type or increased
count stops release preparation until a maintainer reviews the report; approval
is never inferred from an earlier board or a similar circuit.

## Preparation chain

Use the validation commands documented in the product repository. Release
preparation must then:

1. Generate ERC and DRC reports and compare them with approved findings.
2. Block missing or invalid 3D models that affect export.
3. Generate and check the fabrication set.
4. Export the board STEP model.
5. Export the schematic PDF.

These are preparation steps, not publication or production authorization.

## Firmware

A board ships with the firmware a customer gets from the upstream project's
own tool: the unmodified release build for the board's target, with the
target's defaults. Updating through that tool gives the customer what was
shipped.

| Product | Firmware | Target | Customer tool | Set at flashing |
|---|---|---|---|---|
| OpenFC | Betaflight release | manufacturer `ODRO` in [betaflight/config](https://github.com/betaflight/config); per board: [opendrone.be/guides/flash](https://opendrone.be/guides/flash) | [Betaflight App](https://app.betaflight.com) | nothing |
| OpenRX | ExpressLRS release | vendor `opendrone`, kept in [OpenRX `firmware/`](https://github.com/OpenDrone-hw/OpenRX/tree/main/firmware) and copied to [our ExpressLRS-targets fork](https://github.com/OpenDrone-hw/ExpressLRS-targets) for builds; not in the upstream [ExpressLRS/targets](https://github.com/ExpressLRS/targets) | [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator) | regulatory domain FCC (915 MHz and 2.4 GHz ISM); no binding phrase |
| OpenESC | AM32 release | per board: [opendrone.be/guides/flash](https://opendrone.be/guides/flash) | [am32.ca](https://am32.ca) | nothing |

A target that is not yet in an upstream release ships as that release's tag
built with the board's target files and no other change. A fix the board needs
goes upstream and ships with the release that contains it. Production test
records the exact build flashed onto each batch.

Radio certification testing uses a separate laboratory build with test modes,
such as continuous transmit on a fixed channel. It never ships.

## Human release decisions

A maintainer selects the release scope and revision, reviews any changed
finding, checks the generated artifacts, and confirms the product documentation
and render set. Tagging, publishing a GitHub release, updating the storefront,
ordering, programming, or operating hardware requires its own explicit action.

Board-specific scripts stay in that board repository. OpenDrone-wide written
standards and approved portfolio configuration stay in this organization
repository.
