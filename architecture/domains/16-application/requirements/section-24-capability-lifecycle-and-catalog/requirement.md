# Requirement Decomposition — Section 24: Execution Lifecycle and Capability Catalog

- **Requirement ID:** APP-REQ-024
- **Normative source:** docs/ENGINEERING_CONSTITUTION_2026.md, Section 24
- **Owner:** Application for workflow sequencing; individual domains own capability contracts and behavior
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Requirement intent
The application must coordinate a complete, fail-closed observation-to-analysis-to-authorized-visual-action lifecycle and maintain explicit capability availability and evidence.

## Mandatory end-to-end sequence
Validate configuration/dependencies; locate and verify target process/window; acquire focus only under policy; capture; validate integrity/freshness/quality; deduplicate within bounded buffer; OCR/perceive; resolve chart identity/region/viewport; attach confidence/provenance; form descriptive state and bounded UI-only plan; enforce allowlist/deny policy/authorization; obtain explicit human approval where required; execute one bounded UI action; capture fresh frame; verify postcondition; persist evidence/decision/outcome; continue monitoring or stop safely.

Failure at any stage stops dependent work. Changes in symbol, timeframe, zoom, scroll, focus, window size or DPI invalidate dependent geometry/evidence/approval.

## Capability catalog
Constitution Section 24.2 defines CAP-01..CAP-32 covering terminal/window identity, capture, continuous monitoring, image/OCR quality, chart identity/region/coordinates, UI navigation, drawing tools/lifecycle/style, descriptive analysis/confidence, authorization/safety, persistence/retrieval, lifecycle/recovery, interface, observability, portability, performance and backup/restore. These are Constitution catalog labels and are distinct from PH matrix IDs.

## Interaction boundary
Allowlisted UI operations are bounded visual navigation and separately approved drawing/indicator actions. Order actions and aliases are forbidden. Unknown commands are denied. Every permitted state-changing action has fresh post-action verification. Approval binds to exact action, target, parameters, evidence and time.

## Application responsibility
Sequence contracts, enforce workflow preconditions, preserve operation/evidence lineage and expose explicit outcomes. Domain algorithms, adapters and policies remain with their owners.

## Acceptance criteria
Every capability has owner, contract, test and evidence mapping; availability and acceptance verdict are separate; unknown prerequisites block dependent steps; lifecycle/recovery and privacy gates are proven; no order path is reachable.

## Traceability
- **Normative:** Constitution Section 24.1–24.4; Sections 17, 25 and 35.
- **CAPs:** Constitution CAP-01..CAP-32; PH matrix crosswalks to CAP-OBS-001/002, CAP-INT-001/002, CAP-DATA-001, CAP-OPS-001 and relevant drawing/chart/intelligence CAPs.
- **Contracts:** CT-WIN-001..003, CT-DATA-001, CT-INT-001..003, CT-DRAW-001, CT-TOOLS-001..003 and CT-ENG-001.
- **Related files:** orchestration/application_orchestration_boundary.md; workflows/observation_workflow.md; workflows/human_approval_workflow.md; lifecycle/capability_lifecycle_states.md.

**Disposition:** Requirement specification only; implementation and acceptance NOT PROVEN.