# iPhone Duo (`iPhoneDuo`)

Foldable 3-display **iPhone Duo** 3D models built to passport CAD proportions (`167.6 mm × 120.6 mm × 4.6 mm` unfolded / `83.8 mm × 120.6 mm × 9.6 mm` folded), featuring a clip-free titanium hinge, mirror-reflective 3D Apple logo, horizontal Dual-48MP camera plateau with True Tone flash & 2×3 mic array, sculpted USB-C port, pentalobe screws, and speaker grilles.

## Renders

### Natural Titanium
| Unfolded Inner Displays | Rear Camera & Cover | Mid-Fold Hinge |
| :---: | :---: | :---: |
| ![Natural Unfolded](./iPhoneDuo_Natural_1_unfolded_front_34.png) | ![Natural Rear](./iPhoneDuo_Natural_2_rear_camera_34.png) | ![Natural Mid-Fold](./iPhoneDuo_Natural_3_midfold_hinge_34.png) |

### Desert Titanium
| Unfolded Inner Displays | Rear Camera & Cover | Mid-Fold Hinge |
| :---: | :---: | :---: |
| ![Desert Unfolded](./iPhoneDuo_Desert_1_unfolded_front_34.png) | ![Desert Rear](./iPhoneDuo_Desert_2_rear_camera_34.png) | ![Desert Mid-Fold](./iPhoneDuo_Desert_3_midfold_hinge_34.png) |

### Space Black Titanium
| Unfolded Inner Displays | Rear Camera & Cover | Mid-Fold Hinge |
| :---: | :---: | :---: |
| ![Black Unfolded](./iPhoneDuo_Black_1_unfolded_front_34.png) | ![Black Rear](./iPhoneDuo_Black_2_rear_camera_34.png) | ![Black Mid-Fold](./iPhoneDuo_Black_3_midfold_hinge_34.png) |

## Files
- `iPhoneDuo_Natural.gltf` — Natural Titanium
- `iPhoneDuo_Desert.gltf` — Desert Titanium
- `iPhoneDuo_Black.gltf` — Space Black Titanium

## Three Independent Displays
Each `.gltf` exposes three separate display meshes and materials so you can customize any screen independently:
1. **`InnerDisplay_Left`** (`Screen_Inner_Left`) — Left half of the unfolded tablet display (`UV 0..0.483`).
2. **`InnerDisplay_Right`** (`Screen_Inner_Right`) — Right half of the unfolded tablet display (`UV 0.517..1.0`).
3. **`OuterCoverDisplay`** (`Screen_Outer_Cover`) — Exterior cover display with top-right circular punch-hole camera (`UV 0..1`).

## Built-in Animation
- **`FoldCycle`** (4.0s loop): Smoothly folds/unfolds `LeftWingPivot`, `RightWingPivot`, and `HingeSpine` from `0°` (open tablet) to `180°` (closed compact phone) and back.
- Released under [The Unlicense](../LICENSE) by **mineogo**.
