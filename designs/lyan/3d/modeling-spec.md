# Lyan — 3D Modeling Specification

This document translates the character brief into a practical mesh-building plan. It is not a finished mesh or a claim that a model has been rendered.

## 1. Scale and coordinate convention

- Character height: 1.72 m, including hair.
- Ground plane: Z = 0.
- Vertical axis: Z.
- Character faces toward negative Y in the default front-facing setup.
- Character centerline: X = 0.
- Apply consistent real-world scale before rigging and export.

The proportions should be stylized and youthful, but not chibi. Preserve a natural head-to-body relationship and avoid oversized hands or feet.

## 2. Mesh organization

Keep separate, clearly named mesh objects or mesh groups for:
- body base;
- head and ears;
- upper and lower eye components;
- eyebrows and mouth;
- hair cap and individual hair clumps;
- shirt and collar;
- blazer shell, lapels, cuffs, and trim;
- tie;
- trousers;
- shoes;
- glove;
- school emblem.

Separate garment layers where needed to prevent intersections. Use clean topology around shoulders, elbows, knees, wrists, neck, and fingers.

## 3. Topology requirements

- Prefer quad-based edge flow for deforming body and clothing regions.
- Use supporting loops around joints and silhouette-critical edges.
- Avoid long thin triangles, accidental non-manifold edges, duplicate internal faces, and self-intersections.
- Keep the face topology suitable for facial expressions.
- Hair clumps should be separate controllable forms with tapered ends and varied widths.
- The hands must have distinct fingers and a thumb; do not use a single mitten mesh.
- Keep the blazer hem, lapels, cuffs, and tie readable in silhouette.
- Use weighted normals or equivalent shading cleanup where appropriate.

## 4. Hair construction

Build the hair from a fitted base/cap plus multiple overlapping clumps:
- back and side masses establish the medium-length silhouette;
- crown clumps create controlled messy volume;
- front locks form the long uneven fringe;
- at least one major fringe section partly covers one eye;
- smaller locks break up the silhouette without making it spiky.

Do not merge all hair into one smooth helmet. Do not make every strand a separate hair-thin polygon.

## 5. Clothing construction

### Blazer
Model the blazer as a distinct outer garment with visible thickness at the lapels, cuffs, hem, and opening. Keep the trim narrow and consistent. Add the small shield/cross emblem as a separate detail or clean surface feature.

### Shirt and tie
The shirt should be visible at the collar and front opening. The tie should sit between shirt and blazer, with a relaxed knot and loose hanging shape.

### Trousers
Use separate left/right leg forms with enough geometry for natural folds and a clean silhouette. Avoid excessive wrinkle noise.

### Shoes
Model recognizable soles, uppers, and openings. Keep the finish restrained.

### Glove
The glove should conform to the hand and show finger structure, palm volume, and a defined cuff. Keep it dark and practical.

## 6. Material slots

Suggested material names:
- `MAT_Skin`
- `MAT_Hair_BlackPurple`
- `MAT_Eye_DarkGray`
- `MAT_Brow`
- `MAT_Shirt_White`
- `MAT_Blazer_Black`
- `MAT_Blazer_Trim`
- `MAT_Tie_Dark`
- `MAT_Trousers_Black`
- `MAT_Shoes_Black`
- `MAT_Glove_Dark`
- `MAT_Emblem`

Use separate roughness values so fabric, hair, leather-like glove, and shoes do not all look like the same plastic material.

## 7. Rig readiness

The eventual asset should support:
- head and neck rotation;
- shoulder, elbow, wrist, hip, knee, and ankle articulation;
- finger articulation where practical;
- subtle facial expression controls or blend shapes;
- hair clump secondary motion if the chosen engine supports it.

Keep deformation loops around joints and avoid garment meshes that fuse into the body.

## 8. Presentation and quality checks

Before approval, inspect:
- front, side, back, and three-quarter silhouettes;
- face readability with the fringe in place;
- hair intersections with eyes, ears, and blazer collar;
- blazer and tie layering;
- glove and finger anatomy;
- foot contact with the ground;
- shading artifacts and mesh intersections.

## 9. Export target

Preferred eventual interchange format: GLB, with named mesh parts, PBR materials, correct scale, and a neutral rest pose. Keep a native editable project file as well when a modeling application is available.

## 10. Explicit non-goals for this stage

- No game implementation.
- No animation system.
- No combat equipment or weapons.
- No changes to other TWOR characters.
- No internet image sourcing or generated image references.
- No claim that GitHub itself can render or create a finished 3D mesh.
