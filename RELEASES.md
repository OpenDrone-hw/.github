# OpenDrone release standard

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

Export the schematic PDF with
`kicad-cli sch export pdf --exclude-pdf-property-popups`, else it holds local
paths.

## Firmware

The firmware table in a product's README is the one place for what it ships
with, the newest version we tested, the official release and how to update:
[OpenESC-30x30](https://github.com/OpenDrone-hw/OpenESC-30x30#firmware-and-first-power-up).
opendrone.be reads that table. For a product without one, what it ships with is
in [opendrone.be/api/firmware.json](https://opendrone.be/api/firmware.json).
How to update a flight controller: [opendrone.be/guides/flash](https://opendrone.be/guides/flash).

- People update with the official Betaflight, AM32 or ExpressLRS tool. We offer
  a file of our own only while no stable official release has the product, with
  its SHA-256 and a link to its source.
- A fork is only for what is not in the official project. When a stable official
  release has it, the README points there and the fork is archived. It is not
  deleted, because it holds the source of firmware we shipped.

Radio certification testing uses a separate laboratory build with test modes,
such as continuous transmit on a fixed channel. It never ships.
