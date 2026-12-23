# Features and current limitations

**English** | [中文](features.zh-CN.md)

## 2026-12-23 · Door and window recognition

The recognizer follows offset sliding tracks and preserves short wall sections beside openings. Review prompts flag possible equipment frames, unsupported windows and ambiguous balcony edges. The moving panel and clear width still need confirmation.

[Walkthrough, limits and verification](updates-2026-12-23-openings.md)

## 2026-12-18 · Room boundaries and furniture clearance

On orthogonal plans, trace a path outside or between two points, compare temporary closures and confirm one newly enclosed room. For furniture, link up to six measured clearances per candidate, preview a rectangular envelope and check a route. Automatic routing keeps the heading fixed. Lifting, tilting and stairs are outside the model.

[Walkthrough, limits and verification](updates-2026-12-18-rooms-and-fit.md)

## 2026-12-06 · P21 CAD views, dimensions, and text

Apply named views, curved viewports, saved layer states, external LAS, and layer filters. Read saved dynamic-block geometry, wrap planar MTEXT, and extract editable radial, angular, arc-length, and ordinate dimensions. [Scope and limits](updates-2026-12-06-p21-cad.md)

## 2026-12-01 · P21 CAD import and display

Import DXF or read DWG through a configured local LibreDWG converter. Select a floor by top-level block, crop from the full drawing overview, and calibrate scale with a known length. CAD display adds optional original colors and linear gradient fills. [Scope and limitations](updates-2026-12-01-p21-cad.md)

## 2026-11-28 · P21 DXF walls and reusable import records

Build editable orthogonal, sloped, and circular walls from selected DXF centerlines or paired outlines. Confirmed opening axes or supported symbols can bridge gaps and create editable apertures. Round-trip supported wall sections and opening properties through wall-axis DXF. Reopen a saved import record or apply its layer settings to a revised drawing. [Scope and limits](updates-2026-11-28-p21-dxf.md)

## 2026-11-26 · P24 general software acceptance

P24 passed coordinated cabinet opening, continuous disassembly with timed tools and hand reach, and STEP/BREP hidden-line drawing. The five packages for product mechanisms, actual appliances, manufacturer hardware, installation processes, and CNC delivery are deferred. Closed tool meshes preserve holes, cavities, and enclosed islands. [Scope and evidence](updates-2026-11-26-p24-closeout.md)

## 2026-11-23 · P24 offset routes around blocked turns

A board or tool can pass a blocked turn waypoint, leave the centerline before the obstruction, advance on a parallel offset, and turn in place. It can then rejoin diagonally or travel farther along the offset before making a lateral join. The search retains authored waypoints and later turns, and can also detour a separate straight obstruction.

This geometric check covers configured board, tool entry and withdrawal, and retained-tool transfer routes. It uses a bounded search and a 16-point, 50 m route limit. Manufacturer-specific assembly processes, fasteners, support and load checks, and CNC remain open. [Scope and evidence](updates-2026-11-23-p24.md)


## 2026-11-20 · P24 joint collision search for boards and tools

[Merged source commit 4e634dc](https://github.com/ETET114514/GewuZhizaoNew/commit/4e634dc8d72c61db9b72b6d270e211b1fae3828b) · [Source PR #3, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/3) · [Scope and evidence](updates-2026-11-20-p24.md)

One candidate can detour around a blocked move and change when a board or tool turns. The search covers board movement, independent tool entry and withdrawal, and retained-tool transfers.

The preview shows both the original segment numbers and the final execution segment after inserting detour points. A candidate can be applied after the full disassembly route passes geometric checks.

## 2026-11-18 · Wall reference ranges and kitchen drawing/contact workflows

[Source 9b48db1](https://github.com/ETET114514/GewuZhizaoNew/commit/9b48db190e64f437662d0ac37662332151c6fe97) · [Scope and evidence](updates-2026-11-18-p12-p24.md)

Implemented: declared fraction/mm multi-segment reference migration through supported split/merge/reversal/source selection/node/fillet operations; single-wall axis-length elevation, local normal section and actual level slice; straight/L/U front/internal/plan kitchen sheets; explicit 2–10 group combinations with actual offsets, upper/lower interval clearances and equipment checks; one selected cabinet’s actual-board isometric/exploded views; separate single-cabinet, cross-cabinet and countertop/equipment material checks. Shared board IDs, source revisions, selection, persistence and drawing packages remain connected.

Full P12 and P24 remain unfinished. These are bounded reference drawings and geometric checks. Unknown reference semantics, arbitrary wall topology, complete construction details, professional hidden-line removal, hardware/connection strength, installation constraints, assembly order/motion and manufacturer CNC remain open. Equipment is the existing schematic geometry; an overlap may be intended embedding and requires review.

Development evidence: 809 full Node tests, 57 related Python tests, 15 new Edge workflow groups, and the existing 14 cross-cabinet/11 single-cabinet browser groups passed. Independent GEOS checks cover 24 normal/low-upper-cabinet cases; actual ZIP/CSV/HTML/JSON and native-dimension CAD downloads were read back. Publication preparation additionally passed 22 P12 reference-range/wall-drawing Python tests on 2026-11-18. Counts overlap and are not added; no full Python rerun or fresh rerun of every earlier browser suite is claimed. Showcase publication checks bilingual pages, links and screenshot provenance.

## 2026-11-16 · Continuous wall sections, curved junctions and typed references

[Source 00dd9d8](https://github.com/ETET114514/GewuZhizaoNew/commit/00dd9d883d67ce5c9be5de6e7b9fae626efedbc0) · [Scope and evidence](updates-2026-11-16-p12-sections.md)

This delivery adds real piecewise-linear thickness/height on finite straight and arc walls, sloping roofs and actual openings; continuous tangent-fillet transitions and host following; multi-wall line/circle endpoint reconstruction; explicit thickness/height/material sources for variable overlap sections; declared external reference migration; and arbitrary-angle room net dimensions with endpoint elevation/band checks. The new data participates in 2D/3D, split/trim/merge, room finishes, P27, quantities, persistence and drawing exports.

Full P12 remains unfinished. Profiles have 2–64 controls, 50–600 mm thickness and 100–20000 mm height; all heights may inherit globally, without mixing inherited and numeric controls. Junctions select 3–12 wall ends with 0–1000 mm movement: retain supports, explicitly rotate straight supports, or reconstruct a circle while retaining its far endpoint/tangent and curvature direction. No valid finite solution or unsupported references rejects the edit. Typed JSON Pointer bindings cover fraction, station and host semantics, including one-to-many rebinding; undeclared business/program semantics stay protected. Elevation checks qualify the measurement-line endpoints, without inferring a new room partition/area at that height. Arc geometry uses the existing bounded sampling; collision stays conservative and quantities retain nominal axis-based face-area conventions. Arbitrary surface/topology transition bodies, undefined reference semantics, complete construction sections/details and unlimited report-external inference/global-optimum guarantees remain open.

Source validation on 2026-11-16: **1363 full Python tests** across all 183 modules, **760 full Node tests**, **78 final related Python checks**, and **14 new real Edge workflow groups** passed. Six existing browser suites were rerun: path finishes, closeout, engineering, whole-room/node, original path walls and P27 drawing export. Final related checks also verify the last calibration/projection binding branches. Coverage includes independent mesh-volume and spiral-length checks, real 3D viewing, holes, split conservation, inheritance, transition following, curve-support reconstruction, explicit overlap sources, external bindings, undo/redo, save/reopen and 390px. Independent downloaded DXF/PDF extraction confirms 5317 mm angled and 3760 mm height-band net dimensions. Counts overlap and are not added. Showcase publication verifies bilingual pages, local links and screenshot provenance without rerunning application suites.

## 2026-11-16 · P12 room finishes, live net dimensions and straight-wall junctions

[Source 65ad14a](https://github.com/ETET114514/GewuZhizaoNew/commit/65ad14a203f1e00fc7e36aebf07fda4530b349a2) · [Scope and evidence](updates-2026-11-16-p12-room.md)

This batch connects whole-room planar finish boundaries for existing orthogonal, angled and arc walls, including holes and finish-thickness step connectors; P27 live horizontal/vertical interior net dimensions; and explicit common-support endpoint consolidation for 3–12 straight walls. JSON/SVG report the finish contour, while existing DXF/PDF/PNG drawing exports include the current linked P27 values. Finishes remain measurement policies rather than new finish solids.

Full P12 remains unfinished. Arc finish contours use at most 0.5 mm sagitta sampling; their perimeter is a sampled polygon length, distinct from the existing analytic single-wall along-path report. Whole-room contours are planar gross boundaries without opening or height-band deductions. P27 stores room identity, relative measurement-line position and interval intent; ambiguous room changes or interval-count changes become unresolved. Junction consolidation preserves original straight supports and allows 0–1000 mm endpoint movement, with at least 100 mm wall remaining; unsupported references, opening truncation and new overlap reject the complete edit. Curved/moving-support nodes, continuous variable thickness/height, unknown-reference reconstruction, arbitrary topology, full construction sections/details and unlimited report-external inference/global-optimum guarantees remain open.

Source validation on 2026-11-16: **1349 full Python tests** passed across all 181 modules in four independent processes; **753 full Node tests**, **66 final related Python tests**, **12 new Edge workflow groups** and **24 existing P12 browser groups** passed. Final related/browser checks also cover the last source-snapshot guard. Real save/reopen, live wall-edit identity migration, undo/redo, stale-source refusal and 390px were checked. Downloaded DXF/PDF were independently read back with the updated 3720 mm value; PNG is 1754 × 1240. Counts overlap and are not added. Showcase publication checks bilingual content, local links and image provenance without rerunning application tests.

## 2026-11-16 · P12 wall engineering and path-side finish measurement

[Source 9189120](https://github.com/ETET114514/GewuZhizaoNew/commit/918912079639253fb9ad7cfcb07d010239d822ed) · [Scope and evidence](updates-2026-11-16-p12.md)

P12 now connects resumable exhaustive enumeration of the current diagnostic report; explicit straight, bent and circular gap routes between supported wall ends; tolerance-based overlap projection and known-reference migration; adjacent orthogonal/collinear/cocircular wall sections with independent height, real materials and inheritance; and analytic two-host line/arc fillets with explicit unequal-thickness steps, radius edits and continued following. Cross-section wall panels and skirting preserve live host chains and existing piece data. Angled/arc wall sides also gain piecewise construction-finish policies, global inheritance, along-path axis/structure/finish lengths, opening projection/section/full-height-band deductions, and revision-bearing CSV/JSON.

Full P12 remains unfinished. Enumeration certifies only the current finite report after completion (at most 100 reported candidates, 20 selected gaps and 500 resulting wall segments), without report-external semantic or unlimited global-optimum guarantees. Projection requires an explicit supporting line/circle and a tolerance of at most 10px; unknown references and unsupported conflicts reject the complete edit. Fillets require a valid finite analytic solution and preserve explicit thickness steps. Path-side finishes are measurement policies, without new finish solids, whole-room nonorthogonal finished-face reconstruction, step-connector lengths, multi-wall node reconstruction, continuous variable sections or P27-linked construction sheets.

Final source-stage rerun on 2026-11-16: **1342 full Python tests and 744 full Node tests passed**. Real Edge acceptance passed 5 new path-finish groups plus the existing 9 closeout and 10 engineering groups, with no unexpected page/HTTP errors. Coverage includes independent arc formulas, real CSV/JSON read-back, preview/cancel/history, actual panel pieces/volume, door poses, project save/reopen, and 390px layouts; Python also checks restore/ZIP. The 8 new Python tests are included in the full-suite count. Earlier dated counts overlap and are not added. Showcase publication checks bilingual documentation, relative links and screenshot provenance; it does not repeat application tests.

| Implemented in this batch | Remaining P12 scope |
| --- | --- |
| Current-report enumeration; explicit routes; projected overlap and known-reference migration; independent adjacent sections; two-host tangent fillets; path-side finish/height-band reports | Report-external unlimited inference; arbitrary curves/topology; whole-room nonorthogonal finished faces and linked construction sheets; multi-wall nodes, continuous variable sections and unknown references |

![Arc-side inherited and explicit finish policies](../screenshots/p12-path-finishes.png)

## 2026-11-14 · Spatial tools, cabinet views and purchasing

[Source 2c0bbbb](https://github.com/ETET114514/GewuZhizaoNew/commit/2c0bbbb7c9481c78dec968c07d40b92ef56eb7da) · [Scope and evidence](updates-2026-11-14.md)

The four agreed spatial adaptations now connect wall-image evidence, independent functional zones with actual lamps, diagnostic dimension chains, and bounded vector-PDF/HouseSpec structure import. This source push also delivers P24 single-cabinet four-view/board-linked drawings and P28 multi-order purchasing, remaining-demand drafts, batch receipts/returns and supplier documents with reference histories.

Zones preserve physical rooms and flooring quantities; color overlays are illustrations. Dimension suggestions do not move geometry. PDF extraction is limited to independently drawn straight/polygon edges, and HouseSpec imports one floor of supported structure with explicit unsupported-item reports. Full P24 kitchen/assembly/process drawings and full P28 inventory, arbitrary manufacturing and external identities/ERP/payment/signature/CNC integrations remain open. No universal recognition accuracy is claimed.

Evidence: 744 full Node and 58 related Python tests, 22 new browser groups and existing P31/DXF-axis/wall-review regressions passed in this development batch. Immediately before publication, another 27 P24/P28-related Python checks passed. Counts overlap; no full Python-suite or complete rerun of prior cabinet/procurement browser evidence is claimed. Showcase publication checks bilingual documentation, links and image provenance.

## 2026-11-13 · P28 manufacturing references and local procurement

Source [7714f04](https://github.com/ETET114514/GewuZhizaoNew/commit/7714f0486a557d35aa069b249a37d29947030ed6) · [P28 manufacturing references and local procurement](updates-2026-11-13-p28.md)

- Frozen quote versions retain source revisions and SHA-256, settings reuse, per-item/specification comparisons and complete HTML/CSV/JSON differences independent of UI filtering.
- Material BOM confirmations expire when source geometry changes. Cabinet reconstruction and manual concave boards preserve through holes, top-face pockets, contour edging and depth-aware volume; circles use 64-sided geometry. CNY/USD/EUR/GBP/HKD use manually confirmed exchange rates and mixed tax/discount allocation.
- Cover/contact deductions are limited to supported cuboids; overlapping contributors are unioned once and geometry fingerprints invalidate stale confirmations. Unsupported shapes require review.
- Rectangular-blank guillotine planning compares up to 16 deterministic strategies within a fixed search budget, respects trim/kerf/rotation, and lists reusable/small offcuts. It does not guarantee the global optimum.
- Frozen manufacturing packs include A4 vector PDF, dimensioned SVG, millimeter DXF with native linear dimensions and depth/source XData, feature/directory CSV, geometry JSON, stock SVG, piece labels and a per-file hash manifest. These are manufacturing references, not controller-ready CNC.
- Local purchase drafts use frozen manufacturing demand; stock-sheet lines replace board-piece demand to prevent duplication within an order. Release, partial receive, return, re-receive and closure validate quantities, exact retry IDs and source state. Project history/save/reopen and complete CSV/HTML/ZIP exports retain source provenance.

Remaining work includes arbitrary surface/solid deductions and external board reconstruction, multi-/back-face machining, manufacturer hardware/load checks, global irregular nesting and actual inventory, additional currency/tax rules, real identities/roles and shared approvals, online signatures, supplier ERP/payment and machine-specific CNC. Supplier/API/deployment, tooling and hardware documentation is still required for the external scope. Local approvals and entered actor names are not authenticated identities; the hash-linked event history is editable through project history and is not an immutable ledger.

Validation on 2026-11-13: **737 full Node tests and 70 related Python tests passed in the final pre-push rerun**; this is not a full Python-suite run. Earlier acceptance in this development batch passed the new procurement browser workflow and five existing P28 browser flows sequentially, including narrow layouts, plus independent ZIP/SHA-256, DXF, CSV and PDF read-back. These browser/export checks were not rerun for Showcase publication. Earlier counts overlap and must not be added. One earlier parallel browser startup failure was retained; subsequent sequential runs passed.

## 2026-11-10 · Project delivery, native CAD dimensions and geographic sunlight

Source [0de6906](https://github.com/ETET114514/GewuZhizaoNew/commit/0de69064f7a98e5cab7dd4db0e9707ab3a6ce458) · Scope and evidence: [Project delivery, native CAD dimensions and geographic sunlight](updates-2026-11-10-delivery-sun.md)

Project delivery now combines four recomputed schedules (room areas, furniture sizes/room assignment, openings and structural elements), searchable review lists, filtered CSV and offline HTML/JSON with a same-snapshot drawing/schedule ZIP. Drawing sets add optional project covers/directories; straight DXF dimensions can be native DIMENSION entities, retaining unit-aware numeric placeholders and graphic blocks. Geographic sunlight uses latitude/longitude, local date/time, an explicit UTC offset and drawing north, with 24 hourly samples, CSV/JSON records and preview/apply/cancel/history. Below-horizon direct sun is disabled.

Source updates since the previous showcase also include arbitrary-angle structural/member transforms, visible-dimension reference sheets/drawing sets, labor/custom-fee/tax quote sheets and a persistent local render gallery. See dated source records; these earlier subscope tests are not claimed as rerun by this showcase update.

These remain reference deliverables: exported CAD dimensions are not constrained to walls; arc/net conventions that differ from endpoint distance stay static. Schedules are not manufacturing/procurement BOMs or formal approvals. NOAA fractional-year solar positions are approximate geometric directions, without refraction/weather/timezone lookup or regulatory sunlight-duration/illuminance analysis. Ambient/HDRI/interior lighting remains separately controlled. No cloud collaboration or DWG completion is claimed.

Source-stage final evidence: **692 full Node tests and 75 related Python tests**, plus real Edge workflows, 390px checks and independent read-back of native DXF entities, ZIP hashes/shared revisions and downloaded solar CSV/JSON. Earlier stage counts overlap and are not added; no full Python rerun. Showcase publication checks documentation, relative links, bilingual navigation and image provenance, without rerunning application suites.

## 2026-11-07 · Local rendering and model/plan delivery

Source [f913696](https://github.com/ETET114514/GewuZhizaoNew/commit/f913696701fd4c8e94aaea153ea14f6d65bb86b1). [Scope and evidence](updates-2026-11-07-render-exchange.md)

Local P19 path tracing now uses an isolated Worker/OffscreenCanvas scene, multiple light bounces, finite area/spot lights, local HDRI, region rendering, saved-view batches, reusable recipes, pause/resume and early finish with actual/target sample metadata. P20 exports static meter-based GLB/embedded glTF, millimeter DXF axes and wall/room/furniture footprint layers, plus fixed-scale A4/A3 vector PDF or DPI-tagged PNG. Room holes, opening gaps and rotated furniture envelopes are retained; labels avoid outlines. Earlier source changes since the previous showcase also expanded furniture and added wall cleanup, batch arrangement and a globally accessible design assistant.

These are delivered subscopes, not completion of all P19/P20 work. No cloud renderer, IES, EXR import, geographic sun study, persistent render history, DWG, construction drawing sets or P27-linked sheet dimensions. Furniture exports are envelopes; door/window symbols remain axes, not detailed frames/swings. Non-ASCII paper labels currently use Unicode escapes; DXF preserves original text. Rendering requires local WebGL2/float buffers; the gallery is session-only. Small synthetic samples do not establish high-resolution speed, photorealistic quality or recognition generalization.

Source-stage evidence: **666 full Node tests and 28 related Python tests**; actual GLB/glTF round trips, DXF/PDF/PNG downloads, independent ezdxf/Pillow/pypdf reads, vector scale bars, cancellation/failure restoration and 390px layouts passed. One glTF download run timed out; the isolated retry passed and the failed log is retained. Earlier render-control acceptance reported 660 Node/12 related Python tests and real pause/resume/early-finish checks. Counts overlap and are not summed. The render sample is 320×180/64 samples; separate 16×16/1024-sample HDR and 32×18/64-sample region checks are small-scene evidence, not 1920–3840px benchmarks. This showcase synchronization checks documentation, links and asset provenance; it does not rerun the source test suites.

Earlier dated sections preserve their historical scope; see the newest dated section above for current status.

## 2026-10-31 · P26 and P13 closeout · Current features and boundaries

Source [77736ba](https://github.com/ETET114514/GewuZhizaoNew/commit/77736bac6b0e83db23a9c269ad21c66d09f9c1d9); [scope and evidence](updates-2026-10-31-closeout.md).

P26 local/self-hosted delivery adds automatic room viewpoints, project-carried panoramas/hotspots/recipes and explicit model recapture preserving scene identity. A separate read-only service provides optional passwords, server expiry and revocation. Ordered/trimmed clips, one local audio track with offset/volume and deterministic 720p/1080p, 24/30fps H.264/AAC MP4 use preview followed by explicit download.

P13 closes its established orthogonal room-side scope: global → room → wall-side finish thickness, finish-face net lengths, horizontal height sections/full-band continuous solid lengths and datum. P27 stores linked dimension intent rather than cached numbers, with batch deduplication, split migration, invalid references and shared units. Relevant project resources/settings support history, recovery and ZIP transfer; measurement snapshots export as CSV/JSON.

The current inventory retains 17 future directions: 13 with corresponding main workflows and 4 without the listed target workflow. No completion percentage is calculated. P26 local/self-hosted and P13 established orthogonal measurement scopes are removed from the pending list.

Sharing defaults to loopback and supports a separate network interface/fixed port/public origin configuration; no hosted public deployment or team-account service is supplied. Recapture is explicit and published shares remain snapshots; ordered hotspots do not certify passage. MP4 samples existing real-time lighting, rather than offline ray tracing or a professional multitrack editor. P13 finish thickness defines a manual calculation boundary within orthogonal wall sides; nonorthogonal finishes, full building levels and construction PDF/DXF sets remain future scope.

The dated sections below retain historical snapshots and do not override this current status.

## Earlier panorama checkpoint (before closeout) · 2026-10-31

Source [b9ee167](https://github.com/ETET114514/GewuZhizaoNew/commit/b9ee167b494268e74a54c2e242c904004dbced65); [scope and verification](updates-2026-10-31-panorama.md). Local 2:1 interactive panorama viewing, optional JPG/PNG GPano, text hotspots and up to 10 scenes with jump hotspots and image-carrying packages. Serial 2K/4K JPG/PNG capture accepts 1-10 saved human views with per-view display and lighting settings; optional ordered previous/next navigation, preview and explicit download. P27 applying unchanged default dimension display settings no longer adds history, clears redo or rewrites autosave.

Local static images/packages only: no hosting, accounts/permissions, web sharing, automatic room viewpoint choice, live model updates or project-bound panorama storage. Ordered navigation is not doorway placement or verified passage. Limits: 32MB per image, 10 scenes/64MB images, 92MB input package; download before refresh. The standalone viewer does not infer north/GPS or interpret external crop/orientation metadata. Audio/MP4, offline rendering and the remaining P26 roadmap are still open.

## Earlier design checkpoint · 2026-10-30

Source [0f28b3e](https://github.com/ETET114514/GewuZhizaoNew/commit/0f28b3e043333f733bcf8c89ca6fc11f0b6eb1cf); [full scope, limits and dated verification](updates-2026-10-30-design.md). P15 wall heights/splitting/angled and arc walls, P26 continuous entry-to-room walkthroughs/recording/panoramas, P27 live associated dimensions and P28 basic quantities/reference quotes are implemented in their stated subscopes. Complete CAD, construction drawing sets, manufacturing/procurement quotations, multilevel/shared tours and independent recognition generalization remain open. The current 19 directions comprise 15 with corresponding workflows and 4 without the listed target workflow; no completion percentage is calculated.

## Earlier CAD checkpoint · 2026-10-30

The agreed local P21 version passed acceptance: seven templates, DXF references and confirmed modeling, plus P17 glTF imports, P30 obstacle-avoiding walking/fixed-pose carrying and P31 correction/OCR/complete evaluation tools. Complete CAD and independent generalization remain open. Source [d9338b5](https://github.com/ETET114514/GewuZhizaoNew/commit/d9338b5dd8194e8acb36768fa068e6626959531e); [full scope and evidence](updates-2026-10-30.md).

138 DXF/41 template Python checks, 514 frontend tests and 50 new/165 existing P21 browser groups passed. Python groups overlap and are not summed. Nineteen directions retain future scope: thirteen have corresponding main workflows and six have not implemented the listed target workflow. No completion percentage is calculated.

## 2026-10-28 implementation checkpoint

P30 Z01–Z06, P17 local organization, P19 batch-view export, P25 cell/bay materials, P29 portable projects/comparison and P31 independent dimensions are implemented in their stated scope. See [scope and 503 frontend / 43 Python / 18 browser verification](updates-2026-10-28.md).

Updated: 2026-10-31. This page separates current implementation from future plans.

## Implemented capabilities

| Module | Implemented | Current limitations |
| --- | --- | --- |
| P15 wall authoring | Heights, physical splitting, arbitrary-angle straight/arc walls, basic hosted openings, actual rooms/materials/persistence | Full CAD constraints and specialized curved-wall detailing pending |
| P26 presentation | Walking/guided tours, panoramas/GPano/hotspots/scenes, room/saved-view capture, project resources/explicit updates, password/expiry/revocable read-only shares and clipped audio MP4 | Local/self-hosted; public reachability needs deployment; no offline ray tracing/professional multitrack editing or certified jump passage |
| P27 dimension intent | Interior region scans, door/window positioning, associated/fixed dimensions, units/offsets/history/geometry and scale updates, split migration | Structure/region reference distances, not finish-surface certified construction sets |
| P28 basic quantities/quotes | Floors/wall references/cabinet projection or rectangular-board area/items; rates/loss/inclusion/totals and CSV | Complex boards pause area pricing; no procurement nesting/hardware/formal contracts |
| P21 local CAD/templates | Seven skeletons/personal reuse, CAD reference display, confirmed centerline/boundary walls, opening symbols and room-name text; shared 3D/history/persistence | Candidates need review; local DWG uses LibreDWG. Dynamic blocks, external references and broader real-data validation remain open |
| P31 correction/evaluation | Corrected image copies, line proposals, local OCR/confirmed names, complete rectangle/polygon annotations and grouped whole-image evaluation CLI | Does not transform existing project objects; synthetic evidence validates tools, not independent real-world accuracy |
| P30 complete-plan assistance | Usage/reports/snapshots, existing-furniture plans/atomic apply; bounded walking/fixed-pose carrying search followed by continuous checks, authored paths, opening intervals and operation zones | Finite search/current envelopes; no automatic new models, turning/lifting/tilting, global-optimum or product-specific ergonomics guarantee |
| Independent scale references | Up to 10 known-length references, tolerance/deviation and explicit recalibration with history/persistence | Does not correct stretched/perspective images |
| Local model organization | Favorites, display names, groups/tags and hash-bound metadata-file transfer | Local metadata; original model/source/license preserved |
| Project transfer and comparison | Resource-carrying ZIP export/isolated import; saved-version object/property comparison | No cloud sync or full cross-session undo |
| Saved-view batch images | Multi-select saved views, serial JPG/PNG ZIP, progress/cancel and scene restoration | At most 50 views / 256 MB; no video or offline renderer |
| Image import | PNG/JPG/WebP plus text/binary DXF with units/layers/ordinary blocks/rotation/crop and confirmed modeling | No DWG; arbitrary angled/curved editable walls, complex CAD and independent real-file compatibility remain open |
| Wall recognition | Horizontal/vertical candidates; solid/double-line walls and multiple wall colors | Unusual drawing conventions, short/diagonal/curved walls require supplementation and review |
| Opening recognition/editing | Confirm/reject candidates, add/move along walls, edit opening width/height and sill | Complex symbols can produce false/missed detections; uncertain boundaries require confirmation |
| Furniture recognition/addition | Legend matching and optional model recognition; manually add/change category, bounds and orientation | Legend matching depends on sample sources; no general recognition-accuracy figure is published |
| Wall review | Edit position/thickness/length, add walls, connect short gaps and diagnose closure locally | Does not guarantee automatic repair of a full plan; long missing walls require judgment |
| Precise wall drawing | Blank or calibrated traced plans; continuous horizontal/vertical walls, physical length/thickness, fixed ends, endpoint dragging, snapping and connection checks | No diagonal/curved walls or local wall heights in the initial version; recheck room finishes after boundary changes |
| Scale and measurement | Known length/opening/wall-thickness scale; original centerlines/corner segments, room-side net lengths and solid-wall segments excluding horizontal opening projections | No definite values for unconfirmed openings; opposite sides/different rooms counted separately; structural reference lengths exclude finish clearances and construction drawings |
| Room regions | Automatic candidates, drawing/redrawing/splitting/merging/excluding/naming; 13 usage classes with confirmation, local OCR and confirmed DXF room-name text | Incomplete boundaries affect partitioning; OCR scores are not calibrated and naming does not confirm usage |
| 3D walls | Merged wall solids, flush connected corners, actual openings with wall retained above/below | Generated from current 2D segments and height; not a full BIM element system |
| Furniture and mixed-object editing | Temporary move/rotate/copy/delete; box/click selection of furniture, independent elements and lights; mixed/nested groups, member editing/ungrouping, copied-reference rebinding, proportional scaling, batch properties, individual 2D rotation and fitting within a rectangle at any angle | Attached objects retain hosts; structural elements/kitchens remain orthogonal; original object count/dimension/clearance limits apply; additional product mechanisms are separate scope |
| Real models | Five built-in CC0 furniture GLBs and existing lamp library; static GLB, separated-resource glTF ZIP/embedded .gltf imports, unit/orientation/part materials and portable project resources | No compressed meshes/animation; packages have resource/path budgets; no external online vendor service |
| Materials | 160 base/14 furniture materials and solid colors; five-map PBR, DirectX normals, stable GLB mesh parts with original UV/physical projection, local room-side clipping, cross-object batch assignment/replacement/restoration | Each map ≤12 MB/16 million pixels, set ≤48 MB, normalized longest edge 2048; opaque JPEG color/lossless PNG data; no map generation, transparency/displacement/height maps or mesh modeling; P35 fixture-part appearance is implemented |
| Upload-library management | Name search, multi-select prefix/suffix renaming/removal, cache usage/protection reasons and cleanup after fresh checks | Up to 200 materials; only hidden caches without project/history/save/recovery/preview references can be removed; unverifiable references block deletion; library operations do not alter project history |
| Floor origins and patterns | Straight/two offset patterns, physical herringbone, 20–70° chevron, diamond/hexagon/basket weave and editable repeating motifs of 2–16 subpieces; clipping to concavity/holes/element occupancy | 6000 candidate cells per room/24000 per project; curved units, unlimited patterns, procurement waste and construction drawings not implemented |
| Individual floor pieces | 2D/3D selection, material/upload/texture, hide/delete/restore, move, proportional/nonproportional scale, numeric rotation and simple polygons; 3D/mini-view movement/eight-direction scaling handles | Retains candidate identity and records when covered by elements; global layout changes clear overrides; no rotation handle; not a structural opening |
| Opening operation | Single hinged/fixed/double/unequal double/dual-track sliding; side/top/bottom rotation and batch operation | Initial sliding type has two tracks/two leaves, one moving and one fixed, opening roughly half the width |
| Frame depth and reveal fitting | Current-library single/double/unequal/sliding doors, fixed/casement/sliding/multi-leaf windows; per-edge clear-opening fitting, explicit collinear cross-segment/orthogonal shared frames and batch settings | Continuous segments require equal thickness; orthogonal corners require zero offset; unequal-height sharing must be enabled on both sides and preserve nonoverlapping heights; ambiguous/overlapping/unconfirmed nodes are not forced; P30 separately checks modeled opening intervals |
| Multi-leaf windows | Original horizontal 2–6 leaves; actual 1–6 columns × 1–4 rows of mullions/transoms, per-cell fixed/left/right casement/top/bottom tilt and independent angles | Per-cell operation is retained separately from original window type; per-cell materials are implemented; sliding mechanisms within cells remain pending |
| Corner windows | Original equal-height right-angle sharing; explicit collinear/orthogonal windows can opt into unequal-height connections, share overlapping heights and retain solid wall/frame at steps | Gaps, third-party occupancy and ambiguous nodes are not forced together; non-right-angle/arbitrary connections and product details pending |
| Frames, insect screens and bays | Actual flat/stepped/beveled profiles, independent fixed/hinged/dual-track screens, door transoms/sidelights and rectangular three-sided bays with solid top/bottom boards | Frame/leaf/screen states independent; bay sides are fixed glass; independent six-surface bay materials are implemented; product hardware/nonrectangular bays/folding/pocket mechanisms remain pending; P30 checks current modeled opening intervals |
| Ceilings, rails and fixtures | Room/local/perimeter/multilevel/cove, per-face PBR/texture origins; closed arc/cubic contours, 4×4 height surfaces, 2–16 variable-profile stations; six refined fixture types/six original CC0 GLBs, product GLBs, curved rails and motion preview | Height fields/vertical thickness, no self-intersection; preview positions are not saved; professional illuminance/circuits/construction drawings separate |
| Local brand-model library | Brand/series/SKU/tags/product links, search/filter/apply, hash-bound catalog import/export and project transport | Up to 2000 entries/16 MB; actual installed files/hash required; no external online vendor service connected |
| Panels and feature walls | Free straight seams/simple polygons and per-piece position/size/rotation/deletion/material; nonuniform/T seams, composite walls/recessed lights, per-slat materials, actual trim profiles/per-edge reveals and current-library frame fitting | Agreed C01–C08 types complete; curved boards/profiles, cross-wall mixed nested assemblies and extra product installation details are extensions; reveal depth capped at wall centerline |
| Single-floor rectangular elements | Original column/beam/flue/enclosure editing/material/copy/collision; optional floor-contact deductions, union/cross-room clipping, restored paving/per-piece records after movement/deletion | Off for older projects; new UI columns/flues/enclosures default on, beams off; regions/contours/structural slabs unchanged; rotation/irregular shapes/wall-opening changes/multiple floors pending |
| Custom wardrobes/storage | Width/depth/height, board/back/base thickness, 1–6 proportional compartments, shelves/rails/internal drawers, open/single/double doors, per-compartment operation/materials | Carcass reserves its footprint box; current open doors/drawers participate in collision; kitchen holes add static structure/drawer-envelope checks; full internals/continuous paths, schedules and manufacturing drawings pending |
| Kitchen sinks/hobs and holes | Rectangular/circular/rounded equipment holes and hole-only mode; ordinary/blind-corner hosts and two or three adjacent cabinets in a run; explicit shared-panel notches and internal-clearance checks for all participating cabinets | Holes around corners/across more than three cabinets/free polygons, product equipment/installation details and full motion paths pending |
| Straight/L-shaped kitchen groups | Straight/L/U same-series base/wall cabinets, left/right blind corners, continuous base worktops, group movement/right-angle rotation/independent copies and equipment-reference rebinding | Arbitrary multiple corners/irregular worktops, further mechanisms/product equipment and schedules/drawings pending |
| Skirting | Room/per-wall-side interval dimension/material inheritance, actual rectangular/beveled/stepped/grooved/custom profiles, automatic clipping/end caps against current cabinet occupancy | Orthogonal straight wall sides; cabinet occupancy uses current envelopes; curved paths, product details and inference of internal cavities pending |
| Light groups and shadows | Six light types, group switching/brightness/color temperature, daylight and indoor real-time shadows | Shadow-casting lights limited by budget/GPU; no IES or professional illuminance simulation |
| Cove indirect light | Ceiling illumination, one diffuse-bounce approximation, soft nearby-wall light and occlusion | Enabled when ceilings are shown; no multiple bounces or offline global illumination |
| Daylight control | Adjustable azimuth/elevation/brightness/color temperature/shadow quality | Direction relative to plan; no location/date-based solar calculation |
| Collision, paths and walking | Current-pose collision/restricted walking; P16 multi-segment translation/rotation continuous intervals, custom horizontal clearance and passage width/headroom; uncertain results marked for review | Existing envelopes/project criteria; no product internal cavities, lifting/tilting transport, mechanism deformation or building-code review |
| Views and images | Named views; actual section caps/holes, rotated main plane/up to six planes; JPG/PNG with 1920/2560/3840 longest edge and several aspect ratios, including current motion frame | Open meshes report unclosed contours; 2.5-million-triangle cap budget; inspection views rather than construction sections/model export; P26 adds panoramas and WebM separately |
| Saving and undo | Preview/cancel/apply, latest 50 undo/redo steps, independent local manual versions, atomic autosave/recovery of applied edits including plan/imported GLB/applied uploaded materials | Unapplied forms are not restored; undo stack restarts after reopening/recovery; read-only saved-version comparison and portable ZIP are implemented; no cloud sync |
| Project search | Name current project/rename saved versions, thumbnails, search by name/plan filename/version | Up to 100 matches; local management only |
| Workflow U01–U05 | Same workbench top 2D/3D switch, five shared tool groups/property positions; collapsible 3D preview/2D camera map; furniture/kitchen axis/plane/rotation handles; unified apply/cancel/Esc, unapplied/unchanged-edit protection | Handles cover furniture/general groups/kitchens, general groups support 2D dragging; kitchens remain orthogonal. P16 adds mixed/nested groups, cross-object selection and multi-segment paths subject to object constraints. Auxiliary views start collapsed; 2D zoom/scroll and 3D camera are retained separately; copy/remove reflect existing object scope |
| P13 shared measurement | Inherited finish thickness/net lengths, height sections/continuous solid bands/datum, linked P27 dimensions/deduplication/split migration, CSV/JSON and project transfer | Existing orthogonal room-side scope; complete construction sets, building levels and nonorthogonal finishes remain future scope |

## Planned, unimplemented or awaiting expansion

| Direction | Planned scope |
| --- | --- |
| Interior details | Curved boards/profiles, extra product installation details, product opening profiles/hardware, nonrectangular bays and complex mechanisms; C01–C08, the three opening groups and floor deductions are complete |
| Custom cabinetry | Equipment holes around corners/across more than three cabinets/free polygons, product equipment, further corner hardware/mechanisms and board drawings; L-shaped wall cabinets, U-shaped groups and this round's hole types complete |
| Workflow extensions | Arbitrary-angle kitchen groups, more product mechanisms/host types and specific transport standards; temporary selection, mixed/nested groups and custom path checks complete |
| Future material types | External online vendor brand services await provider selection/integration; P35 local product models/appearance are implemented; cross-device asset sync, transparency/displacement/height maps and mesh modeling separately scoped; P18 M01–M08 complete |
| Plan drawing | Full CAD constraint solving and specialized angled/curved-wall detailing; P15 heights, splitting and straight/arc authoring are implemented |
| Drawing/model exchange | Dimensioned PNG/PDF plans, GLB/glTF export, DXF/DWG export and DWG import; bounded DXF import is implemented |
| Recognition generalization | Independent real complete annotations, angled/complex-symbol structure writeback, measured generalization and probability calibration; image-copy correction/OCR/complete annotations/evaluation tools are implemented |
| Project management | Persistent full history and cloud sync; version comparison, packaged migration, names/thumbnails/search/recovery/redo implemented |
| Professional delivery | Complete elevations/sections/construction sets, full building levels/nonorthogonal finishes, manufacturing/procurement BOM and formal quotes; P13 orthogonal finish/height wall lengths, linked P27 dimensions and P28 basic quotes are implemented |
| Rendering/sharing | Multiple indirect bounces, IES, multilevel, hosted cloud/team accounts, automatic background recapture and professional multitrack editing; local permissioned sharing, room viewpoints, explicit updates and deterministic MP4 are implemented |
| Cloud/intelligent assistance | Cloud/collaboration, new-model addition, automatic turning/lifting/tilting routes and generative style assistance; finite existing-furniture plans/walking/fixed-pose routing are implemented |

These are development directions, not current deliverables. The present focus remains the interior editing workflow.

Current implementation and separately scoped extensions are listed above; completed subscopes do not imply every product-specific variant is implemented.

Current closeout release: [77736ba](https://github.com/ETET114514/GewuZhizaoNew/commit/77736bac6b0e83db23a9c269ad21c66d09f9c1d9), [scope](updates-2026-10-31-closeout.md). Earlier panorama release: [b9ee167](https://github.com/ETET114514/GewuZhizaoNew/commit/b9ee167b494268e74a54c2e242c904004dbced65), [panorama scope](updates-2026-10-31-panorama.md). Earlier design release: [0f28b3e](https://github.com/ETET114514/GewuZhizaoNew/commit/0f28b3e043333f733bcf8c89ca6fc11f0b6eb1cf), [design scope](updates-2026-10-30-design.md). Earlier CAD release: [d9338b5](https://github.com/ETET114514/GewuZhizaoNew/commit/d9338b5dd8194e8acb36768fa068e6626959531e), [scope and verification](updates-2026-10-30.md). Earlier P35 summary corresponds to New commit [99882a8](https://github.com/ETET114514/GewuZhizaoNew/commit/99882a803e649666153e617bcf2b132661040c9d). See [earlier P35 verification](updates-2026-10-27-p35.md). [2026-10-26](updates-2026-10-26.md) and [2026-10-25](updates-2026-10-25.md) retain their historical scope; [2026-10-24](updates-2026-10-24.md), [2026-10-23](updates-2026-10-23.md), [2026-10-20](updates-2026-10-20.md) and [2026-10-19](updates-2026-10-19.md) retain historical verification.

[Back to project home](../README.md)
