# Vivo Y300 5G (`Y300`)

1:1 scale **Vivo Y300 5G** 3D models (`163.23 mm × 75.93 mm × 7.95 mm` Titanium Silver / `7.79 mm` Emerald Green & Phantom Purple) with reflective 2.5D metallic rails, USB-C port, speaker grille, SIM tray, multi-element optical rear cameras, and a real squircle **Aura Light** emitter (`KHR_lights_punctual`).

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
