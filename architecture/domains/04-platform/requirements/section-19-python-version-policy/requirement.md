# Requirement — Constitution Section 19: Python Version Policy

**Requirement record ID:** PLAT-REQ-SEC19  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Normative source:** ADR-PLAT-001; Constitution §19 pending harmonization.

## 1. Responsibility
Capture the decision procedure and compatibility evidence required to maintain the Python version policy over time.

## 2. Approved product policy
ADR-PLAT-001 sets the minimum supported version to Python 3.13. Python 3.12 is not supported. Later stable minor releases are compatibility targets; each remains evaluation-only until the complete mandatory matrix passes. Pre-release versions are unsupported. Free-threaded builds remain experimental and separate.

## 3. Metadata and promotion rule
The `requires-python` declaration must start at `>=3.13` and exclude every minor release not yet validated. The upper bound advances only after the new stable minor passes clean install, dependency resolution, lint/format, strict typing, complete tests, wheel/sdist build/install, Windows integration, native-extension checks and built-artifact smoke tests. An open-ended range that claims untested future versions is prohibited.

## 4. Normative source alignment
The current Constitution §19 describes an older 3.12-based support proposal and a separate evaluation range. ADR-PLAT-001 records the product decision, but the authoritative Constitution must be harmonized in its owning documentation scope before release approval. Do not present the old 3.12 range as the current product target.

## 5. Owner and consumers
Owner: 04-platform. Consumers: 02-configuration, CI, release engineering, dependency governance and all package owners.

## 6. Evidence requirements
For each supported tuple: clean install, dependency resolution, lint/type/tests, wheel and sdist build/install, platform integration, smoke tests, native-extension checks and recorded artifact provenance.

## 7. Error states
A missing or failing matrix cell prevents support promotion. Dependency incompatibility cannot be hidden by skipping tests, broad ignores or widening version metadata.

## 8. Security and concurrency
Build inputs and dependencies require provenance review. Free-threaded builds remain experimental until the entire dependency graph is tested under the exact interpreter build.

## 9. Traceability
ADR-PLAT-001; Constitution §§4, 5, 8–10, 19, 22–24, 26–30 and 40. Supporting CAPs: CAP-QUAL-001, CAP-VAL-001 and CAP-OPS-001.

## 10. Acceptance
PASS requires authoritative Constitution alignment, synchronized metadata and CI, plus successful full matrix evidence. Until then: OPEN / NOT PROVEN; release BLOCKED.

**Benchmark rubric:** CPython, uv, Ruff and pytest are relevant references for interpreter, environment, tooling and test-matrix practices; no ranking claim.
