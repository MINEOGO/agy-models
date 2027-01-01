# MaoMao

High-detail 3D **Chibi Maomao** anime figurine with multi-layered Hanfu clothing, braided twin-tails, kanzashi hairpin, Cat `:3` features, and procedural PBR fabric/hair/skin textures.

## Files
- **`MaoMao.gltf`**: Static T-pose mesh (all skinned parts baked to static meshes for lightweight display).
- **`MaoMao_rigged.gltf`**: Full **26-bone hierarchical T-pose skeleton** (`root`, `pelvis`, `spine`, `chest`, `neck`, `head`, `clavicleL/R`, `upperArmL/R`, `forearmL/R`, `handL/R`, `thighL/R`, `shinL/R`, `footL/R`, `braidL/R`, `charm`, `tail1..3`) with `SkinnedMesh` arms, legs, socks, and volumetric Pipa sleeves.

## Customization
- Root `extras` (`userData`): `{ "modelType": "chibi-maomao", "rigged": true/false, "mode": "cat", "spinSpeed": 0.45 }`.
- Compatible with Mixamo humanoid retargeting (`gangnam`, `samba`, etc.) onto the 26-bone skeleton.
- Released under [The Unlicense](../LICENSE) by **mineogo**.
