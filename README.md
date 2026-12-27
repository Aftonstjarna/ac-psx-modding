# ac-psx-modding

Modding tools, TrenchBroom configuration, and sample mods for PlayStation *Armored Core* PC ports.

*AI assistance disclosure: Parts of this tooling and documentation were developed with AI assistance.*

## Contents

- `mods/` — Sample Armored Core 1 mods:
  - `mods/moonlight-v2/` — Adds `LS-99-MLv2`, awarded by mail after finishing the final mission, with blade wave enabled without Human Plus.
  - `mods/guard-post-remix/` — Custom mission remixing Guard Post (Mission 2), authored from a TrenchBroom `.map` file.
- `mission-editor/` — Standalone native Rust GUI (`ac1-mission-editor`, `egui` / OpenGL) for loading vanilla AC1 collision geometry, placing/overriding spawns and goal boxes, editing mission metadata and briefings, saving mods, and exporting TrenchBroom `.map` files.
- `trenchbroom/` — TrenchBroom game configuration (`ArmoredCore1/`), stage exporter (`ac1_export_stage.py`), and Valve 220 `.map` compiler (`tb_compile.py`).
- `tests/` — Unit tests for the TrenchBroom tools and sample mod parity.

## Mission Editor (Rust GUI)

Build and run with Cargo (requires an extracted `assets/ac1` directory from your own disc):

```bash
cargo build --release --manifest-path mission-editor/Cargo.toml --locked
./mission-editor/target/release/ac1-mission-editor \
  --assets /path/to/assets/ac1 \
  --mods-dir /path/to/mods
```

Run editor unit tests:

```bash
AC1_ASSETS_DIR=/path/to/assets/ac1 \
  cargo test --manifest-path mission-editor/Cargo.toml --locked
```

## TrenchBroom Plugin & Tools

Copy `trenchbroom/ArmoredCore1/` into TrenchBroom's user games directory (on Linux: `~/.TrenchBroom/games/ArmoredCore1/`).

Export vanilla AC1 stage 3D reference meshes for live preview in TrenchBroom:

```bash
python3 trenchbroom/ac1_export_stage.py \
  --assets /path/to/assets/ac1 \
  --export-all-tb-models ~/.TrenchBroom/games/ArmoredCore1
```

In TrenchBroom's **Preferences -> Games -> Armored Core 1**, set the **Game Path** to `~/.TrenchBroom/games/ArmoredCore1`.

Compile a `.map` file into a mission JSON:

```bash
python3 trenchbroom/tb_compile.py \
  mods/guard-post-remix/maps/guard-post-remix.map \
  --out mods/guard-post-remix/missions/guard-post-remix.json
```

Run TrenchBroom tool tests:

```bash
AC1_ASSETS_DIR=/path/to/assets/ac1 \
  python3 tests/test_trenchbroom_tools.py -v
```

## License

CC0-1.0 for the editor and tooling source code. Sample mods contain no copyrighted game assets or extracted disc data.
