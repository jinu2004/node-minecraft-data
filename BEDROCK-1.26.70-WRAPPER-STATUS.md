# Wrapper integration status

- Wrapper source: `node-minecraft-data` 3.119.0 (uploaded installed package).
- Embedded language-independent data source: candidate port of `PrismarineJS/minecraft-data`.
- Added `build:bedrock-protocol` script to compile `data/bedrock/latest/proto.yml` into `data/bedrock/1.26.70/protocol.json`.
- `prepare` now compiles the protocol before regenerating wrapper indexes and typings.
- Version mapping: Bedrock 1.26.70, protocol 2259.

## Not verified here

The build dependencies could not be installed in this environment because npm registry access failed (DNS `EAI_AGAIN`). Consequently, no generated `protocol.json` is included and the wrapper build/test suite has not been executed here. The upstream source candidate also explicitly marks some packet schemas incomplete/opaque.
