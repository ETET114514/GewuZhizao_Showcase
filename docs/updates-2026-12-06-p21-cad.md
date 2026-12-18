# 2026-12-06 · P21 CAD views, dimensions, and text

**English** | [中文](updates-2026-12-06-p21-cad.zh-CN.md)

[Showcase home](../README.md) · [Demo guide](demo.md) · [Screenshot index](../screenshots/README.md)

[Source PR #8, merged](https://github.com/ETET114514/GewuZhizaoNew/pull/8) · [Merged commit `11c7105b2e4d8d05eaeddc535c2aa7fb6fd79073`](https://github.com/ETET114514/GewuZhizaoNew/commit/11c7105b2e4d8d05eaeddc535c2aa7fb6fd79073) · [Source branch commit `817523b0c16dfdea0f76f883efedaf8c69283cf2`](https://github.com/ETET114514/GewuZhizaoNew/commit/817523b0c16dfdea0f76f883efedaf8c69283cf2)

## Drawing range and layers

Apply a CAD named view or layout viewport, then crop inside its outline. Supported outlines include straight-edge polygons, circles, ellipses, and supported curved polylines and closed planar splines. The reference drawing and supported wall candidates share that crop. Apply viewport layer settings, model-space layer states, external LAS, or saved layer filters.

## Blocks, text, and dimensions

- Read planar geometry saved with dynamic-block instances. Search by original name or anonymous variant. Replay restores the selected variants on the original drawing. A drawing revision or changed DWG conversion requires reselecting saved anonymous block choices.
- Wrap planar MTEXT and embedded multiline attributes to the reference width. The report keeps the original text and wrapped line count.
- Extract supported radial, angular, arc-length and ordinate dimensions as editable measurements. Export them as native DXF dimensions. The preview adds reconstruction of supported missing annotation graphics, optional SHX symbols and improved fills.

## Verification and limits

The December 6 development run recorded 1,699 Python passes, 2 skips, and 1,190 frontend passes. Edge passed 18 text checks, 33 display checks, and 57 crop checks. Dynamic-block acceptance passed 22 DXF and 21 DWG checks. Three notes on a real DWG wrapped to two, two, and three lines. Replay and project reopening preserved the raster hash.

DWG uses a configured local converter. Text layout uses system font metrics. Dynamic parameter evaluation and external references remain future work.

[Source acceptance record](https://github.com/ETET114514/GewuZhizaoNew/blob/817523b0c16dfdea0f76f883efedaf8c69283cf2/P21_LOCAL_ACCEPTANCE.md)

![Wrapped notes and room-name selection at 390 pixels](../screenshots/p21-cad-mtext-wrap.png)

![Saved dynamic-block variants found by original name at 390 pixels](../screenshots/p21-cad-dynamic-variants.png)

![A drawing clipped to a circular layout viewport at 390 pixels](../screenshots/p21-cad-curved-viewport.png)
