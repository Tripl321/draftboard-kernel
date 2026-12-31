# solidcore kernel, ABI 2

Compiled WebAssembly build of Draftboard's solidcore bridge (ABI 2: extrude, cut, fillet, chamfer, measurements and display mesh), built from solidcore revision f6b321b9ced8fe76cc7a9b77335d7d566668058a (crates solidcore-ops, solidcore-tess, solidcore-record).

The gzip file is split in four parts; join them in order to get `solidcore.wasm.gz`.

- solidcore.wasm.gz: 25629494 bytes, sha256 764010ae9d517d3f7f872a1e6ab40fa0d73bfea443ddc6b20697f23aec5a0115
- unpacked solidcore.wasm: sha256 6d03a267c394aa65df2057b051670a071f322ca4420c4998ff2762d3f5ad391e

Licences: the bridge is MIT; solidcore is Apache-2.0 (https://github.com/tangency-labs/solidcraft); its transitive dependency foldhash is Zlib; the other dependencies are MIT or dual MIT/Apache-2.0. Texts are in `licenses/`.
