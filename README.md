# draftboard-kernel

Compiled WebAssembly build of the solid-modelling kernel used by Draftboard, an
open-source CAD app for iPad. The app downloads `solidcore.wasm.gz` on first
start and keeps it on the device.

- Kernel: [solidcore](https://github.com/tangency-labs/solidcraft/tree/f6b321b9ced8fe76cc7a9b77335d7d566668058a/solidcore), revision `f6b321b9ced8fe76cc7a9b77335d7d566668058a`
- Bridge ABI: 1 (`abi_version`, `box_volume`)
- `solidcore.wasm.gz` sha256: `d7ec7b8972878d2652ad4ea5cb9dccf4bae02e1ee7c9ca525665b7f7412105e0`
- Unpacked `solidcore.wasm` sha256: `7f233c9b04f74116210ff72a9ed5be6b3f9b81b21149365acfb88f6e4c6addcf` (30,488,886 bytes)

## Licences

Draftboard's bridge code is MIT. solidcore is Apache-2.0; its transitive
dependency foldhash is Zlib. Their licence texts and notices are in `licenses/`.
