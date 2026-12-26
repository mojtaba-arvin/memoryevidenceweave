# Product discovery questions

These questions identify evidence needed to validate MemoryEvidenceWeave. They are intentionally open and do not prescribe an API, schema, package, service, permission engine, architecture, or implementation.

## Consumer profile and workflow

1. Which application teams have a recurring need for durable, evidence-linked retrieval?
2. What is the first concrete workflow where source provenance and temporal context materially improve the result?
3. Who owns the information and who is responsible for maintaining its quality?
4. Which source types and information domains are in scope initially?
5. What existing memory, search, knowledge, or agent-context products are already used?

## Evidence provenance

6. What constitutes an acceptable source reference for each target workflow?
7. How should source excerpts, metadata, timestamps, and access constraints be represented to reviewers?
8. How should the system distinguish a source assertion from a derived fact or summary?
9. How are conflicting sources reconciled or presented?
10. What evidence is required before an entity or relationship can be treated as reliable?

## Temporal semantics

11. Which time concepts matter: observation time, record time, effective time, or validity interval?
12. How should stale information be identified?
13. How should a correction affect previously retrieved facts?
14. When should superseded information remain available for historical review?
15. How should late-arriving or out-of-order source events be handled?

## Confidence and corrections

16. What does confidence mean for each intended consumer workflow?
17. Which sources or review steps can increase or decrease confidence?
18. How should missing, ambiguous, or contradictory evidence be communicated?
19. Who may propose, approve, or apply a correction?
20. What audit history is required for corrections and retractions?

## Permissions, tenants, and data rights

21. Who authenticates the requester and supplies authorization context?
22. How are tenant and account boundaries defined by each consumer?
23. Which source types contain sensitive or restricted information?
24. How can unauthorized evidence be prevented from leaking through summaries, derived facts, or relationship traversal?
25. What should happen when authorization context is missing, expired, or ambiguous?
26. What retention, deletion, correction, and audit obligations apply?
27. What evidence demonstrates that each source may lawfully and contractually be processed for the intended purpose?

## Validation and adoption

28. Which representative datasets can be used with appropriate authorization?
29. What baseline should be used to evaluate retrieval relevance and source traceability?
30. How should temporal correctness and correction behavior be evaluated separately?
31. How should tenant isolation and access-denied behavior be tested?
32. What evidence would demonstrate a useful capability beyond existing memory and agent-context products?
33. Which actual consumers and maintainers are willing to validate a shared contract?

## Evidence needed before stronger claims

Before documenting measured outcomes or product differentiation, obtain:
- Direct interviews and observed consumer workflows.
- Authorized representative source material with clear rights and provenance.
- Explicit temporal and correction semantics for the chosen workflow.
- Repeatable evaluation for retrieval relevance, evidence traceability, and temporal behavior.
- Security and privacy evidence for tenant isolation and derived-information access control.

Until then, retrieval quality, factual accuracy, temporal correctness, tenant isolation, and downstream business outcomes remain unvalidated.
