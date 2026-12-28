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

Which firmware the flight controllers and ESCs ship with:
[opendrone.be/api/firmware.json](https://opendrone.be/api/firmware.json).
How to update a flight controller: [opendrone.be/guides/flash](https://opendrone.be/guides/flash).

Radio certification testing uses a separate laboratory build with test modes,
such as continuous transmit on a fixed channel. It never ships.
