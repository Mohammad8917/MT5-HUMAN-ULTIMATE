# Frame Deduplication Policy

**Specification ID:** OBS-CAP-003  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define how visually identical or near-identical frames are classified for storage/processing efficiency without losing evidence freshness or meaningful transitions.

## Non-responsibilities
Does not decide whether an observation is semantically redundant, delete durable evidence, or alter capture timing.

## Owner / consumers
Owner: 06-observation. Consumers: observation stream, image processing, 15-persistence through evidence contracts.

## Allowed / forbidden dependencies
Allowed: immutable frame bytes/hash, capture sequence/time and explicit comparison algorithm. Forbidden: content-only equality treated as same observation event; unbounded image retention; lossy similarity threshold without validation; skipping state transitions solely due to near-match.

## Inputs / outputs
Inputs: frame identity, bytes/hash, capture timestamp, target/chart generation, comparison algorithm/version and threshold policy. Outputs: NEW_CONTENT, EXACT_DUPLICATE, NEAR_DUPLICATE or UNKNOWN with comparison evidence.

## Contract
Exact byte/hash equality and perceptual similarity are distinct. Every capture retains its own timestamp and source identity even when processing is coalesced. A repeated frame may be skipped for expensive downstream work only if the freshness/event policy permits; it must not erase the fact that a new capture occurred. Any meaningful UI transition must be preserved.

## Errors / uncertainty
Missing bytes/hash, changed dimensions/format, different target generation, comparison failure or uncertain threshold yields UNKNOWN and prevents deduplication.

## Security / privacy
Hashing must not expose raw frame content. Similarity processing is bounded against decompression/resource bombs. Sensitive images follow retention policy.

## State / concurrency
Comparison state is partitioned by target/chart generation and algorithm version. Concurrent frames preserve sequence ordering; no cross-target deduplication.

## Lifecycle
Previous-frame cache is bounded by count/bytes/time and cleared on target or generation change. No unbounded history.

## Traceability
Constitution §§6–10, 8, 22–24, 27–30, 40–41. CAP-OBS-002 primary; CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.

## Tests
Exact duplicates with different timestamps; near duplicates; small meaningful label change; cursor/blink noise; resize/DPI/format change; target switch; algorithm version change; cache eviction; memory bound; missing hash; no false suppression of real transitions.

## Acceptance
Requires representative MT5 image corpus, false-dedup/retention metrics and bounded-memory evidence. Numeric thresholds remain OPEN pending measurement. NOT PROVEN.

## Benchmark rubric
Compare image similarity and buffer handling with Pillow; tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
