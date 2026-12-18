# 2026-12-18 · Room boundaries and furniture clearance

**English** | [中文](updates-2026-12-18-rooms-and-fit.zh-CN.md)

[Home](../README.md) · [Screenshots](../screenshots/README.md)

Both changes have been merged into `main` in the source repository. Source links require repository access.

- [Room recognition · PR #9](https://github.com/ETET114514/GewuZhizaoNew/pull/9) · [Merge commit `167b166f2b433137694f757b222fe6b67e22fff5`](https://github.com/ETET114514/GewuZhizaoNew/commit/167b166f2b433137694f757b222fe6b67e22fff5)
- [Furniture and measurements · PR #10](https://github.com/ETET114514/GewuZhizaoNew/pull/10) · [Merge commit `068d9d39c302b03a64834dcba2aaf41d989314a4`](https://github.com/ETET114514/GewuZhizaoNew/commit/068d9d39c302b03a64834dcba2aaf41d989314a4)

## Which opening connects the bedroom to the outside?

The red line crosses the living room and reaches the exterior wall. The orange circle marks one gap along the way.

![Red path from the bedroom through the living room to an exterior gap](../screenshots/gw-rooms-check.png)

A different trial closes the bedroom entrance. Only the bedroom turns green. Check whether the opening is intentional before confirming. Adding the room keeps the original walls and windows intact.

![Trial closure at the bedroom entrance isolates the green area](../screenshots/gw-rooms-preview.png)

## Can the sofa get through the door?

Select the bedroom after automatic partitioning. Trace the path to the outside, then compare a trial closure at the bedroom entrance. In the furniture schedule, compare the sofa with its package. A measured width of 860 mm with 20 mm reserved leaves 840 mm. The 860 mm package exceeds that by 20 mm.

![The package clears the drawing but falls 20 mm short at the measured doorway](../screenshots/gw-route-measured.png)

Switching to a sofa 880 mm deep raises the shortfall to 40 mm. The route check separates model collisions from measured clearance.

![The second sofa is 40 mm over the available width on a 390 px screen](../screenshots/gw-fit-mobile.png)

## Scope and verification

On orthogonal plans, trace a path outside or between two points, compare temporary closures and confirm one newly enclosed room. For furniture, link up to six measured clearances per candidate, preview a rectangular envelope and check a route. Automatic routing keeps the heading fixed. Lifting, tilting and stairs are outside the model.

The browser previews closures on a grid. On confirmation the server recomputes the selected polygon and checks overlap before adding it to project history. Measurements and product candidates persist with the project. Workers check placement and travel in temporary previews.

In a separate development check, reference plan 07 yielded five regions, four doors and seven windows at all 16 scales from 50% to 125%. The lowest room intersection over union against the original-size automatic result was 97.53%. This measures consistency on one drawing. Plans 02 and 03 still produced no automatic rooms at original size.

On December 18, the room branch passed 173 Python tests and 45 frontend tests. One Python case required a local saved plan and was skipped. The furniture branch passed 52 Python tests and all 1,207 frontend tests. Both branches passed desktop and 390 px Edge checks. Neither ran the full Python suite.

The four Edge screenshots use a synthetic floor plan and a generated furniture test project. Dimensions and product names are examples. The reference drawings used to evaluate recognition remain outside this public update.
