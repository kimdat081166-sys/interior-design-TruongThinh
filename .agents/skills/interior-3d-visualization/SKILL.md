---
name: interior-3d-visualization
description: Develop and review 3D interior visualization, including scene briefs, modeling handoffs, camera composition, PBR materials, lighting, and render feedback. Use for dựng 3D nội thất, phối cảnh, render nội thất, phối cảnh ngày đêm, or transferring a SketchUp model to Blender. Default to the user's SketchUp and Blender workflow when no other software is requested.
---

# Phối cảnh nội thất 3D

1. Establish the source of truth for the scene. Use the approved plan, photos and reference renders to identify the fixed geometry, intended style and elements to preserve. Confirm real-world scene units from a known dimension. For modeling and rendering tasks, default to SketchUp for geometry and Blender for look development and rendering. Follow any different division specified by the user.
2. Break the scene into room shell, joinery, loose furniture and decor. Prioritize modeling visible silhouettes, physical thickness and junctions visible in the requested views. Resolve circulation and proportions in a clay or low-quality test before refining objects.
3. Plan a hero view, support views and detail crops appropriate to the space. Set camera height and field of view from the desired composition. Check verticals, awkward tangent lines, near-camera obstruction and perspective stretching. Identify the spatial feature each view must explain.
4. Specify each material by location, tone, finish, texture scale and direction. Verify PBR inputs and UV alignment where the scene is accessible. Balance daylight and fixtures using the intended day or night scenario. For night views review which surfaces are illuminated and which elements emit light. Evaluate whites, clipped highlights, shadow detail and consistent exposure across shots.
5. Prioritize review findings by effect on accuracy and visual quality. Name the view or object, observable symptom, specific adjustment and expected result. Check the final crops, output sizes and file formats against the brief.

For image edits, identify locked geometry, composition, colors, text and materials from the brief before generating a variant. Review the result against those constraints. Label AI concept imagery when handing it off alongside true renders or model files. Run an actual scene, render or export only when the required tools and project files are available. Otherwise deliver the most actionable brief, shot list or annotated review possible from the supplied material.

## SketchUp → Blender

1. Prepare a versioned export copy in SketchUp. Give major assemblies meaningful group or component names, check face orientation, and choose a known room or joinery dimension to verify after import. Export only the geometry needed for the scene.
2. Choose a format available in the installed SketchUp edition and Blender version. When FBX is available, record the export units and axis convention and include texture maps when needed. For an OBJ handoff, keep the OBJ, MTL, and texture images together. Test one textured assembly before moving the full model. [SketchUp FBX export](https://help.sketchup.com/en/sketchup/exporting-fbx-files) · [SketchUp OBJ export](https://help.sketchup.com/en/sketchup/exporting-obj-files)
3. Import into a staging collection in Blender. Measure the reference dimension before setting up cameras or lights. Check that the floor and vertical axes are correct, inspect face normals, and review UVs, texture paths and material slots on a close-up. Adjust scale or axes only if the import check shows a mismatch.
4. Keep camera and lighting setup separate from imported geometry so revisions to the SketchUp model can be staged and compared without rebuilding the render setup. Develop materials and lighting in Blender, run a low-resolution test, and verify the approved views before producing finals.
