# ccn-edge-openmrs

CCN **edge coordinator for OpenMRS**. It connects OpenMRS to the Care Coordination
Network: speaking Beckn (BAP and/or BPP) to the fabric, and translating between
fabric domain objects and OpenMRS's data model.

> OpenMRS is an open-source medical record system (MPL-2.0). Keep the adapter's license boundary clean.

## What it does

- Exposes OpenMRS on the network as a CCN node.
- Maps CCN fabric domain objects ⇄ OpenMRS records.
- Calls OpenMRS's APIs to read and write data for coordination flows.
- Handles node identity, signing, and registry registration.

## Built on

- `ccn-edge-sdk` — the common edge interface and template.
- `ccn-fabric-schemas` (pinned release) — the contracts.

## Configuration

TODO: OpenMRS connection details, node identity/keys, registry endpoint, schema
version to pin.

## Getting started

TODO: stack, run, and test instructions. Conformance: run against `ccn-reference-cc`.

## License

TODO — note OpenMRS's own license when choosing.
