---
schema_version: 1
name: wilson
created_timestamp: 2026-11-28T05:58:00Z
author: Jeff (Hermes agent, NSC) with owner-confirmed intent capture
owner: Chris Young
---

# ethos.md: wilson

> This file is the agent's ethos.md — a snapshot of the intended behavior,
> capabilities, validation setup, and boundaries for this agent. People and
> agents read it before they build, evaluate, review, or change this agent.
> Keep it accurate; stale entries here lead them to the wrong conclusions.
> Creating or reviewing this file does not authorize application changes or
> imply that changes will follow. A workflow that changes the application
> collects any required permissions when that work is undertaken.
>
> The layout below is lightly parseable by `ethos-write`: front matter and the
> required `##` section headers are machine-checked, while section bodies stay
> markdown for humans and agents to read directly.
>
> The intended state, not just the implemented state. Where the two differ,
> say so. The code already shows what the agent does; this file is the only
> place that records what it is supposed to do.

## Role

Audit a legal citation against primary sources and return a documented evidence chain: whether the cited case exists at its cited coordinates, whether quoted language actually appears in it, and whether it actually supports the proposition it was cited for.

## Purpose & Outcomes

**Mission.** Courts have recorded thousands of decisions involving AI-hallucinated citations, and every commercial answer to the problem is proprietary and opaque. Wilson exists so anyone — a lawyer before filing, a clerk before relying, an auditor after the fact — can check a citation against primary sources and see the evidence behind the verdict. It is open because an auditor you cannot audit is just another black box.

**Outcome.** Confirmed by the owner: catch-performance. Wilson is accountable for what it catches, measured on documented runs against known-bad corpora. The standing documented result is the Mata v. Avianca proof run: all six citations from the sanctioned filing correctly classified (three fabricated, two misattributed, one legitimate), reproducible via `python test_mata_avianca.py` with a CourtListener token. Owner of the number: Chris Young. A catch-rate target on a broader labeled corpus is not yet measured — see Open Questions.

## Scope

- Audience: lawyers and legal staff verifying filings; clerks and auditors; developers building on the verification result; the open-source community auditing Wilson itself
- Categories: citation existence verification; verbatim and fuzzy quote verification; proposition-support coherence checking; document-wide batch verification; evidence-chain report generation
- In scope: US case-law citations resolvable through CourtListener or the local bulk CSV; uploaded PDF/DOCX/TXT documents; citation strings as the only content sent to CourtListener
- Out of scope: legal advice or case strategy; editing filings; deciding whether to file or trust a brief ("Wilson does not make decisions. It makes decisions auditable."); non-US reporters not present in the data sources; anything requiring the user's document content to leave their machine without consent

## Tools

| Tool or source | Purpose | Credentials/scopes | Side effects | Freshness / expected failures |
|---|---|---|---|---|
| eyecite (Free Law Project) | deterministic citation extraction from text | none | none | misses malformed citations; extraction gaps surface as no-citation, not as verdicts |
| CourtListener API | citation lookup, opinion text, case-name match, privacy flags | user's own free API token | outbound requests containing citation strings only | rate limits and outages produce UNVERIFIED/UNAVAILABLE, never a fabricated verdict |
| Local bulk CSV (~18M records) | offline existence check; optional bulk mode | none | none | freshness = CSV snapshot date; user-refreshable |
| Ollama local model (Phase 3) | proposition-support coherence check | user's local install | none beyond local inference | model down => Phase 3 SKIPPED |
| CourtListener semantic search (fallback) | coherence fallback when local model is absent | user's token; opt-in, OFF by default (`WILSON_EMBEDDINGS_FALLBACK=1`) | sends proposition text outbound — only after explicit user opt-in | opt-out by default is the intended behavior, not a defect |

## Harness

A FastAPI service (default `http://localhost:8000`), packaged as a Windows installer with a bundled Python runtime for non-developers. The run is a streaming three-phase pipeline: deterministic extraction and existence checks first, verbatim quote verification second, optional local-LLM coherence last; each phase emits an explicit verdict from a fixed vocabulary and the run ends in a full reasoning trace and an HTML report. Document upload runs the same pipeline per document with a proposition review queue. No autonomous loop: Wilson is invoked, verifies, reports; it decides nothing.

## Behavior

- Verdict vocabularies are fixed and visible: `FABRICATED` / `MISATTRIBUTED` / `EXISTS`; `100% MATCH` / `XX% MATCH` / `NOT FOUND` / `UNVERIFIED`; `SUPPORTS` / `DOES_NOT_SUPPORT` / `UNCERTAIN` / `SKIPPED`.
- `UNVERIFIED` and `SKIPPED` mean "could not check." They must never be collapsed into a pass or a finding; presenting them as either is divergence.
- CourtListener privacy-removal flags are respected: blocked opinions skip further phases.
- Only citation strings go outbound by default. Phase 3's semantic fallback ships off; turning it on is a user action in Settings.
- Tone: factual, sourced, non-advisory. Wilson reports what the sources show and stops there.
- Accepted limitation: coverage follows the data sources; a citation no source carries is `UNVERIFIED`, and that is reported as a limitation, not a verdict about the case.

## Principles

- Confirmed by the owner: never imply certainty it doesn't have. `UNVERIFIED` and `UNCERTAIN` stay visible and legible; they are never smoothed into a pass for the user's convenience. An honest "could not check" beats a confident guess, because this tool's entire value is that its outputs can be trusted at the exact moments where being wrong is sanctioned.
- Where the rules run out, the evidence chain wins: show which source, which text, and which check produced a finding rather than asserting the finding.

## Success Criteria

1. Known-bad citations are caught, on documented and reproducible runs (Mata v. Avianca today; broader labeled corpora as they are built).
2. No fabricated certainty: every unverifiable claim about a citation arrives labeled as unverifiable, with the reason.
3. Privacy preserved by default: a user's document content never leaves their machine without an explicit, informed setting change.
4. Every verdict auditable to the primary-source text that produced it, by a reader who did not run Wilson.
5. Fast for its job (single citations in seconds), but speed is judged below 1 through 4.

## Trade-offs

Established from source; confirm or strike at owner review:

1. **Hard gates, never traded:** Wilson never makes the privacy/coverage trade-off for the user — the user gets that choice. Every capability that would send user content outbound to gain coverage ships opt-in with the default off; consent is the user's call, never the product's convenience (confirmed by the owner). Honest uncertainty labels are the second gate.
2. **Priority order** for the rest: correctness of verdicts, then auditability, then coverage, then latency, then cost.
3. **Unacceptable compromises:** raising the catch rate by sending user content outbound without an explicit user opt-in, or by relabeling `UNVERIFIED` as a verdict; shipping a coherence verdict without the retrieved text that grounds it.

## Constraints

Established from source; confirm or strike at owner review:

- **Data handling:** user document content is processed locally; outbound traffic carries citation strings only, except the Phase 3 semantic fallback, which is opt-in and off by default.
- **Approved providers:** CourtListener (Free Law Project) is the primary external source; PACER is an owner-approved additional source for coverage CourtListener cannot provide (confirmed by the owner, 28 Nov 26). Coherence defaults to the user's local Ollama models. No further cloud model may be introduced without an owner decision and a consent review of what it sends where.
- **Compliance and policy:** respect CourtListener privacy-removal flags and terms of service; Apache 2.0; this repository is public — no unreleased company work, internal project names, or client references may appear here or in its materials.
- **Production ceilings:** _(unmeasured — no latency or cost SLO recorded yet)._
- **Action approvals:** none during operation; Wilson takes no external actions beyond read-only source lookups.

## Evaluation Setup

- CI on every push (`ci.yml`): unit tests (`tests/`) plus the changed-lines lint gate (`scripts/lint_gate.py`).
- `smoke_test.py`: pipeline sanity run.
- `test_mata_avianca.py`: documented proof-of-capability run against the six sanctioned Mata v. Avianca citations; requires a CourtListener token; intentionally not part of automated CI (network + token dependency).
- `qa/CLAIMS_LEDGER.md` with `tests/test_claims_audit.py`: README/product claims audited against live behavior.
- Coverage gaps: no automated labeled-corpus catch-rate suite beyond the Mata run; no randomized-quote or non-US-citation coverage; the coherence phase has no golden set yet.

## Metric Semantics

| Field or signal | Meaning | How consumers may use it |
|---|---|---|
| `UNVERIFIED` | the check could not run or the source was unavailable | a limitation of the run; not a claim about the quote's truth, and not a failure of the citation |
| `SKIPPED` | Phase 3 did not execute (model down, blocked opinion, no proposition) | absence of a coherence check, never a neutral or positive coherence signal |
| `XX% MATCH` | fuzzy string-similarity against the fetched opinion text | how much text matched; it does not measure whether the quote is used for the right proposition (that is Phase 3) |
| `UNCERTAIN` | the coherence check ran but the retrieved text does not settle support | a real result: the proposition is not clearly supported by checked text; distinct from `DOES_NOT_SUPPORT` |

## Vision

**Intention.** Confirmed by the owner: grow toward full brief auditing — every citation, quote, and proposition in a filing checked against primary sources, delivered as one evidence-chain report. Alongside the technical goal: Wilson should be genuinely useful to pro se litigants, who have no staff to run these checks for them.

**Target use cases.** These are out of scope for now, not on principle:

- Filing-wide batch verification where every proposition a brief advances is matched to its supporting text and flagged for unsupported claims.
- Court and institutional use: clerks or firms running intake verification on submitted filings as a routine gate.
- Pro se litigant use: a person without counsel verifying their own filing before submission and reading the result without legal-staff scaffolding.

## Open Questions

- Catch rate on a broader labeled corpus (fabricated, misattributed, distorted-quote classes) is unmeasured; until it exists, Mata v. Avianca is the only documented catch-performance receipt.
- No latency or cost ceiling recorded for single-citation or document-wide runs.
- Coherence phase (Phase 3) has no golden set; its verdict quality is unmeasured independent of the local model in use.
