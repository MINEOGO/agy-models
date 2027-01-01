# agy-models

A collection of lightweight, studio-grade, self-contained **`.gltf`** 3D models optimized for **60 FPS on 150+ GFLOPS mobile GPUs** (Three.js, WebGL, Blender, Godot, Unity).

Every file is a **single-file JSON `.gltf`** with embedded base64 textures/buffers, PBR `MeshStandardMaterial` definitions, `extras` configuration metadata, and extensions (`KHR_lights_punctual` / animations) so you can customize looks and behavior directly inside one file.

![agy-models 3D Showcase](./All_33_Models_Showcase.png)

## Models

| Directory | Files | Description |
| :--- | :--- | :--- |
| [`MaoMao/`](./MaoMao/README.md) | `MaoMao.gltf`, `MaoMao_rigged.gltf` | Chibi Maomao 3D anime figurine (static T-pose & 26-bone rigged skeleton) |
| [`Y300/`](./Y300/README.md) | `titanium_silver_screen_*.gltf`, `emerald_green_screen_*.gltf`, `phantom_purple_screen_*.gltf` | Vivo Y300 5G with multi-element camera optics & real Aura Light emitter |
| [`iPhoneDuo/`](./iPhoneDuo/README.md) | `iPhoneDuo_Natural.gltf`, `iPhoneDuo_Desert.gltf`, `iPhoneDuo_Black.gltf` | Foldable 3-display iPhone Duo with `FoldCycle` animation & mirror Apple emblem |

## How to Use

### 1. Three.js (`GLTFLoader`)
```js
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';

// Bake RoomEnvironment once for crisp metallic/glass reflections at 60 FPS
const pmrem = new THREE.PMREMGenerator(renderer);
scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;
pmrem.dispose();

const loader = new GLTFLoader();
loader.load('./iPhoneDuo/iPhoneDuo_Natural.gltf', (gltf) => {
  scene.add(gltf.scene);

  // Read embedded customization metadata from `extras`
  console.log(gltf.scene.userData);

  // Play built-in animations (e.g. FoldCycle on iPhoneDuo)
  if (gltf.animations.length > 0) {
    const mixer = new THREE.AnimationMixer(gltf.scene);
    mixer.clipAction(gltf.animations[0]).play();
  }
});
```

### 2. Customizing Directly in the `.gltf` File
Open any `.gltf` in a text editor or JSON tool:
- **Behavior & Metadata (`nodes[0].extras`)**: Edit `variant`, `screenOn`, `auraColorA`, `auraColorB`, `foldDegrees`, `spinSpeed`, etc.
- **Materials (`materials[]`)**: Tweak `baseColorFactor`, `metallicFactor`, `roughnessFactor`, or `emissiveFactor`.
- **Lights (`extensions.KHR_lights_punctual`)**: Adjust the Vivo Y300 Aura Light's emitted color and intensity.
- **Screen / Surface Textures (`images[]`)**: Replace any embedded `data:image/png;base64,...` URI with your own screenshot, UI, or texture path.

### 3. Blender / Godot / Unity
Import any `.gltf` directly via **File → Import → glTF 2.0 (`.glb`/`.gltf`)**. All textures, skeletons, and keyframed animations unpack automatically.

## License
Released under [The Unlicense](./LICENSE) by **mineogo**.
