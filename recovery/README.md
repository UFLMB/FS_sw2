# Swiss001 recovery checkpoint

This branch records the recovery baseline prepared on 2026-12-06.

## Artifact status

The following artifacts were generated and integrity-checked in the working session, but the GitHub connector available for this repository only supports UTF-8 text file writes and does not provide a binary upload path. Therefore, the ZIP payloads themselves are **not** stored in this repository yet.

| Artifact | Size | SHA-256 | Local validation |
|---|---:|---|---|
| Swiss001_Recovery_Checkpoint_Stage301-305_Godot472.zip | 263 KB | bd0cfcc5ac0c4a9e0ddc95db1a3867ee9b63d4e4f45babf8fd2459e25f80842e | ZIP integrity PASS |
| Swiss001_LSZS_SwissALTI3D_SourceTiles.zip | 38 MB | 982601128b0d328b65aa4d4b24bcd5d1458bb5718dea35fdb95cbff033c7ac0c | ZIP integrity PASS |

## Checkpoint contents and test status

- Recovery baseline: Stage 301–305 Godot source snapshot.
- Six Godot 4.7.2 parser-fix scripts were applied.
- 40 GDScript files are present.
- OSM converter Node.js regression tests: PASS.
- Godot parser/runtime test: NOT RUN (Godot executable unavailable in the preparation environment).
- Real LSZS DEM is supplied separately as the SwissALTI3D source ZIP; it has not yet been converted into the runtime heightmap.
- Do not treat this checkpoint as FS 1.0 or as verified Android-ready.

## Important

This branch is a recovery index only, not a replacement for the original project archive. The two ZIP files must still be uploaded as binary assets before this branch can serve as a complete, self-contained recovery point.
