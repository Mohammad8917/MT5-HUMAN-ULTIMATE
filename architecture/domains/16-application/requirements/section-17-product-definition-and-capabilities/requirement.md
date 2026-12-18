# Requirement Decomposition — Section 17: Product Definition and Capability Criteria

- **Requirement ID:** APP-REQ-017
- **Normative source:** docs/ENGINEERING_CONSTITUTION_2026.md, Section 17
- **Owner:** Application domain for use-case coordination; each capability domain owns its behavior
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Product intent
The product is a visual MT5 assistant: observe the actual terminal, derive chart state only from visible evidence with confidence/provenance, use approved visual tools through the UI where separately authorized, verify outcomes with fresh observation, and preserve final human authority.

## Capability requirements
The Constitution Section 17 defines CAP-01 through CAP-14:
- CAP-01 terminal/window identity: process, executable, PID/HWND and state; reject lookalikes.
- CAP-02 stable capture: valid image, dimensions, color, timestamp and source identity.
- CAP-03 stoppable continuous observation with rate, memory and shutdown bounds.
- CAP-04 duplicate-frame detection without suppressing real changes.
- CAP-05 chart-state extraction with confidence and evidence source.
- CAP-06 chart-coordinate mapping accounting for DPI/scaling/zoom/scroll and invalidation.
- CAP-07 UI navigation for symbol/timeframe/zoom/scroll with postcondition verification.
- CAP-08 visual drawing-tool lifecycle, catalog and real-build testing.
- CAP-09 annotation style/color policy by timeframe and controlled invalidation.
- CAP-10 evidence-grounded descriptive analysis only.
- CAP-11 linked screenshot/observation/report/hash/time/action evidence.
- CAP-12 prove order submission impossible.
- CAP-13 explicit human approval and stop/cancel behavior.
- CAP-14 lifecycle/recovery for minimize, focus loss, crash, timeout, disconnect and shutdown.

These identifiers are Constitution Section 17 labels; they MUST NOT be conflated with the separate PH-01 capability IDs in the acceptance matrix.

## Non-negotiable exclusions
No automated order execution, trading/financial recommendation, MT5 Python API, MQL5 bridge, hidden data source, fabricated UI success, or full-market certainty from incomplete screenshot/OCR.

## Application responsibility
Coordinate the use cases and end-to-end workflows; do not implement capture, OCR, chart algorithms, drawing semantics, safety policy or persistence adapters.

## Acceptance criteria
Each capability maps bidirectionally to owner file, contract, tests and evidence. Runtime-dependent capabilities require actual Windows/MT5 target evidence. Mocks prove only the layer they exercise. Failures/unknowns and abstentions are observable. No capability is accepted by file existence or count.

## Traceability
- **Normative:** Constitution Section 17; Sections 24, 35 and 41 for lifecycle, prohibitions and Level 4.
- **CAPs:** Constitution CAP-01..CAP-14; related PH matrix capabilities are mapped in CAPABILITY_ACCEPTANCE_MATRIX_PH01.md.
- **Contracts:** CT-WIN-001..003, CT-VIS-001/002, CT-CHART-001/002, CT-DATA-001, CT-INT-001..003 and CT-DRAW-001 as relevant.
- **Related files:** use_cases/observe_terminal_use_case.md, use_cases/analyze_chart_use_case.md, workflows/observation_workflow.md and workflows/level_four_analysis_workflow.md.

**Disposition:** Requirement specification only; implementation and acceptance NOT PROVEN.