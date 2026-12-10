# Minecraft Bedrock 1.26.70 protocol port — candidate

Target: stable Minecraft Bedrock 1.26.70, protocol 2259 (released 2026-12-08).

The stable Mojang protocol changelog is the authority for the release delta. The uploaded metadata archive labels its schemas `1.26.70-beta.0`; it was used as a field-level cross-check, not as proof that every beta schema is identical to stable.

## Ported into `data/bedrock/latest/proto.yml` and `types.yml`

- Added 1.26.70 to `protocolVersions.json` and `dataPaths.json`; created `data/bedrock/1.26.70/version.json`.
- NetworkSettings: required SCTP recovery profile byte.
- ResourcePackStack: editor-pack bit flags byte.
- PassengerOfBlockData: BlockType and PackUUID.
- StartGame: managed-chat join info.
- CommandBlockUpdate and CommandOutputMessage: new raw-output fields.
- Container type/name values for disc press and virtual containers.
- ItemStackRequest: CraftDiscPress action and its sparse action ID.
- PlayerActionType, PlayerAuthInputData and InputMode updates.
- PlaySound: start delay and attach options.
- Data-store update/change/removal schema changes.
- Attribute data: string-valued attributes.
- StructureBlockUpdate, TextPacket and TransferPacket field additions.
- Added packet IDs 361–367 with structured payload definitions.
- Removed AddVolumeEntity and RemoveVolumeEntity packet definitions.
- Added supporting types used by the new packet payloads.

## Not yet verified

- The source YAML has not been compiled by `protodef-yaml` in this environment because the tool dependencies could not be installed here.
- No generated `protocol.json` is included. Generate it locally with `cd tools/js && npm install && npm run build`.
- No live 1.26.70 dedicated-server connection test has been run.
- The static block/item/biome registries are mapped to the preceding 1.26.60 data until a separate static-data update is made. Protocol parsing is the focus of this candidate.
- The Cereal length constraints and some non-packet registry changes from Mojang's developer notes still need a separate audit.

This is a development candidate, not a release certified as fully compatible. Validate the generated protocol and run the integration suite against a 1.26.70 server before production use.
