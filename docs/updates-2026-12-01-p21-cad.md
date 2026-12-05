# 2026-12-01 · P21 CAD import and display

**English** | [中文](updates-2026-12-01-p21-cad.zh-CN.md)

[Showcase home](../README.md) · [Demo guide](demo.md) · [Screenshot index](../screenshots/README.md)

[Source PR #7, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/7) · [Merged source commit 7bf6411aca8b58eb09acd11fdde41841f146b2ac](https://github.com/ETET114514/GewuZhizaoNew/commit/7bf6411aca8b58eb09acd11fdde41841f146b2ac) · [Source commit `effe5b87f25d32b2b5d441c70920a33afc61d91f`](https://github.com/ETET114514/GewuZhizaoNew/commit/effe5b87f25d32b2b5d441c70920a33afc61d91f)

## Import and model

- Read text and binary DXF. A configured local LibreDWG converter enables DWG import. Select top-level blocks when a multi-floor drawing exceeds the expansion budget, or crop a region from the full wireframe overview.
- Calibrate with two CAD points and a known length. Confirm rectangular furniture from designated layers and supported editable linear dimensions. Reuse import settings on revisions after reviewing the new candidates.
- Extended wall and opening matching covers near-concentric curved wall outlines, segmented opening axes and symbols, and compound swing polylines. Confirm the resulting candidates before creating a project.

## Display

Preview planar clipped blocks, attributes, splines, leaders, and multilines. Optional CAD colors apply to wireframes and ordinary fills. Nested inserts inherit line properties. Basic dash patterns can follow polyline vertices and retain their phase through cropping. Linear gradients use stored color stops and keep their original range through transforms and clipping.

## Verification and limits

The December 1 publishing run passed 316 DXF Python checks, 7 DWG conversion checks, 1,173 frontend checks, and Edge display, crop, and block regressions. Development checks used Autodesk multi-floor and multi-view samples to verify scoped import and overview cropping. A generated DWG retained a renderable gradient when the converter supplied valid color stops. Shifted linear gradients use a centered preview, and unsupported shapes or missing stops are reported. Dynamic block evaluation, external references, and broader real drawing coverage remain open.

[Source acceptance record](https://github.com/ETET114514/GewuZhizaoNew/blob/effe5b87f25d32b2b5d441c70920a33afc61d91f/P21_LOCAL_ACCEPTANCE.md)

![CAD display controls and diagnostics at 390 pixels](../screenshots/p21-cad-display-mobile.png)

![Generated linear gradient with a preserved central hole](../screenshots/p21-cad-gradient-hole.png)
