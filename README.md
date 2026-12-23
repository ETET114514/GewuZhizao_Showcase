# GewuZhizao · 格物智造

**English** | [中文](README.zh-CN.md)

## 2026-12-23 · Door and window recognition

Check a suspected window, sliding door or balcony edge directly from the room list. The plan stays unchanged while you inspect the opening.

[Source PR #11](https://github.com/ETET114514/GewuZhizaoNew/pull/11) is awaiting review. [Branch commit `4b49027569375f3a29a8224d68ab94ed8ddf4924`](https://github.com/ETET114514/GewuZhizaoNew/commit/4b49027569375f3a29a8224d68ab94ed8ddf4924) · Source access required.

[Walkthrough, limits and verification](docs/updates-2026-12-23-openings.md)

## 2026-12-18 · Room boundaries and furniture clearance

Trace why a room opens to the outside and preview the boundary before saving it. Compare sofa sizes at the same location and check whether the packaged item can pass a measured doorway.

Both changes have been merged into `main` in the source repository. Source links require repository access.

- [Room recognition · PR #9](https://github.com/ETET114514/GewuZhizaoNew/pull/9) · [Merge commit `167b166f2b433137694f757b222fe6b67e22fff5`](https://github.com/ETET114514/GewuZhizaoNew/commit/167b166f2b433137694f757b222fe6b67e22fff5)
- [Furniture and measurements · PR #10](https://github.com/ETET114514/GewuZhizaoNew/pull/10) · [Merge commit `068d9d39c302b03a64834dcba2aaf41d989314a4`](https://github.com/ETET114514/GewuZhizaoNew/commit/068d9d39c302b03a64834dcba2aaf41d989314a4)

[Walkthrough, limits and verification](docs/updates-2026-12-18-rooms-and-fit.md)

## 2026-12-06 · P21 CAD views, dimensions, and text

[Source PR #8, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/8) · [Merged commit `11c7105b2e4d8d05eaeddc535c2aa7fb6fd79073`](https://github.com/ETET114514/GewuZhizaoNew/commit/11c7105b2e4d8d05eaeddc535c2aa7fb6fd79073) · [Source branch commit `817523b0c16dfdea0f76f883efedaf8c69283cf2`](https://github.com/ETET114514/GewuZhizaoNew/commit/817523b0c16dfdea0f76f883efedaf8c69283cf2) · [Scope and verification](docs/updates-2026-12-06-p21-cad.md)

Crop CAD drawings to named views or curved layout viewports. Apply saved layer settings and filters, select saved dynamic-block variants, wrap multiline notes, and import more native CAD dimensions.

Source verification recorded 1,699 Python passes, 2 skips, 1,190 frontend passes, and 108 Edge checks for text, display, and cropping.

## 2026-12-01 · P21 CAD import and display

[Source PR #7, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/7) · [Merged source commit 7bf6411aca8b58eb09acd11fdde41841f146b2ac](https://github.com/ETET114514/GewuZhizaoNew/commit/7bf6411aca8b58eb09acd11fdde41841f146b2ac) · [Source commit `effe5b87f25d32b2b5d441c70920a33afc61d91f`](https://github.com/ETET114514/GewuZhizaoNew/commit/effe5b87f25d32b2b5d441c70920a33afc61d91f) · [Scope, evidence, and screenshots](docs/updates-2026-12-01-p21-cad.md)

Import DXF or read DWG through a configured local LibreDWG converter. Select a floor by top-level block, crop from the full drawing overview, and calibrate scale with a known length. CAD display adds optional original colors and linear gradient fills.

Publishing checks passed 316 DXF Python tests, 7 DWG conversion tests, 1,173 frontend tests, and Edge display, crop, and block regressions.

## 2026-11-28 · P21 DXF walls and reusable import records

[Source commit 3fc4085](https://github.com/ETET114514/GewuZhizaoNew/commit/3fc40856ae4d9b9a33057dc60acc6af3b4c1b838) · [Source PR #7, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/7) · [Merged source commit 7bf6411aca8b58eb09acd11fdde41841f146b2ac](https://github.com/ETET114514/GewuZhizaoNew/commit/7bf6411aca8b58eb09acd11fdde41841f146b2ac) · [Scope, evidence, and screenshots](docs/updates-2026-11-28-p21-dxf.md)

DXF axes and outlines can build straight, sloped, tapered, and circular walls. Confirmed opening markers can bridge gaps and produce editable doors and windows. Import records now restore the same drawing or reuse selected settings on a revision through layer mapping.

252 DXF Python checks, 1,168 Node checks, and 16 Edge checks for the final revision and replay workflows passed.

## 2026-11-26 · P24 general software acceptance

[Source commit f7b7be9](https://github.com/ETET114514/GewuZhizaoNew/commit/f7b7be921428b5d18d8d1dfdfbe19e9fc79dfc6c) · [Source PR #6, awaiting merge](https://github.com/ETET114514/GewuZhizaoNew/pull/6) · [Scope, evidence, and screenshots](docs/updates-2026-11-26-p24-closeout.md)

P24 passed coordinated cabinet opening, continuous disassembly with timed tools and hand reach, and STEP/BREP hidden-line drawing. The five packages for product mechanisms, actual appliances, manufacturer hardware, installation processes, and CNC delivery are deferred.

1,157 Node tests, 1,431 Python tests, and 111 Edge workflows passed on the final source revision. Two Python tests were skipped.

## 2026-11-23 · P24 offset routes around blocked turns

[Merged source commit ac1d99f](https://github.com/ETET114514/GewuZhizaoNew/commit/ac1d99fc19fa75ea945a34f8933f4f8b8867aeb4) · [Source PR #5, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/5) · [Scope and evidence](docs/updates-2026-11-23-p24.md)

A board or tool can pass a blocked turn waypoint, leave the centerline before the obstruction, advance on a parallel offset, and turn in place. It can then rejoin diagonally or travel farther along the offset before making a lateral join. The search retains authored waypoints and later turns, and can also detour a separate straight obstruction.

In the two-cabinet example, the tool leaves the second leg at 25%, moves 10 mm laterally, advances 55 mm, and turns 90° at the midpoint. The diagonal join adds 10.45 mm to the original route. With the diagonal blocked, it advances another 110 mm and rejoins laterally, adding 20 mm in total.

1,054 Node tests, 70 kitchen and cabinet Python tests, and 48 Edge workflows passed. Independent GEOS sampling checked 17,017 poses and reproduced the blocked turn and connectors. The two ZIP manifests covered 84 files. The DXF readback found 15 withdrawal centerlines, two native arcs, and zero CAD audit errors.


## 2026-11-23 · P24 offset stops within a path leg

[Source commit 871c21f](https://github.com/ETET114514/GewuZhizaoNew/commit/871c21f0c3ae0247729c087d705cff94145f2915) · [Source PR #4, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/4) · [Merged commit 22d4e3a](https://github.com/ETET114514/GewuZhizaoNew/commit/22d4e3a22fcb9f789b7dc3ae50d0d046f0e07f2b)

The turn-detour search can keep a board or tool straight through a narrow slot, move it off the route partway along the leg, turn it in place, and return to the same point. The search checks both connectors and the full turn. Joint search can also resolve a later straight-leg obstruction.

In the two-cabinet test, a tool moved 10 mm sideways at the midpoint of its withdrawal leg, turned 90°, and came back. The loop added 20 mm. When an extra obstacle blocked that connector, the search used a 10 mm offset along the cabinet depth axis. All 1,039 Node tests, 70 kitchen and cabinet Python tests, and 42 Edge workflows passed. Independent checks sampled 16,016 poses, verified 84 manifest files across two ZIPs, and read two native DXF arcs with zero CAD audit errors.

## 2026-11-23 · P24 search for stops along the original path

[Source commit 308f4b3](https://github.com/ETET114514/GewuZhizaoNew/commit/308f4b34cc87252d3f85f258ef3a00aed7e97c21) · [Source PR #4, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/4) · [Merged commit 22d4e3a](https://github.com/ETET114514/GewuZhizaoNew/commit/22d4e3a22fcb9f789b7dc3ae50d0d046f0e07f2b)

A blocked board or tool can search for a stop on its original path and turn in place. The search can replace a synchronized turn, advance an arrival turn, or delay a tool's pre-withdrawal turn. An existing waypoint or a collinear point can become the stop. A joint candidate can handle a separate straight-leg obstruction as well.

In the two-cabinet test, the tool stopped 110 mm into its first withdrawal leg, turned 90°, and continued on the same 480 mm route. All 1,033 Node tests, 70 kitchen and cabinet Python tests, and 40 Edge workflows passed. Independent checks sampled 5,005 poses, verified 83 manifest files across two ZIPs, and read back two native DXF arcs with zero CAD audit errors.

## 2026-11-23 · P24 stationary turns at path waypoints

[Source commit 2f3cad9](https://github.com/ETET114514/GewuZhizaoNew/commit/2f3cad9b0528bacb9fc2586c8edd0b7a18a27946) · [Source PR #4, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/4) · [Merged commit 22d4e3a](https://github.com/ETET114514/GewuZhizaoNew/commit/22d4e3a22fcb9f789b7dc3ae50d0d046f0e07f2b)

Boards, entering and withdrawing tools, and retained tools in transfer can stop and turn at a specified waypoint. A blocked turn can move to a nearby location, complete the same turn there, and return to the original waypoint at the new heading. Reverse assembly records where to turn back, and the millimeter DXF includes a native arc for the stationary turn.

In the two-cabinet test, the tool collided at 45°. The candidate shifted 25 mm sideways, turned 90° in place, and returned to the waypoint, adding 50 mm. All 1,026 Node tests, 70 kitchen and cabinet Python tests, and 36 Edge workflows passed. Independent checks sampled 6,006 poses, verified all 42 ZIP manifest files, and found zero CAD audit errors.

## 2026-11-22 · P24 detours for stationary turns

[Source commit 8d9e607](https://github.com/ETET114514/GewuZhizaoNew/commit/8d9e607c455f67dee9282c195d17840ddc7359e1) · [Source PR #4, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/4) · [Merged commit 22d4e3a](https://github.com/ETET114514/GewuZhizaoNew/commit/22d4e3a22fcb9f789b7dc3ae50d0d046f0e07f2b)

When a stationary turn is blocked, a board or tool can leave the turn point, complete the turn over a short offset segment, and return at the intended heading. This applies to parked boards, tool entry and withdrawal, and retained tools. The same candidate can also detour a synchronized turn or a later straight leg.

In the two-cabinet fixture, the tool moved 25 mm before turning 90° over the next 5 mm, then returned to the same work point. Joint search also cleared a later straight collision. All 1,019 Node tests, 70 kitchen and cabinet Python tests, and 35 Edge workflows passed. The ZIP manifest verified 42 files and CAD reported zero audit errors.

## 2026-11-22 · P24 detours during synchronized turns

[Source commit 5f26429](https://github.com/ETET114514/GewuZhizaoNew/commit/5f264294ac42ee1f909194833634b0b9e80287c1) · [Source PR #4, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/4) · [Merged commit 22d4e3a](https://github.com/ETET114514/GewuZhizaoNew/commit/22d4e3a22fcb9f789b7dc3ae50d0d046f0e07f2b)

A board or tool can leave a blocked segment, complete its synchronized turn along a parallel route, and return to the original waypoint. The search checks both connectors and the complete turning sweep. Joint search can also route around a later straight collision.

In the two-cabinet fixture, the tool shifted 25 mm sideways, turned 90°, and returned to the original waypoint. Joint search added a later straight detour without changing the two authored turn angles. All 1,016 Node tests, 70 kitchen and cabinet Python tests, and 32 Edge workflows passed. The ZIP manifest verified 42 files, and the CAD audit reported zero errors.

## 2026-11-22 · P24 joint detours and in-leg turn timing

[Source commit 8fc9b1d](https://github.com/ETET114514/GewuZhizaoNew/commit/8fc9b1dc345ea563f625d5e5f4b8bc44bd0e71f8) · [Source PR #4, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/4) · [Merged commit 22d4e3a](https://github.com/ETET114514/GewuZhizaoNew/commit/22d4e3a22fcb9f789b7dc3ae50d0d046f0e07f2b)

One candidate can detour before and after a turn, shorten the turning interval within a straight leg, and adjust authorized temporary stopping points. The preview labels both the original and execution segments. It can also focus on the actual board or tool outline at a straight collision and show the candidate in the same view.

In the two-cabinet fixture, the tool took two detours and completed the 90° turn within the first half of original withdrawal leg 2. The turn executes on leg 3 and reverses on leg 5. All 1,011 Node tests, 70 kitchen and cabinet Python tests, and 30 Edge workflows passed. The ZIP manifest verified 42 files, and the CAD audit reported zero errors.

## 2026-11-22 · P24 turn timing within a single leg

[Source commit 432aa66](https://github.com/ETET114514/GewuZhizaoNew/commit/432aa662d96d5ee441d2e49d025e5ee7b55581b2) · [Source PR #4, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/4) · [Merged commit 22d4e3a](https://github.com/ETET114514/GewuZhizaoNew/commit/22d4e3a22fcb9f789b7dc3ae50d0d046f0e07f2b)

When a synchronized turn collides with an obstacle, the search can place the same turn within a shorter portion of its original straight leg. Board moves, tool entry and withdrawal, and retained-tool transfers keep their original waypoints, centerline, and final heading. A focused preview shows the colliding shapes and uses the same view for the candidate path.

In the two-cabinet fixture, the tool completed a 90° turn over the first 110 mm of its original 220 mm withdrawal leg. The original centerline and later −20° turn were preserved. All 1,007 Node tests, 70 kitchen and cabinet Python tests, and 28 Edge workflows passed. The ZIP manifest verified 42 files, and the CAD audit reported zero errors.

## 2026-11-22 · P24 turn timing for blocked straight legs

[Source commit 1da5968](https://github.com/ETET114514/GewuZhizaoNew/commit/1da5968fa2d40fd385491d6a124bf77b8d7b175c) · [Source PR #4, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/4) · [Merged commit 22d4e3a](https://github.com/ETET114514/GewuZhizaoNew/commit/22d4e3a22fcb9f789b7dc3ae50d0d046f0e07f2b)

When a straight leg is blocked, the search can advance or delay a neighboring scheduled turn on a board, a tool entering, or a tool withdrawing. This keeps the original waypoints, turn order, and final heading. The search can also combine this change with detours and authorized changes to stopping points.

In the two-cabinet fixture, a long tool collided with a parked tool on withdrawal leg 2. Moving the 90° turn from leg 3 to leg 1 cleared the route and preserved the −20° turn on leg 4. All 1,004 Node tests, 70 kitchen and cabinet Python tests, and 27 Edge workflows passed. The ZIP manifest verified 42 files, and the CAD audit reported zero errors.

## 2026-11-22 · P24 parking, detours and turn timing

[Source commit 4e31287](https://github.com/ETET114514/GewuZhizaoNew/commit/4e31287f17841f9a1850e05d1deb016851952330) · [Source PR #4, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/4) · [Merged commit 22d4e3a](https://github.com/ETET114514/GewuZhizaoNew/commit/22d4e3a22fcb9f789b7dc3ae50d0d046f0e07f2b)

In the disassembly report, select the steps that may change their temporary stopping points and set a direction and distance limit. One candidate can move those stops, reorder steps, detour around collisions, and reschedule board or tool turns. The step-by-step preview shows the new stop coordinates and the final execution segments.

In the three-step fixture, the door stopped 25 mm from its original destination. The door and tool each took one detour, and the tool turned 90° on withdrawal segment 3. The final route was exported to CAD and reopened from the saved plan. All 1,001 Node tests, 70 kitchen and cabinet Python tests, and 26 Edge workflows passed. The ZIP manifest verified 43 files, and the CAD audit reported zero errors.

## 2026-11-20 · P24 joint collision search for boards and tools

[Source commit 4e634dc](https://github.com/ETET114514/GewuZhizaoNew/commit/4e634dc8d72c61db9b72b6d270e211b1fae3828b) · [Source PR #3, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/3) · [Scope and evidence](docs/updates-2026-11-20-p24.md)

One candidate can detour around a blocked move and change when a board or tool turns. The search covers board movement, independent tool entry and withdrawal, and retained-tool transfers.

The preview shows both the original segment numbers and the final execution segment after inserting detour points. A candidate can be applied after the full disassembly route passes geometric checks.

999 Node tests, 70 related Python tests, and 25 Edge workflows passed. In the tool withdrawal fixture, the joint candidate added one waypoint and moved the 90° turn onto execution segment 3. Reverse assembly turns −90° on segment 1. GEOS checked 3,003 sampled poses, all 42 files in the ZIP manifest matched, and CAD readback verified three center lines and 18 turn trace lines with zero audit errors.

![Verified tool withdrawal detour and turn](screenshots/p24-joint-stage-turn.png)

## 2026-11-18 · Wall reference ranges and kitchen drawing/contact workflows

[Source 9b48db1](https://github.com/ETET114514/GewuZhizaoNew/commit/9b48db190e64f437662d0ac37662332151c6fe97) · [Scope and evidence](docs/updates-2026-11-18-p12-p24.md)

This release adds declared multi-segment wall references and single-wall reference drawings, then extends P24 with straight/L/U kitchen sheets, explicitly selected upper/lower groups, single-cabinet isometric/exploded views, and physical material-contact checks. Blind-corner shelf positioning now avoids the former half-board-thickness side-panel penetration.

Full P12 and P24 remain unfinished. These are bounded reference drawings and geometric checks. Unknown reference semantics, arbitrary wall topology, complete construction details, professional hidden-line removal, hardware/connection strength, installation constraints, assembly order/motion and manufacturer CNC remain open. Equipment is the existing schematic geometry; an overlap may be intended embedding and requires review.

Development evidence: 809 full Node tests, 57 related Python tests, 15 new Edge workflow groups, and the existing 14 cross-cabinet/11 single-cabinet browser groups passed. Independent GEOS checks cover 24 normal/low-upper-cabinet cases; actual ZIP/CSV/HTML/JSON and native-dimension CAD downloads were read back. Publication preparation additionally passed 22 P12 reference-range/wall-drawing Python tests on 2026-11-18. Counts overlap and are not added; no full Python rerun or fresh rerun of every earlier browser suite is claimed. Showcase publication checks bilingual pages, links and screenshot provenance.

![Explicitly selected upper/lower kitchen elevations](screenshots/p24-kitchen-combined.png)

## 2026-11-16 · Continuous wall sections, curved junctions and typed references

[Source 00dd9d8](https://github.com/ETET114514/GewuZhizaoNew/commit/00dd9d883d67ce5c9be5de6e7b9fae626efedbc0) · [Scope and evidence](docs/updates-2026-11-16-p12-sections.md)

This delivery adds real piecewise-linear thickness/height on finite straight and arc walls, sloping roofs and actual openings; continuous tangent-fillet transitions and host following; multi-wall line/circle endpoint reconstruction; explicit thickness/height/material sources for variable overlap sections; declared external reference migration; and arbitrary-angle room net dimensions with endpoint elevation/band checks. The new data participates in 2D/3D, split/trim/merge, room finishes, P27, quantities, persistence and drawing exports.

Full P12 remains unfinished. Profiles have 2–64 controls, 50–600 mm thickness and 100–20000 mm height; all heights may inherit globally, without mixing inherited and numeric controls. Junctions select 3–12 wall ends with 0–1000 mm movement: retain supports, explicitly rotate straight supports, or reconstruct a circle while retaining its far endpoint/tangent and curvature direction. No valid finite solution or unsupported references rejects the edit. Typed JSON Pointer bindings cover fraction, station and host semantics, including one-to-many rebinding; undeclared business/program semantics stay protected. Elevation checks qualify the measurement-line endpoints, without inferring a new room partition/area at that height. Arc geometry uses the existing bounded sampling; collision stays conservative and quantities retain nominal axis-based face-area conventions. Arbitrary surface/topology transition bodies, undefined reference semantics, complete construction sections/details and unlimited report-external inference/global-optimum guarantees remain open.

Source validation on 2026-11-16: **1363 full Python tests** across all 183 modules, **760 full Node tests**, **78 final related Python checks**, and **14 new real Edge workflow groups** passed. Six existing browser suites were rerun: path finishes, closeout, engineering, whole-room/node, original path walls and P27 drawing export. Final related checks also verify the last calibration/projection binding branches. Coverage includes independent mesh-volume and spiral-length checks, real 3D viewing, holes, split conservation, inheritance, transition following, curve-support reconstruction, explicit overlap sources, external bindings, undo/redo, save/reopen and 390px. Independent downloaded DXF/PDF extraction confirms 5317 mm angled and 3760 mm height-band net dimensions. Counts overlap and are not added. Showcase publication verifies bilingual pages, local links and screenshot provenance without rerunning application suites.

![Real variable-section wall](screenshots/p12-variable-wall-3d.png)

## 2026-11-16 · P12 room finishes, live net dimensions and straight-wall junctions

[Source 65ad14a](https://github.com/ETET114514/GewuZhizaoNew/commit/65ad14a203f1e00fc7e36aebf07fda4530b349a2) · [Scope and evidence](docs/updates-2026-11-16-p12-room.md)

This batch connects whole-room planar finish boundaries for existing orthogonal, angled and arc walls, including holes and finish-thickness step connectors; P27 live horizontal/vertical interior net dimensions; and explicit common-support endpoint consolidation for 3–12 straight walls. JSON/SVG report the finish contour, while existing DXF/PDF/PNG drawing exports include the current linked P27 values. Finishes remain measurement policies rather than new finish solids.

Full P12 remains unfinished. Arc finish contours use at most 0.5 mm sagitta sampling; their perimeter is a sampled polygon length, distinct from the existing analytic single-wall along-path report. Whole-room contours are planar gross boundaries without opening or height-band deductions. P27 stores room identity, relative measurement-line position and interval intent; ambiguous room changes or interval-count changes become unresolved. Junction consolidation preserves original straight supports and allows 0–1000 mm endpoint movement, with at least 100 mm wall remaining; unsupported references, opening truncation and new overlap reject the complete edit. Curved/moving-support nodes, continuous variable thickness/height, unknown-reference reconstruction, arbitrary topology, full construction sections/details and unlimited report-external inference/global-optimum guarantees remain open.

Source validation on 2026-11-16: **1349 full Python tests** passed across all 181 modules in four independent processes; **753 full Node tests**, **66 final related Python tests**, **12 new Edge workflow groups** and **24 existing P12 browser groups** passed. Final related/browser checks also cover the last source-snapshot guard. Real save/reopen, live wall-edit identity migration, undo/redo, stale-source refusal and 390px were checked. Downloaded DXF/PDF were independently read back with the updated 3720 mm value; PNG is 1754 × 1240. Counts overlap and are not added. Showcase publication checks bilingual content, local links and image provenance without rerunning application tests.

![Whole-room finish contour and linked dimensions](screenshots/p12-room-finishes.png)

## 2026-11-16 · P12 wall engineering and path-side finish measurement

[Source 9189120](https://github.com/ETET114514/GewuZhizaoNew/commit/918912079639253fb9ad7cfcb07d010239d822ed) · [Scope and evidence](docs/updates-2026-11-16-p12.md)

P12 now connects resumable exhaustive enumeration of the current diagnostic report; explicit straight, bent and circular gap routes between supported wall ends; tolerance-based overlap projection and known-reference migration; adjacent orthogonal/collinear/cocircular wall sections with independent height, real materials and inheritance; and analytic two-host line/arc fillets with explicit unequal-thickness steps, radius edits and continued following. Cross-section wall panels and skirting preserve live host chains and existing piece data. Angled/arc wall sides also gain piecewise construction-finish policies, global inheritance, along-path axis/structure/finish lengths, opening projection/section/full-height-band deductions, and revision-bearing CSV/JSON.

Full P12 remains unfinished. Enumeration certifies only the current finite report after completion (at most 100 reported candidates, 20 selected gaps and 500 resulting wall segments), without report-external semantic or unlimited global-optimum guarantees. Projection requires an explicit supporting line/circle and a tolerance of at most 10px; unknown references and unsupported conflicts reject the complete edit. Fillets require a valid finite analytic solution and preserve explicit thickness steps. Path-side finishes are measurement policies, without new finish solids, whole-room nonorthogonal finished-face reconstruction, step-connector lengths, multi-wall node reconstruction, continuous variable sections or P27-linked construction sheets.

Final source-stage rerun on 2026-11-16: **1342 full Python tests and 744 full Node tests passed**. Real Edge acceptance passed 5 new path-finish groups plus the existing 9 closeout and 10 engineering groups, with no unexpected page/HTTP errors. Coverage includes independent arc formulas, real CSV/JSON read-back, preview/cancel/history, actual panel pieces/volume, door poses, project save/reopen, and 390px layouts; Python also checks restore/ZIP. The 8 new Python tests are included in the full-suite count. Earlier dated counts overlap and are not added. Showcase publication checks bilingual documentation, relative links and screenshot provenance; it does not repeat application tests.

![Arc-side inherited and explicit finish policies](screenshots/p12-path-finishes.png)

## 2026-11-14 · Spatial tools, cabinet views and purchasing

[Source 2c0bbbb](https://github.com/ETET114514/GewuZhizaoNew/commit/2c0bbbb7c9481c78dec968c07d40b92ef56eb7da) · [Scope and evidence](docs/updates-2026-11-14.md)

The four agreed spatial adaptations now connect wall-image evidence, independent functional zones with actual lamps, diagnostic dimension chains, and bounded vector-PDF/HouseSpec structure import. This source push also delivers P24 single-cabinet four-view/board-linked drawings and P28 multi-order purchasing, remaining-demand drafts, batch receipts/returns and supplier documents with reference histories.

Zones preserve physical rooms and flooring quantities; color overlays are illustrations. Dimension suggestions do not move geometry. PDF extraction is limited to independently drawn straight/polygon edges, and HouseSpec imports one floor of supported structure with explicit unsupported-item reports. Full P24 kitchen/assembly/process drawings and full P28 inventory, arbitrary manufacturing and external identities/ERP/payment/signature/CNC integrations remain open. No universal recognition accuracy is claimed.

Evidence: 744 full Node and 58 related Python tests, 22 new browser groups and existing P31/DXF-axis/wall-review regressions passed in this development batch. Immediately before publication, another 27 P24/P28-related Python checks passed. Counts overlap; no full Python-suite or complete rerun of prior cabinet/procurement browser evidence is claimed. Showcase publication checks bilingual documentation, links and image provenance.

![Functional zone and actual lamps](screenshots/open-zones.png)

## 2026-11-13 · P28 manufacturing references and local procurement

Source [7714f04](https://github.com/ETET114514/GewuZhizaoNew/commit/7714f0486a557d35aa069b249a37d29947030ed6) · [P28 manufacturing references and local procurement](docs/updates-2026-11-13-p28.md)

P28 now connects frozen quote comparisons, material/manufacturing review, reconstructed cabinet boards and manual concave boards, limited cover deductions, bounded stock cutting, source-bound manufacturing references, piece labels and local purchase/receipt/return records. Purchase prices are entered independently of selling prices. Full P28 remains unfinished; P24 whole-cabinet elevations and assembly detailing have not started.

Remaining work includes arbitrary surface/solid deductions and external board reconstruction, multi-/back-face machining, manufacturer hardware/load checks, global irregular nesting and actual inventory, additional currency/tax rules, real identities/roles and shared approvals, online signatures, supplier ERP/payment and machine-specific CNC. Supplier/API/deployment, tooling and hardware documentation is still required for the external scope. Local approvals and entered actor names are not authenticated identities; the hash-linked event history is editable through project history and is not an immutable ledger.

Validation on 2026-11-13: **737 full Node tests and 70 related Python tests passed in the final pre-push rerun**; this is not a full Python-suite run. Earlier acceptance in this development batch passed the new procurement browser workflow and five existing P28 browser flows sequentially, including narrow layouts, plus independent ZIP/SHA-256, DXF, CSV and PDF read-back. These browser/export checks were not rerun for Showcase publication. Earlier counts overlap and must not be added. One earlier parallel browser startup failure was retained; subsequent sequential runs passed.

![Bounded stock comparison and reusable offcut](screenshots/p28-stock-planning.png)

![Closed local purchase with independent prices and receipt balances](screenshots/p28-procurement.png)

## 2026-11-10 · Project delivery, native CAD dimensions and geographic sunlight

Source [0de6906](https://github.com/ETET114514/GewuZhizaoNew/commit/0de69064f7a98e5cab7dd4db0e9707ab3a6ce458) · Scope and evidence: [Project delivery, native CAD dimensions and geographic sunlight](docs/updates-2026-11-10-delivery-sun.md)

Project delivery now combines four recomputed schedules (room areas, furniture sizes/room assignment, openings and structural elements), searchable review lists, filtered CSV and offline HTML/JSON with a same-snapshot drawing/schedule ZIP. Drawing sets add optional project covers/directories; straight DXF dimensions can be native DIMENSION entities, retaining unit-aware numeric placeholders and graphic blocks. Geographic sunlight uses latitude/longitude, local date/time, an explicit UTC offset and drawing north, with 24 hourly samples, CSV/JSON records and preview/apply/cancel/history. Below-horizon direct sun is disabled.

These remain reference deliverables: exported CAD dimensions are not constrained to walls; arc/net conventions that differ from endpoint distance stay static. Schedules are not manufacturing/procurement BOMs or formal approvals. NOAA fractional-year solar positions are approximate geometric directions, without refraction/weather/timezone lookup or regulatory sunlight-duration/illuminance analysis. Ambient/HDRI/interior lighting remains separately controlled. No cloud collaboration or DWG completion is claimed.

Source-stage final evidence: **692 full Node tests and 75 related Python tests**, plus real Edge workflows, 390px checks and independent read-back of native DXF entities, ZIP hashes/shared revisions and downloaded solar CSV/JSON. Earlier stage counts overlap and are not added; no full Python rerun. Showcase publication checks documentation, relative links, bilingual navigation and image provenance, without rerunning application suites.

![Project schedule center](screenshots/project-schedules.png)

![Location/date sunlight](screenshots/geographic-sun.png)

## 2026-11-07 · Local rendering and model/plan delivery

Source [f913696](https://github.com/ETET114514/GewuZhizaoNew/commit/f913696701fd4c8e94aaea153ea14f6d65bb86b1). [Scope and evidence](docs/updates-2026-11-07-render-exchange.md)

Local P19 path tracing now uses an isolated Worker/OffscreenCanvas scene, multiple light bounces, finite area/spot lights, local HDRI, region rendering, saved-view batches, reusable recipes, pause/resume and early finish with actual/target sample metadata. P20 exports static meter-based GLB/embedded glTF, millimeter DXF axes and wall/room/furniture footprint layers, plus fixed-scale A4/A3 vector PDF or DPI-tagged PNG. Room holes, opening gaps and rotated furniture envelopes are retained; labels avoid outlines. Earlier source changes since the previous showcase also expanded furniture and added wall cleanup, batch arrangement and a globally accessible design assistant.

These are delivered subscopes, not completion of all P19/P20 work. No cloud renderer, IES, EXR import, geographic sun study, persistent render history, DWG, construction drawing sets or P27-linked sheet dimensions. Furniture exports are envelopes; door/window symbols remain axes, not detailed frames/swings. Non-ASCII paper labels currently use Unicode escapes; DXF preserves original text. Rendering requires local WebGL2/float buffers; the gallery is session-only. Small synthetic samples do not establish high-resolution speed, photorealistic quality or recognition generalization.

Source-stage evidence: **666 full Node tests and 28 related Python tests**; actual GLB/glTF round trips, DXF/PDF/PNG downloads, independent ezdxf/Pillow/pypdf reads, vector scale bars, cancellation/failure restoration and 390px layouts passed. One glTF download run timed out; the isolated retry passed and the failed log is retained. Earlier render-control acceptance reported 660 Node/12 related Python tests and real pause/resume/early-finish checks. Counts overlap and are not summed. The render sample is 320×180/64 samples; separate 16×16/1024-sample HDR and 32×18/64-sample region checks are small-scene evidence, not 1920–3840px benchmarks. This showcase synchronization checks documentation, links and asset provenance; it does not rerun the source test suites.

![Fixed-scale plan export](screenshots/plan-export.png)

**From a 2D floor plan to an editable 3D interior.**

Browser-based floor plan recognition, editing and interior visualization.

GewuZhizao is an interior design tool prototype under active development. It brings image recognition, manual review, scale calibration, spatial editing, materials and lighting into a browser workbench. Recognized walls, openings and furniture remain editable and form the basis of the 3D scene.

This repository presents project documentation, actual application screenshots and an architecture overview. The current demo runs through a local service; a public online trial is not available.

**Status: active development · Showcase updated: 2026-11-16**

[Features and limitations](docs/features.md) · [Architecture](docs/architecture.md) · [Demo guide](docs/demo.md) · [Screenshot index](screenshots/README.md)

![3D floor plan with daylight and shadows](screenshots/design-result.png)

*An actual floor plan reconstructed as a 3D scene. This image comes from the running project at real-time preview quality.*

## Earlier update · 2026-10-31 · P26 and P13 closeout

P26 local/self-hosted delivery adds automatic room viewpoints, project-carried panoramas/hotspots/recipes and explicit model recapture preserving scene identity. A separate read-only service provides optional passwords, server expiry and revocation. Ordered/trimmed clips, one local audio track with offset/volume and deterministic 720p/1080p, 24/30fps H.264/AAC MP4 use preview followed by explicit download.

P13 closes its established orthogonal room-side scope: global → room → wall-side finish thickness, finish-face net lengths, horizontal height sections/full-band continuous solid lengths and datum. P27 stores linked dimension intent rather than cached numbers, with batch deduplication, split migration, invalid references and shared units. Relevant project resources/settings support history, recovery and ZIP transfer; measurement snapshots export as CSV/JSON.

Source [77736ba](https://github.com/ETET114514/GewuZhizaoNew/commit/77736bac6b0e83db23a9c269ad21c66d09f9c1d9). Final P13-stage evidence: **598 full frontend tests and 60 related Python tests**, with **13 new browser groups and the existing P13 12/P27 18 groups**. The earlier P26 stage has 585 frontend/56 related Python tests, 13 new groups and existing panorama 76/video 15 groups. Stages and subsets overlap and are not added. [Scope and evidence](docs/updates-2026-10-31-closeout.md).

Sharing defaults to loopback and supports a separate network interface/fixed port/public origin configuration; no hosted public deployment or team-account service is supplied. Recapture is explicit and published shares remain snapshots; ordered hotspots do not certify passage. MP4 samples existing real-time lighting, rather than offline ray tracing or a professional multitrack editor. P13 finish thickness defines a manual calculation boundary within orthogonal wall sides; nonorthogonal finishes, full building levels and construction PDF/DXF sets remain future scope.

![Video clips, audio and deterministic MP4](screenshots/p26-production.png)

## Earlier update · 2026-10-31 · Panoramas, hotspots and capture (before closeout)

Local 2:1 interactive panorama viewing, optional JPG/PNG GPano, text hotspots and up to 10 scenes with jump hotspots and image-carrying packages. Serial 2K/4K JPG/PNG capture accepts 1-10 saved human views with per-view display and lighting settings; optional ordered previous/next navigation, preview and explicit download. P27 applying unchanged default dimension display settings no longer adds history, clears redo or rewrites autosave.

Source [b9ee167](https://github.com/ETET114514/GewuZhizaoNew/commit/b9ee167b494268e74a54c2e242c904004dbced65). Final local evidence: **575 full frontend tests, 18 related Python tests and 76 browser checks**. The browser total includes 58 prior checks and 18 batch-capture checks; overlapping rounds are not added. The 812-Python/555-frontend baseline predates these changes and remains historical; there was no final full Python rerun. The second-source rejection uses fault injection to test failure isolation. [Scope and evidence](docs/updates-2026-10-31-panorama.md).

Local static images/packages only: no hosting, accounts/permissions, web sharing, automatic room viewpoint choice, live model updates or project-bound panorama storage. Ordered navigation is not doorway placement or verified passage. Limits: 32MB per image, 10 scenes/64MB images, 92MB input package; download before refresh. The standalone viewer does not infer north/GPS or interpret external crop/orientation metadata. Audio/MP4, offline rendering and the remaining P26 roadmap are still open.

![Multiple panorama scenes and a jump marker](screenshots/p26-panorama-tour.png)

## Earlier update · 2026-10-30 · Drawing, walkthroughs, dimensions and quotes

- **P15:** individual wall heights/splitting and arbitrary-angle straight/circular-arc walls with basic hosted openings, real geometry, rooms/materials and project reuse.
- **P26:** entry interior → living room → selected rooms through actual doors; manual points, bounded avoidance, room looks/pauses and optional temporary door opening/restoration. Silent 720p WebM recording/preview/download and 2K/4K single-point JPG/PNG panoramas.
- **P27 / P28:** associated room/door/window/custom dimensions with scale/geometry updates and split migration; basic quantities, alternative cabinet pricing bases, reference totals and quote/board CSV.
- **Limits:** complete CAD constraints and curved-wall detailing, multilevel/MP4/shared tours, complete construction sets and manufacturing/procurement/formal quotations remain outside these delivered subscopes.

Source: [0f28b3e](https://github.com/ETET114514/GewuZhizaoNew/commit/0f28b3e043333f733bcf8c89ca6fc11f0b6eb1cf). Latest evidence: **555 frontend tests**, a **79-test related Python snapshot plus 4 overlapping final rechecks**, **18 + 6 P27 browser checks** and the original P13 regression. Earlier P15/P26/P28 evidence is dated separately. [Scope and evidence](docs/updates-2026-10-30-design.md).

![Door positioning and associated dimensions in the running workbench](screenshots/p27-position-dimensions.png)

## Earlier update · 2026-10-30 · Local P21 and import tools

- **P21**: seven structure templates; text/binary DXF, ordinary blocks, rotation/crop, text/saved dimensions/fills/basic styles; confirmed boundary-wall, opening-symbol and room-name candidates create editable projects.
- **P17 / P30 / P31**: separated-resource glTF import; obstacle-avoiding walking/fixed-pose carrying routes; image-correction copies, local OCR, complete annotations/grouped evaluation tools.
- **Scope**: the agreed local version passed acceptance. DWG, arbitrary angled/curved walls/complex CAD/symbols and independent real-world generalization remain open. Candidates need review; universal file compatibility is not claimed.

Source: [d9338b5](https://github.com/ETET114514/GewuZhizaoNew/commit/d9338b5dd8194e8acb36768fa068e6626959531e). **514 frontend tests, 138 DXF Python checks, 41 template checks and 215 P21 browser groups** passed, with additional project/opening and final targeted rechecks. Python groups overlap and are not summed. [Full scope and dated evidence](docs/updates-2026-10-30.md).

![Three-bedroom two-bathroom structure template](screenshots/p21-residential-template.png)

## Earlier update · 2026-10-28 · Local workflows and P30

- **P30 Z01–Z06**: room-use confirmation, rule reports/snapshots, individual and complete room/whole-house existing-furniture candidates, multi-plan comparison/map previews and atomic batch application. Authored walking/carrying paths check actual walls, frames, leaves and heights; modeled opening intervals check independent leaves/screens; explicit four-side zones also cover imported furniture.
- **Local reuse and delivery**: P17 favorites/display names/groups/tags; P19 saved-view JPG/PNG ZIP export; P25 front-cell/bay-surface materials; P29 portable ZIP projects and read-only version comparison; P31 independent reference-dimension checks.
- **Limits**: finite sampling of existing confirmed independent furniture, up to 40 objects/30 rooms/3 plans. No automatic model addition, route finding or global-optimum guarantee. Close contact, missing geometry and exhausted budgets remain unproven; product-specific ergonomics/new mechanisms and accounts/cloud remain separate scope.

New source: [01e2db7](https://github.com/ETET114514/GewuZhizaoNew/commit/01e2db70b7088779dd65c642b5c09e74e3e72365). Latest evidence: **503 full frontend tests, 43 targeted Python tests and 18 new browser acceptance groups**, plus original bed-foot/snapshot/candidate browser regressions; includes desktop/390 px, cancel/stale rejection, undo/redo, save/reopen, recovery and portable backups. Earlier feature-specific counts are historical, not a fresh full Python run. See [release details](docs/updates-2026-10-28.md).

![Complete layout candidates and preview](screenshots/p30-plans.png)

## Earlier update · 2026-10-27 · P35

- **Ceilings and fixtures**: six refined procedural fixtures and six original CC0 lamp GLBs, local product-model imports, part PBR, per-face ceiling/cove/rail materials and physical texture origins. Closed arc/cubic Bézier contours, custom profiles and 2–16 variable-profile stations, plus double-curvature ceiling slabs from a 4 × 4 height grid, clipped to rooms and holes.
- **Rails and motion**: independent polyline, arc and cubic rails; actual arc-length placement, translation and tangent-following rotation; play, pause, seek and reset with once/loop/ping-pong modes. Current lighting and collision follow the preview frame.
- **Section views and model library**: actual mesh-intersection caps preserving holes, rotated main plane and up to six simultaneous planes; local brand/series/SKU/tag search, product links and hash-bound catalog import/export. **No external vendor's online brand service is connected.**

Corresponding full New source commit: [99882a8](https://github.com/ETET114514/GewuZhizaoNew/commit/99882a803e649666153e617bcf2b132661040c9d). **437 full-suite Node tests and a 517-test full Python snapshot** passed, followed by **80 targeted Python checks** covering the final boundary revisions. Sets overlap and are not added. New and original P35 browser checks and existing ceiling/cove regressions passed, including 390 px, 3840 × 2160 export, camera restoration, save/reopen and recovery. See [scope, limits and verification](docs/updates-2026-10-27-p35.md).

| Rotated section planes with actual caps | Ceiling controls at 390 px |
| --- | --- |
| ![Actual mesh section caps in the P35 workbench](screenshots/p35-section-caps.png) | ![Double-curvature ceiling controls at 390 px](screenshots/p35-ceiling-narrow.png) |

*Actual isolated acceptance scenes. Curved surfaces are height fields with vertical thickness; motion is a preview, and sections are inspection views. Professional illuminance, electrical calculations, construction sections and cloud rendering remain separately planned.*

## Earlier update · 2026-10-27 · P16/P18

- **P16 F01–F08**: move, rotate, copy and delete temporary selections; box/click selection across furniture, independent structural elements and lights; mixed and nested groups, member editing/ungrouping and independent copies. Adds proportional scaling, individual 2D rotation, shared/type-specific batch properties, fitting within a rectangle at any angle, and multi-segment movement/rotation checks with custom passage clearances.
- **P18 M01–M08**: five-map PBR for color, normal, roughness, metalness and AO, with DirectX normal conversion; stable GLB mesh parts, original UVs/physical projection and original-material restoration; automatic room wall sides and local clipping along a shared side; batch material assignment/replacement across objects; upload-library batch renaming/removal and cache cleanup after reference checks.
- **Editing and persistence**: object geometry and floor-layout cells remain intact; one application creates one history entry. Cancel previews, reject failed operations atomically, retain redo for unchanged edits, carry assets through project saves/recovery, and support older color-only uploads.

Corresponding full New source commit: [2164415](https://github.com/ETET114514/GewuZhizaoNew/commit/2164415b7f8e8bac992c975a2a999f243312171f). **427 full-suite Node tests and 495 full-suite Python tests** passed. A subsequent 48-test targeted verification includes 13 P18 tests; the final cache verification has 23 tests. These sets overlap and must not be added. Four boundary tests added after the full-suite snapshot are included in the targeted verification. New P18 and existing materials/upload-library/GLB/wall-paint browser regressions passed, including 390 px, 4K and camera restoration. P16 retains its separate development-round record. See [update and verification details](docs/updates-2026-10-27.md).

| Mixed objects and groups | Room wall sides and batch materials |
| --- | --- |
| ![Editing mixed objects](screenshots/p16-mixed-objects.png) | ![Batch materials and room wall sides](screenshots/p18-material-batch.png) |

*Actual UI from isolated acceptance scenes; red boxes show current collision aids. P16/P18 are complete within their agreed scope. Structural elements/kitchens retain orthogonal constraints, and lights retain host constraints. Path checks use existing envelopes and custom clearances; they do not certify building-code compliance or lifting/tilting transport. Historical pending items retain their meaning at the time; consult the feature list for current status.*

## Previous update · 2026-10-26

- **P13 N01–N03**: retains existing centerline/corner segments and adds room-side net lengths, solid-wall segment lengths excluding horizontal opening projections, room filters, and withheld values for unconfirmed gaps. Changing the measurement view does not modify project data or history.
- **P22 E01–E03**: optional deductions for floor-contacting elements from paving/paveable floor area, with overlap unions and allocation across rooms. Shows gross/deducted/paveable area, preserves contours and per-piece records, restores paving after movement/copying/disabling/deletion, and retains properties for consecutive element edits.
- **P25 D01–D03**: actual row/column divisions and mullions/transoms with per-cell operation, door transoms/sidelights, flat/stepped/beveled frame profiles, independent insect screens, rectangular three-sided bay windows, and explicit collinear/orthogonal connections at different heights with solid wall preserved outside the shared height.
- **P24, three groups this round**: L-shaped wall cabinets and left/right blind corners, U-shaped base/wall runs and continuous concave base-cabinet worktops; rectangular/circular/rounded equipment holes and hole-only mode, ordinary/blind-corner hosts and two or three adjacent cabinets in one run, explicit shared-side-panel notches and internal-clearance checks for participating cabinets.
- **P23 C01–C08**: free straight seams/simple polygon panels, individual wall/floor piece geometry and floor handles; composite feature walls/layers/recessed lights, actual trim profiles/per-edge reveals and current-library frame fitting; more physical laying patterns/repeating motifs, custom skirting profiles and clipping against current cabinet occupancy. The agreed feature-list scope is complete.

Corresponding full New source commit: [35d29cd](https://github.com/ETET114514/GewuZhizaoNew/commit/35d29cd8116dca7402186e52930fd6feaa976912). All **407 Node and 480 Python tests** passed before publication; P13 browser checks passed this round. Other same-day module rounds are recorded in [update and verification details](docs/updates-2026-10-26.md). Counts from different rounds are not added.

| Room-side net lengths | Opening subdivisions, frames and screens |
| --- | --- |
| ![Room-side net lengths](screenshots/p13-room-net-lengths.png) | ![Opening subdivisions and screens](screenshots/p25-opening-details.png) |

*Net lengths are 2D structural reference measurements. Openings, kitchens and structural elements are reported only within the agreed scope; product hardware, full motion paths, multiple floors and construction-document delivery remain pending.*

## Previous update · 2026-10-25

- **P23 panel seams and trim**: wall-segment/floor seam origins, nonuniform horizontal/vertical rectangular divisions, per-edge rectangular trim width/projection, materials and independent texture settings around perimeters and openings.
- **P23 per-opening exceptions**: materials/uploads and dimensions for each edge of a specific door/window; independent inheritance for dimensions and materials from opening override to direction default to shared settings.
- **P23 opening reveals**: adjustable depth and board thickness, continuing from the decorative face along the actual opening boundary up to the wall centerline; no bottom edge for doors or full-height windows.
- **P23/P25 frame depth and clear-opening fitting**: adjustable frame depth and inward/outward offset for a single door, fixed window or single casement within one wall segment; frame and leaf fit the lined clearance while preserving the structural opening. A 3D shortcut opens the same 2D form.
- **P18 upload library and dedicated entry points**: name search/rename, unused-entry deletion and protection for current-project/history/saved-version/recovery references; direct color uploads on wall panels, elements, kitchen worktops and procedural furniture/custom cabinet parts.

Corresponding full New source commit: [3d812a2](https://github.com/ETET114514/GewuZhizaoNew/commit/3d812a2d9bc78b7e51271c6ae7f04357ea00ff1a). **301 full-suite Node tests**, **63 targeted Python tests** from the latest frame-fitting round, and new frame-fitting/existing reveal browser suites passed, including 390 px, 4K and camera restoration. Another **116 targeted Python tests** passed before publication. Sets overlap and are not added. See [verification details](docs/updates-2026-10-25.md).

| Reveal and frame fitting | Per-opening edge dimensions and materials |
| --- | --- |
| ![Opening reveal and fitted window frame](screenshots/opening-frame-fit.png) | ![Per-opening edge overrides](screenshots/wall-panel-opening-details.png) |

*Actual isolated acceptance scenes. At this historical stage, fitting was off by default and limited to ordinary rectangular single-leaf openings within one wall segment; sliding/multiple leaves, corners, cross-segment fitting, nonrectangular profiles and installation details were pending. P18 then supported opaque color uploads only, without normal/roughness map generation.*

## Previous update · 2026-10-24

- **P23 physical herringbone**: orthogonally interlocking rectangular boards, clipped to concave/disconnected regions and holes; adjustable width/length, direction, origin, gap and per-board texture.
- **P23 individual floor pieces**: selection in the main 2D canvas, mini view and 3D; independent materials/uploads/textures, hiding and restoration of one/all pieces.
- **P18 uploaded color maps**: PNG/JPG/WebP, carried with project saves and recovery after application, with verification and missing-cache restoration.
- **P16 furniture groups**: 2–40 members, naming/member editing/ungrouping, whole-group movement/arbitrary rotation/independent copying, 3D handles and direct 2D dragging, snapping and spacing.
- **P23 opening surrounds and per-edge trim**: perimeter edge toggles, exterior opening strips/per-opening four-edge overrides, independent dimensions/materials and clipping that follows opening edits.

Corresponding full New source commit: [544714f](https://github.com/ETET114514/GewuZhizaoNew/commit/544714f145bec6094d7a9b3ed4ac20582f59d265). Latest herringbone round: **252 Node tests, 68 targeted Python tests, new browser checks and existing laying regressions passed**. Another 34 furniture/kitchen Python regressions passed before publication. Counts are not added across rounds; see [verification details](docs/updates-2026-10-24.md).

| Physical herringbone and per-board selection | Furniture groups and handles |
| --- | --- |
| ![Herringbone, uploaded material and hidden-board example](screenshots/herringbone.png) | ![Furniture group and 3D handles](screenshots/furniture-groups.png) |

*Isolated acceptance scenes. Blue boards use a project-created striped upload; gaps demonstrate hiding, not structural openings or a finished design. Color uploads did not generate normal/roughness maps. Chevron/complex patterns and nested/mixed groups were pending at this stage. Initial reveals and ordinary frame fitting followed on 2026-10-25.*

## Previous update · 2026-10-23

- **Kitchen sinks/hobs and actual holes**: simplified equipment on ordinary base cabinets; editable hole dimensions, relative position and inset depth. Worktops and cabinet top panels both avoid holes. Straight/L-shaped groups carry equipment through movement, right-angle rotation and copying, with checks for margins, hole spacing, internal structure and drawer envelopes.
- **Floor origins and three laying patterns**: straight, half-offset and third-offset grids; piece dimensions, origin, joint width/color and orientation; actual clipping to concave rooms, holes and multiple regions, with shared 2D/3D settings and legacy appearance preserved by default.
- **Unified workbench U01–U05**: top-level 2D/3D switch, five shared tool groups and property positions; consistent apply/cancel, Esc and unapplied-edit protection; repeated unchanged basic edits do not create history or autosaves.
- **Auxiliary views and canvas controls**: collapsible 3D preview and 2D camera map; furniture/kitchen movement axes, plane and rotation handles; one undo step per gesture, with cancellation restoring the prior state.
- **Initial L-shaped kitchens**: left/right blind-corner base cabinets, main/corner/return runs, one continuous concave worktop with a real recess; preserves structure, materials and operation, with whole-group movement/right-angle rotation/independent copying.
- **Feature audit**: of 23 directions with remaining scope, 15 had a main workflow and eight lacked the stated target workflow, although some shared foundations existed. These figures do not measure the full gap against Kujiale.

Corresponding New source commit: `a1407646daa384e1bc5c7f8650724208c2118d80`. Latest flooring round: 236 Node tests, 43 targeted Python tests and new/existing-material browser checks passed. Kitchen-hole round: 230 Node tests, 48 targeted Python tests and new/existing straight/group/L-shaped browser regressions passed, including persistence, 390 px and 4K. Counts are not added across rounds; see [verification details](docs/updates-2026-10-23.md). At that stage, holes were rectangular within ordinary base cabinets and flooring offered three patterns; cross-cabinet/blind-corner/nonrectangular holes, product equipment, individual-piece editing, complex patterns, procurement lists and construction drawings remained pending.

| Kitchen equipment and actual holes | Floor origin and layout |
| --- | --- |
| ![Simplified sink, hob and worktop holes](screenshots/kitchen-cutouts-4k.jpg) | ![Floor editor and 2D layout view](screenshots/floor-layout.png) |

*Actual UI and real-time image output from local isolated acceptance scenes, not a finished interior or construction deliverable.*

| Unified workbench and canvas handles | Left/right blind-corner L-shaped kitchens |
| --- | --- |
| ![Unified 3D workbench and furniture handles](screenshots/unified-workbench.png) | ![Continuous L-shaped worktop and cabinet group](screenshots/l-kitchen.png) |

*Actual UI from isolated acceptance scenes. Red boxes show current-pose collision aids; these screenshots document functionality, not a completed design.*

## Previous update · 2026-10-20

- **Panel seams and trim**: regular grids, adjustable gaps, perimeter rectangular trim and independent materials, preserving actual openings.
- **Single-floor rectangular elements**: columns, beams, flues and pipe enclosures with 2D placement, dimensions/elevation, 3D materials, collision and headroom under beams.
- **Custom wardrobes/storage**: boards, 1–6 proportional compartments, shelves, rails, internal drawers and per-compartment door operation/materials.
- **Straight kitchen runs**: base/wall cabinet presets, ordered alignment and one continuous base-cabinet worktop with adjustable thickness, overhang and material.

Corresponding New source commit: `e6f30749e0fd2550187cd1785b70a701efeb8acd`. All 217 Node tests, 60 targeted Python tests and browser acceptance records for all four features passed; see [historical verification](docs/updates-2026-10-20.md). Group operations and L-shaped blind corners/continuous worktops followed on 2026-10-23; ordinary rectangular equipment holes were added in the latest 2026-10-23 round. More hole shapes, structural-element/room geometry integration and schedules/drawings were still pending.

| Wardrobe interiors and operation | Straight kitchen and continuous worktop |
| --- | --- |
| ![Wardrobe compartments, doors and internal drawers](screenshots/wardrobe-open.png) | ![Base/wall cabinets and continuous worktop](screenshots/straight-kitchen.png) |

*Actual results from isolated feature demos. Showcase publishes summaries and screenshots; New maintains complete code, assets, tests and the feature inventory.*

## Previous update · 2026-10-19

- **Precise orthogonal wall drawing**: blank/traced plans, continuous walls, physical length/thickness, fixed ends and endpoint dragging; connected walls update together with opening checks. Diagonal/curved walls remained pending.
- **Interior wall finishes**: flat feature panels, vertical slats and room skirting with position, size, thickness and solid/PBR materials, clipped to actual openings.
- **Ceilings and windows**: actual ceiling/dropped-ceiling/cove materials, horizontal 2–6-leaf windows and per-leaf operation.
- **Project management**: names, thumbnails, search and redo; applied edits autosave locally and can be recovered, including imported GLB assets. Unapplied forms are not recovered; undo history restarts between sessions.

Corresponding New source commit: `5ab0ec185db65707aa657d005dfc7bdae29eca6b`. This repository continues to publish summaries and actual screenshots only. Each push updates both New's full project and Showcase summaries, with verification scope in the [round record](docs/updates-2026-10-19.md).

| Feature wall preserving a window opening | Vertical timber slats |
| --- | --- |
| ![Feature wall and window opening](screenshots/background-wall.png) | ![Vertical timber slats](screenshots/slats-wall.png) |

*Isolated feature demos showing actual UI and geometry, not a complete interior design.*

## The problem it addresses

Walls, openings and furniture in a floor-plan image need to become editable objects before dimensions, furniture layouts and spatial effects can be adjusted. The project follows this workflow:

**Import plan → Recognize candidates → Review manually → Calibrate scale → Edit in 2D → Design in 3D → Save and export images**

Recognition is a starting point. Users can correct false detections, add missing objects and confirm room boundaries before continuing the design.

## Implemented capabilities

| Stage | Current capability |
| --- | --- |
| Plan recognition | PNG/JPG/WebP import, candidate walls/openings/furniture, layers and numbered navigation |
| Geometry review | Orthogonal walls from blank/traced plans, physical length/thickness/endpoints, short-gap connections, closure diagnostics and opening constraints |
| Scale and regions | Known-length calibration, fallback scale estimation, centerline/room-side/solid-wall projection lengths, region split/merge and element-aware paveable area |
| 2D and 3D | Walls, openings, floors, furniture and ceilings generated from the same editable element data |
| Furniture layout | 17 procedural furniture/fixture categories; temporary cross-object selection, mixed/nested groups, move/rotate/copy, scaling/batch properties, rectangular fitting and multi-segment clearance checks |
| Models and materials | Five external CC0 furniture GLBs, six original CC0 lamp GLBs and local imports; local brand/series/SKU catalog; 160 base/14 furniture materials, five-map PBR, GLB parts/room wall sides, cross-object replacements and upload-library/cache management |
| Doors and windows | Hinged, fixed glazing, double/unequal double doors, dual-track sliding and horizontal multi-leaf windows, with per-leaf operation synchronized in 3D |
| Interior walls | Flat feature panels, vertical slats, regular seams, perimeter trim and room skirting; adjustable size/position/materials, avoiding openings |
| Single-floor elements | Rectangular columns, beams, flues and pipe enclosures with 2D placement, dimensions/height/elevation and 3D materials |
| Custom cabinetry | Wardrobe/storage compartments, shelves/rails/internal drawers and operation; straight base/wall runs, left/right blind-corner L-shaped base runs and continuous worktops, group movement/right-angle rotation/independent copies |
| Editing workflow | Shared 2D/3D workbench, five tool groups/property positions, collapsible views and furniture/kitchen handles; consistent apply/cancel/Esc, unapplied-edit protection and unchanged-edit history protection |
| Ceilings and lighting | Local/perimeter/multilevel ceilings, per-face materials, free curves/height surfaces, variable profiles, curved rails/motion, six refined light types, light groups, daylight/indoor shadows and soft cove bounce |
| Viewing and output | First-person walking, named views, rotated/multiple capped section views and JPG/PNG image export up to a 3840-pixel longest edge |
| Editing and persistence | Preview/cancel, undo/redo, names/thumbnails/search, local autosave/recovery and independent manual versions |

See [features and limitations](docs/features.md) for detailed status and constraints.

## Actual application screenshots

### 2D workbench and object editing

![2D plan recognition and furniture property editing](screenshots/workbench.png)

Walls, openings and furniture have separate markers. Tools and assets are on the left; selected-object properties are on the right.

### Room regions and reference areas

![Room regions, contours and area editing](screenshots/floorplan-regions.png)

Reference areas are calculated after region boundaries and scale are established. Recognition and automatic regions still need manual review.

### Materials, openings and lighting

| Wall material editing | Dual-track sliding door |
| --- | --- |
| ![Material editing for one wall side](screenshots/material-editor.png) | ![Dual-track sliding glass door](screenshots/sliding-door.png) |
| Each wall side can have its own color/material preview | One moving leaf slides along two tracks behind the fixed leaf |

![Actual cove-lighting preview](screenshots/cove-lighting.png)

*Cove lights illuminate nearby ceilings and approximate soft wall lighting with one diffuse bounce. This image is a feature demo.*

See the [screenshot index](screenshots/README.md) for the material overview and real furniture-model previews.

## Technology and engineering focus

| Layer | Technology |
| --- | --- |
| Images and recognition | Python, NumPy, Pillow, OpenCV, optional ONNX Runtime |
| Spatial geometry | Shapely and wall/opening/region geometry processing |
| Browser interaction | JavaScript ES Modules, HTML/CSS and SVG 2D editing |
| 3D preview | Three.js, WebGL, PBR materials, GLB models and real-time shadows |
| Local service and persistence | Python HTTP service, local project files and asset management |
| Verification | Python unit/API tests, Node.js geometry tests and Playwright browser regressions |

Engineering focuses on consistent 2D/3D data, a complete preview/apply/undo/save cycle, and practical browser costs for materials, models and lighting. See the [architecture overview](docs/architecture.md).

## Future directions

P23 C01–C08, P16 F01–F08, P18 M01–M08 and P35 local ceiling/lighting workflows are implemented within their agreed scopes. Further work follows actual needs for product models/mechanisms, diagonal walls/irregular elements, additional installation details and model compatibility; external online vendor brand services still await provider selection and connection. Drawing/model exchange remains lower priority. Procurement quantities, construction pricing, cloud collaboration and AI layout are not implemented. Nineteen directions retain future scope: thirteen have a main workflow and six lack the stated target workflow. These counts are not completion percentages.

## Documentation languages and publication

English is the default repository home (`README.md`); [中文](README.zh-CN.md) opens the Chinese home. Every documentation page has an English `.md` and a Chinese `.zh-CN.md` counterpart, with a language switch to the same page. Feature lists, architecture, demo guides, screenshot captions/alt text, asset notices and dated updates are maintained in both languages. Navigation stays in the selected language; both versions share the original screenshots, whose application UI remains as captured.

Each release records implemented capabilities, remaining scope, verification and the corresponding New commit in both languages. Historical verification remains attributed to its original round. Check content consistency, language switches and relative links before declaring publication complete.

Push the source working branch and update Showcase in the same round. Open or update the source pull request against New’s `main`. Push Showcase documentation directly to its `main` using a fast-forward update. Showcase does not require a PR or wait for the source PR to merge. While the source PR is pending, record its full branch commit SHA and PR link. After it merges, sync the SHA recorded in Showcase to the commit on New’s `main`. Verify the source branch, source PR and Showcase `main` after pushing. [Source collaboration guide](https://github.com/ETET114514/GewuZhizaoNew/blob/main/README.md#github-%E6%8E%A8%E9%80%81%E7%BA%A6%E5%AE%9A)

[Current source policy on New main](https://github.com/ETET114514/GewuZhizaoNew/blob/ac1d99fc19fa75ea945a34f8933f4f8b8867aeb4/README.md#github-%E6%8E%A8%E9%80%81%E7%BA%A6%E5%AE%9A)

The 2026-11-19 update covers collaboration documentation. The source PR checked documentation links, anchors and Git diffs, and passed targeted Node and Python checks. [Source PR](https://github.com/ETET114514/GewuZhizaoNew/pull/1) · [Merged source commit](https://github.com/ETET114514/GewuZhizaoNew/commit/a2602ebc5220ffc69f50745fcbb8181c4647c05e)

## Source code and assets

Source code is private due to ongoing development and intellectual property considerations.

The complete source is held in a private repository. This Showcase contains documentation and screenshots; it does not distribute source code, model weights, original project data or an executable application.

Screenshots use the actual interface or rendered results. Some are isolated feature demos rather than complete interior design cases. See the [asset notice](NOTICE.md) for third-party models and materials.
