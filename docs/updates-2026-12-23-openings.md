# 2026-12-23 · Door and window recognition

**English** | [中文](updates-2026-12-23-openings.zh-CN.md)

[Home](../README.md) · [Screenshots](../screenshots/README.md)

[Source PR #11](https://github.com/ETET114514/GewuZhizaoNew/pull/11) is awaiting review. [Branch commit `4b49027569375f3a29a8224d68ab94ed8ddf4924`](https://github.com/ETET114514/GewuZhizaoNew/commit/4b49027569375f3a29a8224d68ab94ed8ddf4924) · Source access required.

Check a suspected window, sliding door or balcony edge directly from the room list. The plan stays unchanged while you inspect the opening.

![Review panel with three balcony edges, two sliding door widths and a swing direction check](../screenshots/gw-opening-review.png)

After automatic partitioning, select a sliding door in the room panel. Check the active panel and track. Calibrate against a known length before editing the width. In the gap finder, scan for unclosed rooms and compare trial outlines before adding a room.

## How openings affect rooms

The recognizer follows offset sliding tracks and preserves short wall sections beside openings. Review prompts flag possible equipment frames, unsupported windows and ambiguous balcony edges. The moving panel and clear width still need confirmation.

The opening cut follows the observed frame or swing. Room partitioning keeps the full connection to supporting walls. A scan checks which doors touch each trial outline and warns when it encloses both sides of a door.

## Verification and limits

Seven development drawings contain 70 selected openings. We checked each at 16 sizes from 50% to 125%. Each check requires the expected class and orientation, with the axis and both ends within 10 original-image pixels. Sliding doors must also match the first panel’s track. The result rose from 998 to 1,120 passes out of 1,120 checks. The largest final deviation was 8.89 pixels.

Several drawings share a layout. Repeated checks on those drawings cannot establish accuracy on unfamiliar plans or confirm measured widths. Two originals still need manual review to close rooms. A balcony rail can look like glazing.

The source branch passed 253 targeted Python tests and 115 Node tests. One Python test requires a private saved plan and was skipped. Edge covered opening review, trial boundaries, undo, redo, save and reopen, including a 390 px viewport for gap inspection.
