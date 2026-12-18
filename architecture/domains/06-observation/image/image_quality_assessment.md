# Image Quality Assessment

**Specification ID:** OBS-IMAGE-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Assess whether a valid captured frame is visually suitable for a specified observation task, and report limitations/uncertainty.

## Non-responsibilities
Does not infer market structure, decide trading meaning, repair missing content, or turn a low-quality image into a valid observation by forced OCR.

## Owner / consumers
Owner: 06-observation. Consumers: OCR/perception, 08-chart and 16-application through typed quality reports.

## Dependencies
Allowed: validated frame, versioned quality metrics and approved image processing primitives. Forbidden: external image data; hidden market data; unvalidated model inference; global mutable OCR/image settings.

## Inputs / outputs
Inputs: frame ID, image dimensions/format, task type, quality policy version and resource budget. Outputs: quality dimensions and verdict suitable/limited/unsuitable/unknown.

## Contract
Quality is task-specific and multi-dimensional: resolution, sharpness, contrast, clipping, occlusion, chart-region visibility, text legibility, compression artifacts and display scaling. Preserve component scores and evidence; do not collapse into an uncalibrated probability. A global score cannot override a critical failure in the required region.

## Errors / uncertainty
Metric failure, unsupported format, ambiguous crop, missing chart region or out-of-distribution appearance yields UNKNOWN/UNSUITABLE. No fabricated score.

## Security / privacy
Bound CPU/memory and reject pathological images. Do not retain raw pixels in diagnostics. Respect screenshot privacy and retention policy.

## State / concurrency
Quality report is immutable and bound to frame hash, algorithm/version and task. Processing config is per instance.

## Lifecycle
Quality analysis is bounded and repeatable; cache keys include exact frame hash, policy version and task type.

## Traceability
Constitution §§6–10, 17, 22–24, 27–30, 40–41. CAP-VIS-001 and CAP-OBS-002; CAP-QUAL-001/CAP-VAL-001 for quality evidence.

## Tests
Blur; low contrast; clipping; occlusion; theme variations; DPI/scale; compression; partial chart; multi-chart; empty frame; adversarial image size; task-specific thresholds; deterministic repeatability; abstention.

## Acceptance
Requires approved annotation rubric, representative MT5 corpus, independent validation and no invented numeric thresholds. NOT PROVEN.

## Benchmark rubric
Compare image-quality processing with Pillow; validation methodology with pytest and confidence provenance with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
