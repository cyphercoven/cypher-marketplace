---
name: cypher-animation
user-invocable: false
description: Cypher character and reference pipeline work: NeoTerra overviews and facial-action references, modular clothing and props, skin marks, Unreal MetaHuman fitting and DNA hand-offs, Blender rigging/grooms, lip-sync, mocap, animals, rendering and verification. Load before character reference or construction work, choosing a fitting/rigging route, writing bpy or Unreal adapters, or judging character output.
---

# cypher-animation — character references, MetaHuman and custom rig pipelines

For non-trivial pipeline architecture or implementation planning, load `cypher-systems-thinking` to connect proposed stages and tools to system goals, documented architecture and the complete asset-to-render outcome. Reuse the current system view during individual asset work.

PURPOSE: one place for how we make characters move in Blender without a screen: the API facts for the build we
run, the craft rules that make motion read as real (or stylised on purpose), and the checks that prove it.
CONVENTIONS: SKILL.md is the route map and the hard rules; every detail is in `references/` beside this file.
Blender **5.2 LTS** is the default. **4.2 LTS** is used only for UniRig, whose environment pins `bpy==4.2`.
AGENT NOTES: Infra facts (which guest holds the rig workspace, its paths, the GPU queue) come from the run's
status doc or the gateway at run time, never from this file. `$R` below means the rig workspace root.
Material adapted from MIT-licensed sources is attributed in `references/sources.md`. These snippets were run on
Blender 5.2.3 on 2026-11-01: slotted action + `fcurves_for`, shape-key add/write, Rigify cat generate, weight
count, voxel remesh, `BakeOptions`, the GPU device pick, the compositor group. Re-run them after an upgrade.

## When to use

Load this skill before you write or run any `bpy` script, rig or weight a mesh, add shape keys or a mouth,
drive lip-sync, key or bake animation, retarget motion capture, rig or animate an animal, or render and
review character footage. For a GPU job also follow the queue rules in **cypher-ops**; for anything that
needs a credential use **cypher-secrets**.

## Select the current character route

Read [NeoTerra current plan and reference contract](references/neoterra-current-plan.md) for MetaHuman, NeoTerra overview/construction, skin marks or reference-pack work. Read the active project's AGENTS.md, STATUS.md and latest verified handover first. For CypherCharacter-StageAPI the preserved 18:22 handover supersedes the stale 16:42 export. Recheck live source hashes before real-script proof and release; historical tool evidence below is not current adapter proof.

The current MetaHuman branch uses metric-photo scale and preserved body neck, CPU SAM/head_split, Unreal From Custom Mesh / Head And Body and local front-only Identity. Keep posed body DNA, Identity buffers and id_merge geometry distinct. Use bounded existing Unreal region controls for likeness; convert_to_dna is rigging only. Never substitute wrapping, per-vertex pins, scan_warp, NICP, generic Rigify/GNM replacement or topology-changing retopology for this branch. Preserve its vertex counts/order and UV correspondence. Generic recipes below apply to separately scoped custom rigs.

Keep one existing worker/queue and sequence Comfy GPU inference before its CPU launcher. A generic GPU-queue recipe below does not authorise a second queue or worker GPU lease. Do not change an owner-reviewed head source while its review is pending. Overview approval does not approve a technical model, runner or animation.

For neutral identity views, facial-action boards or expression/rig comparisons, read [the facial reference standard](references/facial-reference-standard.md). Its custom sixteen-action set separates design targets from actual same-rig technical proof; it does not add Identity solver frames or generation permission.

## Existing tools first (owner rule, 2026-11-27)

1. **Before any new task, look for a tool that already does it**, in this order: the table below; Blender's
   built-in tools and bundled node assets; the installed Poly Hammer add-ons; then a web search for an add-on.
   Build by hand or write a script only when that search finds nothing that fits, and say so in the run notes.
2. **This skill updates itself.** When a tool is found and proven for a task, add it here in the same session:
   the task, when to use it and when not, the exact operator names, the Blender version it ran on, and whether
   it runs headless. Record tools that were tried and failed too, with the reason. Only what you ran and saw work.

After the current Unreal fitting and explicit geometry hand-off, use the Poly Hammer add-ons (Character DNA Pro, Character Control Rig, Character
Assembly) before modelling, rigging or grooming by hand. They are installed as user extensions, so **do not
pass `--factory-startup`** when you need them (it disables user extensions). Run as the user that owns them.

| Task | Use | Headless on 5.3.0 (2026-11-27/28) |
|---|---|---|
| Whole character from DNA, grooms (Alembic), clothes (FBX), materials | `character_assembly.import_manifest(filepath=<dir>/CharacterAssemblyManifest.json)`; the file name must be exactly that. Alembic components are assumed Unreal-authored (centimetres, Unreal axes): a groom exported from Blender needs `"scale": 1.0, "source_space": "blender"` on its component, or it lands 100x out and rotated | yes: DNA + a Blender-authored groom (`wm.alembic_export`) in ~10 s, groom bound to the head surface ("Deform on Surface", `groom_group_id`); an FBX garment skinned to the body rig (`export_scene.fbx` of garment + body rig) lands as `<name>_<component>`, parented to `<name>_body_rig` with an Armature modifier and the `clothes` material. Posed through the control rig, garment and groom follow the body (shirt 196.6 mm vs body 194.1 mm, render looked at) |
| Import MetaHuman head + body DNA | `character_dna_pro.import_dna(filepath=<head.dna>, include_body=True)`; add `import_region_vertex_groups=True` for Epic's face/scalp regions (`REGION_*`) | yes, ~5 s |
| Posing control rig | imported armatures selected + active, then `character_control_rig.generate_metarig()`, `generate_control_rig()`; pose the Rigify controls (`torso`, `chest`, `hips`, `*_fk`, ...), never the DNA rig's bones (they follow the control rig by constraints) | yes, ~7 s, also after `import_manifest` in the same run |
| Collision bodies (cloth, hair, contact) | `character_control_rig.fit_collision_bodies()` with the control rig active | yes; it reports head/body rig joint mismatch, check it |
| Contact meshes | `use_dna_contact_meshes`, `check_contact_meshes` | no: poll fails with only the rig active |
| Edited head/body back to a new DNA | `character_dna_pro.convert_to_dna()`: inputs must keep the base MetaHuman vertex count and UV layout (copy the base meshes, reshape them: sculpt, modifiers, shape keys; apply transforms). Set the converter's scene settings (`editors.converter.properties.get_converter_properties`): the template's `head`/`body` rows get `scene_object`, plus `new_name`, `new_folder`, `pose_normalization`. Rigging only: it does not fit likeness or arbitrary meshes. Use the current Unreal Head And Body/Identity route above; do not introduce a wrap or manual Blender fitter | yes, 5.7 s; re-imported body matched the edited mesh to 0.0 mm |
| Face/shape tweaks inside a DNA | `character_dna_pro.shape_key_*`, `rce_*`, `transfer_shape_keys`, `transfer_weights` | not yet run |
| Hair (owner rule 2026-11-28) | every incoming hair asset is **built new**: Blender hair curves on the MetaHuman head (`object.curves_empty_hair_add`, Nodes modifier "Generate Hair Curves" from `<blender>/<ver>/datafiles/assets/nodes/procedural_hair_node_assets.blend`, Density Mask = attribute of a scalp group built from `REGION_*Hair*` + `REGION_*Sideburn`), exported as Alembic with MetaHuman groom attributes, assembled through the manifest. Exception, same character only: that character's own earlier custom groom may be reused when cutting and restyling it (trim, re-comb, clump, curl, redistribute) reaches the new style. A different character always gets its own new custom groom. An existing MetaHuman groom (`.abc`) is used only to test the pipeline end to end before pilot assets arrive, never as a character's hair | authoring and Alembic round trip yes; bundled-node styling (Displace, Shrinkwrap, Smooth, Clump, Noise) runs but is not a usable style without guide curves from the hair spec |

## The five hard rules

1. **Inspect the API, don't guess.** Most training data is Blender 2.8–4.x and is wrong for 5.x. Before using
   an attribute, socket or enum you have not used on this build, introspect it (`references/execution.md` §4; re-probe after upgrades, `references/api-4x-5x.md` §3).
2. **Real reference, never guessed geometry.** Teeth, jaws, mouths, gaits and expressions come from a real
   model, scan, dataset or footage (GNM head, a skull scan, Muybridge, mocap). If you are about to tune a
   made-up shape for a second time, stop and find the real asset. Two attempts at one symptom, then diagnose.
3. **The metarig (or the source rig) is the truth; the generated rig is disposable.** Fix placement, roll
   and parameters in the metarig and regenerate. Never hand-edit a generated rig you will regenerate.
4. **Nothing is done until you have looked at a render of it.** Exit code 0 means nothing: `blender -b`
   returns 0 even when the script raised, and numbers have passed while the render showed broken arms.
   Every stage ends with a contact sheet you have opened (`references/render-and-verify.md`).
5. **Respect licences.** Use only motion, models and code whose licence you have read. Many video-to-motion
   tools chain to the non-commercial SMPL body model (`references/mocap-and-retargeting.md` §2).

## Execution model (detail: `references/execution.md`)

The command below is a pure-bpy/custom-rig example. Omit --factory-startup for owned user extensions, as above, and follow the current MetaHuman worker/adapter admission rather than launching this example as an alternative pipeline.

```
blender -b [file.blend] --factory-startup --python-exit-code 1 -P script.py -- <args>
```

- `-b` first; arguments run left to right, so the `.blend` comes before `-P`. Script args follow `--` and are
  read from `sys.argv[sys.argv.index("--") + 1:]`.
- One job per process. Print one machine-readable result line (`RESULT {...}` JSON) and judge the run by its
  outputs, not the exit code. Write outputs to a scratch dir, never next to the inputs.
- Prefer the data API (`bpy.data`, `bmesh`, numpy `foreach_get/foreach_set`) over operators. When an operator
  is unavoidable, use `with bpy.context.temp_override(...)` and check it returned `{'FINISHED'}`.
- Not available headless: `render.opengl` (use a Workbench render), viewport operators, brush strokes, modal
  operators, `anim.keyframe_insert` (use `datablock.keyframe_insert`). `paint.mask_flood_fill` and
  `sculpt.mesh_filter` crash. EEVEE needs a GPU context; on a box with no display use Cycles or Workbench.
- Heavy GPU renders go through the GPU queue; CPU Cycles smoke tests do not.

## 4.2 vs 5.x — the facts that bite (detail: `references/api-4x-5x.md`)

| Area | 4.2 | 5.2 |
|---|---|---|
| New shape key value | 0.0 | **1.0** — set `kb.value = 0.0` after every `shape_key_add` |
| Animation data | legacy `action.fcurves` (slots arrived in 4.4) | `action.fcurves` gone; use the slot's channelbag |
| Mix Shader / ColorRamp factor input | `Fac` | `Factor` |
| Compositor | `scene.node_tree` | `scene.compositing_node_group` + `NodeGroupOutput` |
| EEVEE engine id | `BLENDER_EEVEE_NEXT` | `BLENDER_EEVEE` |
| File Output node | `base_path`, `file_slots` | `directory`, `file_name`, `file_output_items` |
| `material.use_nodes` / `world.use_nodes` | normal | deprecated (removed in 6.0); new ones already have nodes |
| `bgl` | deprecated | removed; use `gpu` (`gpu.init()` in background) |

Same on both: Principled BSDF v2 names (`Emission Color`, `Subsurface Weight`, `Specular IOR Level`, ...);
`mesh.use_auto_smooth` absent (use Smooth by Angle); Rigify ships but is off on factory startup.

## Context rules (detail: `references/execution.md` §3)

Check the mode first; set **both** active and selected; re-set them between operator calls; update the
dependency graph before reading evaluated data; flush `bmesh` edits back (`bmesh.update_edit_mesh` in Edit
Mode, `bm.to_mesh` + `me.update()` otherwise); write the rotation property that matches `rotation_mode`;
keep the reference returned at creation (names auto-suffix `.001`).

## Importing TRELLIS GLBs (detail: `references/rigging.md` §1)

TRELLIS gives one closed skin with one texture. After `import_scene.gltf` the model is Z-up and **faces -Y**.
Expect: vertices split at UV seams (weld for any smoothing, write back through the weld map), creases that
fold inside-out (find them in plain-white renders, patch them), and too few face texels (paint the face from
the source portrait on a second UV set). Apply scale/rotation before rigging. Save `.blend`, not `.glb`,
between stages: vertex groups that are not bone names do not survive a glTF export.

## Rigging (detail: `references/rigging.md`)

The generic UniRig/Rigify and voxel-proxy workflow here is for custom rigs. Registered MetaHuman geometry/DNA follows its explicit hand-off and owned control-rig path; do not replace its topology, rig or face with these recipes.

- **UniRig** (4.2 env) for an automatic skeleton + skin on AI meshes; check the bone roles it found.
- **Rigify**: enable the add-on, add a metarig (`human`, `basic_human`, `basic_quadruped`, `cat`, `wolf`, `horse`),
  fit it, place joints by hand at the pivot inside the volume with knee/elbow pre-bend, generate with the
  metarig selected **and** active.
- **Auto weights fail silently.** After binding, count unweighted vertices and empty deform groups. If any,
  bind a voxel-remeshed proxy and transfer weights; strip cross-side weights; clean, limit, normalise.
- Then stress-pose and look at the joints.

## Shape keys, face and GNM mouths (detail: `references/face-and-lipsync.md`)

ARKit 52 for capture-driven faces, the 15 Oculus visemes for engine lip-sync, Rhubarb's A–H/X for our
custom-rig pipeline. The historical custom human mouth is the GNM head (Google, Apache 2.0): `c3_face.py` → `c4_gnmfit.py` → `c4_mouth.py`
swap in real lips, teeth, tongue and mouth sock as shape keys `gnm_<name>`; `c2_anim.py` drives them.
Keys are deltas from Basis, 0–1, no head motion inside a face key; correctives are driven by the keys they fix.

## Lip-sync (detail: `references/face-and-lipsync.md` §4)

Rhubarb (`-f json --extendedShapes GHX`, with the dialogue text when you have it) gives timed shapes. Never
snap to each shape: shapes blend into their neighbours, lead the sound by ~3 frames at 24 fps, M/B/P close
fully for at least 2 frames before the sound, the jaw opens big only on accents.

## Animation craft and realism (detail: `references/craft-and-realism.md`)

Block in stepped poses, spline late, never convert the whole blocking at once. Timing and spacing, ease, arcs,
anticipation, overlap, secondary motion and moving holds, with numbers. For a realistic human: breathing
12–18/min, blinks ~17/min at rest and ~26/min talking (close fast, open slower), saccades with the eyes leading
the head by ~1 frame, gaze away at phrase start and back at phrase end, small weight shifts.

## Motion capture and retargeting (detail: `references/mocap-and-retargeting.md`)

BVH/FBX import, constraint-free rest-relative retarget, bake to one slotted action per clip, clean with decimate
and smoothing, loop-check. Licence first: CMU is free incl. commercial (no resale of the data); Mixamo is
royalty-free in projects (no raw-file redistribution); AMASS, Bandai Namco and SMPL-based tools are
non-commercial.

## Animals (detail: `references/animals.md`)

Rigify `cat` metarig for the cats. Cats walk in a lateral sequence (LH→LF→RH→RF), stalk low with even
footfalls, trot from ~1 m/s, and gallop rotary only. Take timing from footage (Muybridge plates are public domain).

## Rendering and encoding (detail: `references/render-and-verify.md`)

Render image sequences, then encode with ffmpeg (`libx264 -pix_fmt yuv420p`). Set `media_type` before
`file_format` (5.x). Cycles: pick OPTIX → CUDA, OptiX denoiser on OptiX. Workbench for playblasts.

## Verify (detail: `references/render-and-verify.md` §3)

Every stage: a contact sheet (front/side/¾ + extremes + close-ups) that you open and look at, plus the numeric
gates (unweighted = 0, loop pop < 0.5°, foot slip < 1 mm, hold drift ~0, all face keys at rest = 0).
Compare against the previous good run side by side when a build or script changes.

## Gotchas

| Symptom | Cause | Fix |
|---|---|---|
| `mod["Input_N"] = v` raises "id properties not supported" on a Nodes modifier (5.3) | inputs moved to an interface struct | `mod.properties.inputs.<identifier>.value = v`; names via `[(p.identifier, p.name) for p in mod.properties.inputs.bl_rna.properties]` |
| Add-on operator "could not be found" | `--factory-startup` disables user extensions | drop the flag for add-on work; keep it for pure-bpy runs |
| `generate_metarig` fails on a reopened .blend: "Update Character DNA to a version supporting canonical mesh sampling" | Character DNA's runtime state is not in the saved file | import/assemble and build the control rig in the same Blender run |
| FBX garment does not follow the body (0 mm) | exported without its armature: a rig in a hidden or excluded collection is not selectable, so `use_selection` drops it and the skin weights with it | un-hide the rig's collection, parent the garment to the rig, select both; verify by re-importing the FBX (armature present, vertex groups > 0) before using it |
| Face shows every expression at once on 5.x | new shape keys default to 1.0 | `kb.value = 0.0` after `shape_key_add` |
| `AttributeError: action.fcurves` | slotted actions (5.0) | `anim_utils.action_get_channelbag_for_slot(act, slot)` |
| Assigned action does nothing | no matching slot | set `ad.action_slot` (create one with `act.slots.new`) |
| `KeyError: 'Fac'` | socket renamed to `Factor` | index the socket or `.get("Factor") or .get("Fac")` |
| `scene.node_tree` missing | compositor node group (5.0) | `scene.compositing_node_group` |
| Bone heat failed, parent still FINISHED | non-manifold/intersecting mesh | count unweighted verts; voxel-proxy fallback |
| `rigify_generate` errors on a fitted rig | metarig not selected+active, or disjoint chain | select only it; fix joints in the metarig |
| Blender exits 0 but output missing | `-b` swallows script errors | `--python-exit-code 1`; judge by outputs |
| Render shows the dark inside of the head | TRELLIS fold-through crease | find in plain-white renders, patch |
| Hair or cloth swims through the mouth | weights or springs crossing the mouth patch | fade them out near the patch |
| Euler flip mid-turn | > 180° interpolation | quaternions, or unwrap/fix flips |
| Loop pops | first ≠ last pose; CYCLES modifier not exported | key identical ends; bake |
| Gateway refuses the command | a variable or substitution is the command word | spell the full path |
| First fetch after an edit fails its sha256 | stale transfer | fetch again; never chain `&&` after a fetch |

## Sources and licences

See `references/sources.md`: licence, copyright line and commit of every source; which text is adapted
(MIT, attributed) and which only informed the ideas (GPL, rewritten); and every cited paper and manual page.
