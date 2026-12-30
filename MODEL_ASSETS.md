# Yuna studio character

The game loads `yuna-studio.glb` via Three.js GLTFLoader. The GLB was exported in Blender from a fitted adult MakeHuman mesh, with separate visible skin and clothed meshes, an articulated skeletal rig, and two named shape keys (`UpperSilhouette`, `LowerSilhouette`) used by the 24 main and eight secret-route appearance stages. Only skin visible with clothing is retained. The older procedural model remains a loading/error fallback.

## Source and license

- MakeHuman core mesh and adult target files: https://github.com/makehumancommunity/makehuman — graphical assets released under CC0.
- MakeHuman system clothing, shoes, hair, eyes, eyebrows, eyelashes, and skin texture: https://www.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html — authors listed as makehuman_system; system asset pack CC0.
- Pack URL: https://files.makehumancommunity.org/asset_packs/makehuman_system_assets/makehuman_system_assets_cc0.zip
- Adaptations: fitted pose, modified color palettes, visible-skin mesh filtering, texture processing, skinning, morphs, GLB export, lighting and in-game controls.

The 3D summer pajamas are a lavender tee, shorts, and coordinated lounge shoes; the 2D wardrobe illustrations include individually rendered studio frames and the classic portrait artwork. Lighting is image-based using a locally generated studio environment, plus direct lights and shadows. This is a realistic game character, not a photographic body scan.

## Browser verification

Switch to 3D, select **Full body** or **Face close-up**, and open **Rendering diagnostics**. The status explicitly distinguishes a rendered studio GLB from the older fallback. A successful studio frame reports WebGL version, visible mesh parts, rendered triangles, and approximate frame rate. The **Test movement** and **Pause physics** buttons drive or pause the motion, with hair-tip secondary movement and interactive physics objects. Both routes use the same studio renderer and wardrobe.

## Expanded appearance update

The main route uses 24 increasingly broad full-figure shapes. The eight secret-route chapters use a lower-led curve (lower shape progresses faster than upper). The final silhouette is substantially fuller than the original game model. Mesh deformation is applied consistently to exposed skin, garments and shoes, with normal deltas exported for more consistent lighting. Skin has higher-resolution color and subtle normal textures; clothing has detailed fabric normals. The model remains a rigged game character, not a photogrammetric scan.

Four sprite atlases provide 128 matching static stage illustrations (24 main stages and eight secret chapters, each in all four outfits) rendered from the same fitted model in Blender. The default 2D view uses these; classic portrait art remains available as an alternate style, at five milestones.

## Illustrated memory route and articulated walking update

The default 2D mode now uses independent generated photographic-style art, not screenshots or renders of the 3D character. Four 4×6 contact sheets provide 96 individual appearance portraits, 24 per outfit. The twelve secret chapters select twelve distinct outfit portraits from those sheets and have a separate 3×4 photo-story sheet of chapter illustrations. The original classic portrait art remains an alternate selection.

The updated `yuna-walk.glb` has fourteen bones, including spine, bilateral thigh, shin and foot joints. Stage geometry and normal fitting are computed when the stage changes. The in-place walk cycle uses alternating steps, knee flexion, counter-swinging arms and a subtle pelvis/spine shift, with slower steps for broader silhouettes. A damped follow-through system provides restrained hair, cloth and posture motion. The optional animation speed and motion toggle are render controls; this is an approximate game rig, not physically simulated human anatomy or a photogrammetric scan. The opaque pajamas retain coverage and have stage-dependent fit styling and material tint.

## Route gallery and swimwear expansion

Sixteen additional independent photographic-style contact sheets contain 204 new portrait panels: 12 chapters in each of five outfits for each of the three bonus paths, plus 24 main-path athletic swimwear portraits. The lower and upper routes use distinct full-body silhouettes, while the curve-style route uses moderate proportional shaping at a broadly stable build. Route Gallery allows unlocked chapter review, outfit switching, and enlarged images; Cheat Menu can preview every chapter without modifying progression. The 3D routes reuse the existing articulated rig and silhouette fitting. The opaque teal athletic swim top and shorts reuse the fitted lounge-set geometry with a different color; no new standalone swimwear mesh or photogrammetric scan is included.

## High-resolution artwork refresh

All 300 active photo-style character portraits and 12 secret chapter scene images have been regenerated as 512×512-pixel panels, delivered through 52 six-panel WebP atlases. This replaces the former 256×256 main-path tiles and 362×362 bonus-path and scene tiles. Five classic-illustration sheets also provide 25 active illustrated milestones, including swimwear. The new artwork preserves the original clothing themes and route order, with minor pose, silhouette and facial-detail differences inherent to re-rendering. All original source atlases are available as high-quality re-encoded fallbacks. The live portrait, sidebar portrait, gallery thumbnails, full-screen previews and story album all use the same route/stage-aware lookup. Existing saves and 3D model assets are unchanged.
