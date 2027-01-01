# solidcore kernel, ABI 3

Compiled WebAssembly build of Draftboard's solidcore bridge (ABI 3: extrude on any sketch plane, cut, revolve, shell, face moves, fillet, chamfer, measurements, display mesh and STEP export), built from solidcore revision f6b321b9ced8fe76cc7a9b77335d7d566668058a (crates solidcore-ops, solidcore-tess, solidcore-record, solidcore-step-export).

The gzip file is split in five parts; join them in order to get `solidcore.wasm.gz`.

- solidcore.wasm.gz: 26066911 bytes, sha256 16debf3c29b3af9fb2b2d8cf8c7fe79cf3763201aba2b3d284dcae04e1932eba
- unpacked solidcore.wasm: 105283398 bytes

Licences: the bridge is MIT; solidcore is Apache-2.0 (https://github.com/tangency-labs/solidcraft); its transitive dependency foldhash is Zlib; the other dependencies are MIT or dual MIT/Apache-2.0. Texts are in `licenses/`.
