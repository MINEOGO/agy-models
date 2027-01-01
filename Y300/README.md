# Vivo Y300 5G (`Y300`)

1:1 scale **Vivo Y300 5G** 3D models (`163.23 mm × 75.93 mm × 7.95 mm` Titanium Silver / `7.79 mm` Emerald Green & Phantom Purple) with reflective 2.5D metallic rails, USB-C port, speaker grille, SIM tray, multi-element optical rear cameras, and a real squircle **Aura Light** emitter (`KHR_lights_punctual`).

## Renders

### Emerald Green (Screen On)
| Rear 3/4 (Aura Light) | Front 3/4 (AMOLED) | Edge & Bottom Port |
| :---: | :---: | :---: |
| ![Emerald Green On Rear](./Y300_emerald_green_screen_on_1_rear_34_aura.png) | ![Emerald Green On Front](./Y300_emerald_green_screen_on_2_front_34_display.png) | ![Emerald Green On Edge](./Y300_emerald_green_screen_on_3_edge_detail_34.png) |

### Emerald Green (Screen Off)
| Rear 3/4 (Aura Light) | Front 3/4 (Display) | Edge & Bottom Port |
| :---: | :---: | :---: |
| ![Emerald Green Off Rear](./Y300_emerald_green_screen_off_1_rear_34_aura.png) | ![Emerald Green Off Front](./Y300_emerald_green_screen_off_2_front_34_display.png) | ![Emerald Green Off Edge](./Y300_emerald_green_screen_off_3_edge_detail_34.png) |

### Phantom Purple (Screen On)
| Rear 3/4 (Aura Light) | Front 3/4 (AMOLED) | Edge & Bottom Port |
| :---: | :---: | :---: |
| ![Phantom Purple On Rear](./Y300_phantom_purple_screen_on_1_rear_34_aura.png) | ![Phantom Purple On Front](./Y300_phantom_purple_screen_on_2_front_34_display.png) | ![Phantom Purple On Edge](./Y300_phantom_purple_screen_on_3_edge_detail_34.png) |

### Phantom Purple (Screen Off)
| Rear 3/4 (Aura Light) | Front 3/4 (Display) | Edge & Bottom Port |
| :---: | :---: | :---: |
| ![Phantom Purple Off Rear](./Y300_phantom_purple_screen_off_1_rear_34_aura.png) | ![Phantom Purple Off Front](./Y300_phantom_purple_screen_off_2_front_34_display.png) | ![Phantom Purple Off Edge](./Y300_phantom_purple_screen_off_3_edge_detail_34.png) |

### Titanium Silver (Screen On)
| Rear 3/4 (Aura Light) | Front 3/4 (AMOLED) | Edge & Bottom Port |
| :---: | :---: | :---: |
| ![Titanium Silver On Rear](./Y300_titanium_silver_screen_on_1_rear_34_aura.png) | ![Titanium Silver On Front](./Y300_titanium_silver_screen_on_2_front_34_display.png) | ![Titanium Silver On Edge](./Y300_titanium_silver_screen_on_3_edge_detail_34.png) |

### Titanium Silver (Screen Off)
| Rear 3/4 (Aura Light) | Front 3/4 (Display) | Edge & Bottom Port |
| :---: | :---: | :---: |
| ![Titanium Silver Off Rear](./Y300_titanium_silver_screen_off_1_rear_34_aura.png) | ![Titanium Silver Off Front](./Y300_titanium_silver_screen_off_2_front_34_display.png) | ![Titanium Silver Off Edge](./Y300_titanium_silver_screen_off_3_edge_detail_34.png) |

## Files
- `titanium_silver_screen_on.gltf` / `titanium_silver_screen_off.gltf`
- `emerald_green_screen_on.gltf` / `emerald_green_screen_off.gltf`
- `phantom_purple_screen_on.gltf` / `phantom_purple_screen_off.gltf`

## Customization
- **Custom Screen Wallpaper**: Replace the screen texture in `"images"` (used by the front AMOLED `baseColorTexture` and `emissiveTexture`), or swap `material.map` / `material.emissiveMap` in Three.js with an image, `VideoTexture`, or `CanvasTexture`.
- **Aura Light Color & Output**:
  - Edit `extensions.KHR_lights_punctual.lights[0].color` and `intensity` in the `.gltf` to change the emitted light.
  - Edit `AuraLightRing` / `AuraLightHalo` textures or `nodes[0].extras` (`auraColorA`, `auraColorB`, `auraOn`, `auraIntensity`).
- Released under [The Unlicense](../LICENSE) by **mineogo**.
