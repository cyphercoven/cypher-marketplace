# NeoTerra current plan and reference contract

Documentation reconciled: 2026-11-29. This guide records source-backed requirements, not a new runtime test or execution permit.

## Current authority and proof

Find the active project checkout; read its AGENTS.md and STATUS.md before choosing tools. For CypherCharacter-StageAPI read docs/HANDOVER-1822-RECONCILIATION.md, reference/project-docs/aria-likeness-handover-1822.md, .agents/skills/metahuman-stage-implementation/SKILL.md, .agents/skills/neoterra-reference-implementation/SKILL.md, docs/agent/asset-reference-contract.md and docs/agent/aria-assets-run-lessons.md. Read the current character, scene and node briefs identified there. These sources outrank older exports or installed guidance; the 18:22 handover supersedes the stale 16:42 export.

Recheck current live script hashes before real-script proof and release. Immutable snapshots may contain retired code and character-specific destructive wrappers: never execute them wholesale. Use only authorised parameterised adapters and preserve owner gates, cancellation and private-job admission. Source presence, schemas, offline fixtures and reported manual findings are not a deployed runner, real-script POC acceptance, technical export equivalence or completed animation. Keep publication, installed adoption and loaded guidance separately verified.

## Current MetaHuman branch

1. Require adult=true and integer age_years>=18. Preserve registered reference hashes, camera matrices/landmarks, metric scale authority, uncertainty and lineage.
2. Derive head scale from the metric full-body photo, preserve its body neck, and use head views for face/head shape. Independently generated sheets may disagree: choose one authority per property and gate head outlines above the chin. MediaPipe on clay is not a likeness gate.
3. Keep CPU SAM masks/head_split preparation, receipts, view lineage and overlap explicit. Do not silently move it to GPU.
4. Unreal From Custom Mesh / Head And Body creates the character. Use the current local front-only Identity substep (ID_AZIMS=0) through grounded validated adapters. Do not enable all-five-frame tracking. Side shape comes from scan evidence.
5. Body-state posed DNA, Identity head/eyes/teeth buffers and id_merge assembled geometry are distinct outputs. Validate hashes, units, topology/counts, finite coordinates, frames and lineage. ExportPosedDNA does not embed Identity face state. Rig explicitly consumes assembled geometry with body DNA; reopen and inspect output.
6. Refine likeness with existing database-bounded Unreal Move/Blend/Head Sculpt region controls, driven by reference error maps: ears, jaw, chin, nose. Do not invent another C++ solver, per-vertex pins, scan_warp, wrapping, NICP or retired fitters. A historical filename does not authorise a fitting path. Do not claim queued ear/nostril setters already exist.
7. Poly Hammer convert_to_dna is rigging only. Keep rigging, reference texture projection, lighting match and control-rig proof separate. Preserve registered MetaHuman vertex count/order, UV layout and correspondence; generic retopology, GNM mouth replacement or custom-rig recipes do not govern this branch.
8. Keep one existing worker and queue. Comfy GPU inference completes before the CPU launcher calls the worker; do not add another service, queue or worker GPU lease. Keep the owner-reviewed head source unchanged while its own review is pending.

Historical add-on/version observations in the main guide remain historical evidence, not proof of a current adapter. Measure neck seams against declared units/tolerances over bounded affected controls and poses; do not infer exact-zero residual for all sliders. For registered character hair build a new groom on the final character head and export Alembic; only that same character's earlier custom groom may be restyled. Stock grooms are pipeline tests.

Keep the originating custom Rigify/hm08 route separate; do not mutate it or claim interchangeability. Generic custom assets retain their appropriate existing modelling, retopology and baking methods. For the proven registered decal lookup, measure cage per decal, bake with margin 0 and pad edges afterwards; ordinary custom-asset bake margins are a different path. Verify folds, UV seams and target renderer conventions.

## Stage comparison and hand-off evidence

Compare registered source/approved reference, prepared/split input, Unreal fit, bounded refinement, assembled geometry/Identity/body-DNA hand-off, rigged/posed result, texture/lighting result, saved/reopened file and export/reimport as separate states in the actual authorised route. Preserve input/output hashes, units, topology, camera/pose, uncertainty and lineage at each boundary. Use matched views against approved references and the preceding passing stage; include mark/hair variants and closed/released/open clothing/prop states. A later attractive render cannot retroactively establish an unverified earlier stage.

## Overview and construction references

Use latest owner-approved references and written decisions. Keep the project stylised 3D game render baseline: believable anatomy, softly sculpted features, readable silhouettes, tactile specific materials and soft directional studio lighting. Preserve character faces/proportions, physical scale, identifying details and equipment outside the requested change. Keep matched scale/framing, neutral lighting and plain backgrounds for reference views.

Overview exports are 1024 square and use Approve. Publish only complete internally QA-passing current sheets; keep pending fixes, failures and superseded records outside owner navigation and counts. The separately authorised mannequin/native-crop workflow retains its own Approve for upscaling gate. Do not transfer that gate to overviews or infer bulk-generation permission. In separately scoped production/native-guide review, a current Needs revision image may remain until its actual replacement; technical contact sheets are not overview approvals.

Clothing needs matched isolated layers, separate materials/texture details and individually isolated sewn/constructed pieces such as buttons, pockets and patches, plus assembly/placement context. Carried items and jewellery require front/back and meaningful sides for depth, attachments or asymmetry. Keep full silhouettes and straps inside panels; use companion sheets instead of unreadable thumbnails.

Assume usable storage opens, including bags, pouches, jacket pockets and cargo/combat side pockets. Show closed, released and open states with empty cavities, floors, lining, gussets, compartments and accessible mouths. Separate closure belt from carrying strap; isolate frame, buckle pin, keeper, flaps, body panels, dividers and lining as applicable. Match through-hole counts/positions on both belt faces. Give each physical panel one owner: an assembly group is not an extra closed shell duplicating detached gussets. Record stable part/material/state IDs, moving/fixed attachments, sewn flex hinges, release order and clearance checks in external JSON.

A true overhead uses a vertical parallel camera without exterior front elevation. A side cutaway removes the near side/gusset and retains front/back walls in profile. Inspect the exact caption and panel bounds before rejecting a projection; neighbouring oblique states are not counterevidence.

All scars and identifying birthmarks use isolated skin textures/patches plus external placement JSON. Leave unknown anatomical side, physical size, anchors and mesh/UV binding null. Keep approved natural birthmark appearance distinct from retired injury-scar imagery and from proposed lore names or interpretation. Use actual source pixels in source-labelled panels; erosion alone does not establish symbolism.

Keep owner decisions append-only and bound to final exact SHA-256 after composition. Reapply unchanged decisions by digest; do not transfer approval to regenerated bytes, extracted textures, models, rigs or lore. Appearance approval is not calibrated PBR maps, weights, collision, animation or technical acceptance. Keep artwork, character data, exact decisions, models, paid dependencies and credentials outside source control.

## Capture, correction and delivery lessons

Start failures from the closest verified successful sibling; compare the real execution path, inputs and permissions to find the earliest divergence. After two failed fixes diagnose before another approach.

Inspect/hash exact ordered image references. On the verified Windows path use conversation-image attachments when local file-reference transport fails; distinguish pre-provider rejection from a provider-accepted output. Capture the native URL before optional output hints/display, persist bytes in the same cell and hash them. Recover an already returned image before authorising another generation. Use the proven PowerShell persistence path when filesystem REPL operations hang.

For local edits protect unchanged pixels, verify RGBA outside the patch and hash the composed result. Source-labelled panels need exact source crops. After repeated fabric drift improve the evidence with an actual fabric crop or known-good sibling instead of lengthening the same failed prompt. Do not relabel real cavity, camera, part-ownership or through-hole failures as passing.

Deliver self-contained HTML with exact embedded current images, and whitelist current release files/metadata in requested archives. Verify embedded bytes and archive hashes. Confirm the actual delivery path reaches the owner; use an authorised Downloads/device copy if chat links fail. Retain raw attempts internally, not in the owner release.
