# Yuna studio character

The game loads `yuna-studio.glb` via Three.js GLTFLoader. The GLB was exported in Blender from a fitted adult MakeHuman mesh, with separate visible skin and clothed meshes, an articulated skeletal rig, and two named shape keys (`UpperSilhouette`, `LowerSilhouette`) used by the 24 main and eight secret-route appearance stages. Only skin visible with clothing is retained. The older procedural model remains a loading/error fallback.

## Source and license

- MakeHuman core mesh and adult target files: https://github.com/makehumancommunity/makehuman — graphical assets released under CC0.
- MakeHuman system clothing, shoes, hair, eyes, eyebrows, eyelashes, and skin texture: https://www.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html — authors listed as makehuman_system; system asset pack CC0.
- Pack URL: https://files.makehumancommunity.org/asset_packs/makehuman_system_assets/makehuman_system_assets_cc0.zip
- Adaptations: fitted pose, modified color palettes, visible-skin mesh filtering, texture processing, skinning, morphs, GLB export, lighting and in-game controls.

The 3D summer pajamas are a lavender tee, shorts, and coordinated lounge shoes; the 2D wardrobe illustrations are separate assets. Lighting is image-based using a locally generated studio environment, plus direct lights and shadows. This is a realistic game character, not a photographic body scan.

## Browser verification

Switch to 3D, select **Full body** or **Face close-up**, and open **Rendering diagnostics**. The status explicitly distinguishes a rendered studio GLB from the older fallback. A successful studio frame reports WebGL version, visible mesh parts, rendered triangles, and approximate frame rate. The **Test movement** and **Pause physics** buttons drive or pause the motion, with hair-tip secondary movement and interactive physics objects. Both routes use the same studio renderer and wardrobe.
