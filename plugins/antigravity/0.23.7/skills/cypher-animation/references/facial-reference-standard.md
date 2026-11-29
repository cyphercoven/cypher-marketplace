<!-- last_verified: 2026-11-29; PURPOSE: shared facial reference standard; CONVENTIONS: project-specific targets, not calibration proof; AGENT NOTES: current adapter and production permits still govern. -->

# NeoTerra facial reference standard

Adopted 29 November 2026 for future character reference work. Apply this alongside the current character overview contract and the owner's named production authorisation. A reusable default does not resume a paused queue or authorise a cast-wide batch.

## Purpose and evidence boundaries

Keep three different deliverables distinct:

| Deliverable | Purpose | Evidence it does not establish |
| --- | --- | --- |
| Neutral identity references | Establish the intended face, age, proportions, silhouette and resting features. | A generated view does not prove metric geometry, a calibrated camera or a measured landmark. |
| Controlled facial-action references | Show the intended local changes and useful interactions when the character moves. | A contact sheet is not a scan, solved blendshape set, rig calibration or proof that a mesh can perform the action. |
| Emotional acting references | Show character-specific performance, such as happy, angry, vulnerable or determined. | An emotion name does not specify one isolated facial mechanism. |

Retain existing approved emotional studies in their acting-reference role. Add the controlled-action set as a separate companion; do not silently replace the character overview, neutral identity authority or emotional references.

Neutral remains the anchor for base face shape. Expressions move the landmarks used for fitting. Never merge lip, eyelid or brow positions from different expressions as though they described one neutral surface. The downstream builder must account for expression and jaw/eye pose separately from identity shape. Once a 3D character exists, validate the actions on renders of that same registered geometry and actual controls.

The set below is a practical project selection informed by the cited sources. It is not a published optimal minimum, the complete FACS/ARKit inventory, or a claim that Epic's MH12 label names these exact sixteen panels. It includes neutral and teeth-reference poses as well as moving actions.

## Default controlled-action set

Create two matched **1024 x 1024** review boards. Use **four columns and two rows** on each, in the reading order below. Preserve the actual provider native and digest. If the provider returns a larger square, retain it and record any uniform whole-canvas downsample used for the 1024 review export; do not describe that export as a native generation or an upscale.

Use durable subject titles, such as `CHARACTER NAME - MOUTH & JAW` and `CHARACTER NAME - EYES & FACE`, with the exact age/variant. Keep revision numbers, dates, page totals, QA and approval status in external metadata. Do not bake them into the artwork.

### Mouth and jaw board

| Order / stable action ID | Literal panel label | Target action | Modelling observation |
| --- | --- | --- | --- |
| 1 / neutral | NEUTRAL | Relaxed, eyes forward, lips gently closed, with the named pipeline's neutral jaw pose. | Baseline face proportions, lip contour, eyelid aperture, brow position and visible asymmetry. |
| 2 / teeth_rest | TEETH REST | Part the lips only enough to show the teeth in the established normal bite; keep the jaw and rest of the face relaxed. Do not turn it into a grin or clench. | Intended teeth-to-lip relationship and dental exposure; no inferred tooth dimensions or bite mechanics. |
| 3 / jaw_open | JAW OPEN | Open the jaw with relaxed lips and a stationary head. Use a clear, attainable opening rather than forced dislocation. | Jaw/chin movement, mouth opening and lower-face deformation. |
| 4 / closed_smile | CLOSED SMILE | Pull the mouth corners upwards with lips closed. Allow natural cheek coupling. | Corner trajectory, lip width and cheek/nasolabial change. |
| 5 / mouth_stretch | MOUTH STRETCH | Pull the corners horizontally; keep the lip line comparatively level rather than turning it into an upward smile. | Lateral mouth-corner movement and perioral stretching. |
| 6 / pucker | PUCKER | Project and compress the closed lips into a kiss shape. | Lip projection, volume and contact. |
| 7 / funnel | FUNNEL | Form a rounded opening with the lips, distinct from closed pucker and a simply dropped jaw. | Lip aperture, rim shape and the transition into the mouth opening. |
| 8 / lip_press | LIP PRESS | Compress the upper and lower lips together without a grin, jaw clench or unnecessary head movement. | Lip seal and compression. |

### Eyes and face board

| Order / stable action ID | Literal panel label | Target action | Modelling observation |
| --- | --- | --- | --- |
| 1 / brows_up | BROWS UP | Raise the brows while keeping the eyelids near their neutral opening. | Brow displacement and forehead deformation independently of a wide-eyed pose. |
| 2 / brows_down | BROWS DOWN | Lower/draw the brows together while keeping the mouth neutral. | Glabella and brow/orbit compression. |
| 3 / eyes_wide | EYES WIDE | Widen the eyelid opening while holding the brows near neutral. | Upper/lower lid contour and visible sclera around unchanged eyeballs. |
| 4 / eyes_closed | EYES CLOSED | Close the eyes gently, with relaxed cheeks; do not use a forceful squeeze. | Lid meeting line, closed-lid form and seal. |
| 5 / squint | SQUINT | Narrow the eyelids while retaining an opening; distinguish it from relaxed closure. | Lid tightening and eye/cheek interaction. |
| 6 / upper_lip_up | UPPER LIP UP | Raise the upper lip while minimising nose wrinkling and unrelated brow/jaw action. | Upper lip, philtrum and nasal-base relationship. |
| 7 / nose_wrinkle | NOSE WRINKLE | Wrinkle/raise the nasal region with its natural upper-lip coupling; minimise unrelated expression. | Nasal/alar deformation and characteristic creases. |
| 8 / chin_raise | CHIN RAISE | Use the chin/mentalis region to lift the lower lip. Keep the head level; this is not an upward head tilt. | Chin compression and lower-lip coupling. |

Aim for a clear, repeatable local action, not impossible anatomical isolation. Preserve natural coupling where necessary and record it. Avoid adding dramatic emotion, head tilt, gaze changes or a different lighting setup to make an action look stronger. Do not assign numeric blendshape weights from a generated image; record real control values only when an actual rig or capture supplies them.

Adapt unsupported actions to the character's established anatomy and record the reason. Do not invent human teeth, eyelids or jaw mechanics for a nonhuman design merely to fill a grid. Preserve age-specific dentition and known differences. Missing dental/interior evidence remains unknown; a plausible generated tooth is an authored design proposal, not a measurement.

## Neutral views and repeatability

- When the brief calls for a neutral shape-reference set, cover a clear head front, both three-quarter views and both true profiles for the exact character/age variant. Reuse qualified existing views. This coverage recommendation does not queue additional renders without named authorisation. Keep status and projection evidence explicit; do not mix ages or silently mirror away established asymmetry.
- Use the existing accepted neutral face as the identity authority. Keep skull proportions, eye size/spacing, nose, ears, jaw, age, skin features and hair colour consistent. Facial action may deform soft tissue; it must not redesign the underlying head between panels.
- Match head position, camera/projection, framing, baseline head size, background, skin/material treatment and soft neutral studio lighting across both action boards. Keep the head level and gaze forward except where an explicitly named action requires otherwise. Do not force a moving chin or mouth back onto the neutral bounds by stretching a panel.
- Keep hair clear of the brows, eyelids, nose, mouth and facial outline. Use the character's existing pulled-back arrangement or another declared reference arrangement; it is not an authorised hairstyle redesign.
- Prefer explicit low-distortion/orthographic renders when actual geometry is available. Record generated projections as unverified illustrative views unless genuine camera evidence establishes otherwise.
- The neutral view set is visual reference coverage. It does **not** change the current front-only local MetaHuman Identity solve, its `ID_AZIMS=0` adapter or admission gates. Add solver inputs only through the separately verified implementation path. Epic's actor-footage capture requirements must not be silently applied as new settings to this local generated-reference pipeline.

## Detail, validation and review

The two boards are review overviews, not high-resolution landmark measurement files. Retain native files and exact panel rectangles. A lawful pixel-exact crop can expose existing detail; enlargement cannot create new evidence. Commission separate qualified close-ups when the named modelling/rig consumer needs detail that is not visible in the source.

Check all of the following before owner publication:

1. Sixteen distinct, correctly labelled actions in the specified board order; no duplicate neutral panels masquerading as subtle actions.
2. Identity/age continuity and matched camera/head pose across both boards. Inspect the face itself, not just hairstyle or labels.
3. Teeth-rest versus grin; jaw-open versus funnel; closed pucker versus open funnel; horizontal stretch versus upward smile; relaxed eye closure versus squint; upper-lip raise versus nose wrinkle; chin raise versus head tilt.
4. Clear lids, lip edges and visible dental structures without doubled teeth, merged lips, altered eye colour, implausible intersections or concealed landmarks.
5. Legible labels at the actual 1024 review size. Inspect the exact caption-local panel crop when neighbouring states could be confused.
6. Actual encoded dimensions, native lineage and final SHA-256 after composition/downsampling/caption changes.

Use **Approve** for the exact passing overview images, without an upscaling-approval gate. Keep failed or pending-fix candidates in internal audit. Owner approval establishes the rendered appearance; it does not prove a calibrated face solve, valid rig, control independence or animation behaviour. Validate those separately with the native mesh/rig, matched renders and declared tests.

## Metadata and downstream use

Keep the original character master entry intact. Index the facial companions as additional reference sheets through the current documented adapter; do not assume companion parsing exists where it has not been implemented. Each board and panel needs:

- subject ID, exact age/variant, sheet ID and stable action/panel ID;
- role (`neutral_identity_reference`, `facial_action_design_reference`, `emotional_acting_reference`, or `native_rig_validation`);
- actual file, SHA-256, dimensions, source references/digests and derivation;
- panel rectangle and any recorded crop/downsample transform;
- projection/camera evidence, anatomical side, gaze, head pose and action description;
- landmark-group visibility/occlusion for canthi and lids, brows, nasal bridge/ala/tip, philtrum/vermilion/mouth corners, and chin/jaw; record hidden pupils, teeth or other structures as unobserved rather than inventing coordinates;
- intensity/coupling description, with actual rig control names/values only when measured;
- scale status and uncertainty (`appearance_only` for uncalibrated generated references);
- intended consumer, internal QA evidence, exact-image owner decision and unresolved design facts.

Do not use `facial_action_design_reference` as neutral reconstruction geometry. Do not treat an image-approved jaw opening or tooth position as a tested joint pivot, dental fit, landmark coordinate or collision result. Preserve neutral geometry, expression/deformation targets and technical validation as separate evidence.

## Optional extension set

Add actions only when the character brief or downstream consumer needs them: separate left/right mouth-corner pulls and depressors, unilateral blinks/winks, jaw left/right/forward, mouth left/right, gaze directions, cheek puff, cheek raise, lower-lip depression, lip roll and controlled compound/stress poses. Label anatomical left/right from the character's perspective and give distinct actual states their own IDs. A mirrored image is not proof of that character's independent opposite-side motion. Full facial capture, speech/visemes and an entire ARKit/FACS rig are separate deliverables.

## Research basis

The sources support neutral identity anchoring, controlled actions and separate shape/expression modelling. They do not establish that our exact sixteen-state selection is a universal minimum or that generated panels are a scan.

- [Epic: Identity Take Guidelines](https://dev.epicgames.com/documentation/metahuman/metahuman-animator-identity-take-guidelines-in-unreal-engine) specifies neutral and optional strongly recommended teeth poses for actor footage, including relaxed normal bite rather than an exaggerated grin. Capture-device-specific views belong to that workflow.
- [Epic: Expressions for Likeness Calibration](https://dev.epicgames.com/documentation/metahuman/expressions-for-likeness-calibration) supplies controlled facial actions and likeness levels. It calls for forward-facing, stable head poses and cleaned expression scans; its illustrative examples are synthetic best cases.
- [Epic: From Mesh](https://dev.epicgames.com/documentation/metahuman/from-mesh?application_version=5.8) describes tracking a neutral pose, clear eye/lid separation and selective use of additional views in that workflow. Recheck installed-version behaviour before implementation.
- [Apple: ARFaceAnchor.BlendShapeLocation](https://developer.apple.com/documentation/arkit/arfaceanchor.blendshapelocation) describes regional movements relative to neutral, including eyelids, brow, jaw, lips, cheek and nose controls. A small reference selection does not supply all these coefficients.
- [FaceScape: topologically uniform model documentation](https://github.com/zhuhao-nju/facescape/blob/master/doc/doc_tu_model.md) lists twenty captured expressions/actions, including neutral, jaw directions, pucker/funnel, eye closure and brow actions, with corresponding topology across scans.
- [Li et al., FLAME (2017)](https://download.is.tue.mpg.de/flame/flame_paper.pdf) models identity shape, articulated pose and expression separately using registered scan data. This supports keeping those evidence roles separate; it is not a requirement to replace the current MetaHuman route with FLAME.
