# node-minecraft-data — Bedrock 1.26.70 candidate

This is a candidate fork of the Node.js `minecraft-data` wrapper, bundled with the updated PrismarineJS language-independent `minecraft-data` source. It adds the Bedrock 1.26.70 (protocol 2259) version entry and points its protocol schema to `data/bedrock/latest`.

## Build flow

The wrapper `prepare` script now:
1. Installs the schema compiler dependencies in `minecraft-data/tools/js`.
2. Runs the language-independent Bedrock protocol YAML compiler.
3. Regenerates the Node wrapper data index and TypeScript declarations.

To build locally:

```bash
npm install
npm run build:bedrock-protocol
npm run generate:data
npm run generate:types
```

`npm install` on this package also runs `prepare`. The first build requires network access to install `protodef-yaml` and related compiler dependencies.

## Important compatibility status

This is **not yet a verified full 1.26.70 implementation**. The source YAML is a first-pass port. Some newly added packet payloads are still represented as opaque buffers, and not all 26 changed packet/type definitions have been completely ported. The Mojang metadata archive supplied for this task labels its schema `1.26.70-beta.0`; stable-release changelog data was used to identify the release delta.

Do not use this candidate in production until the generated `protocol.json` builds cleanly, the `minecraft-data` test suite passes, and `bedrock-protocol` connects to a real 1.26.70 dedicated server with packet-level tests.
