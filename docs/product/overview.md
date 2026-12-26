# Product overview

## Summary

MemoryEvidenceWeave is an exploratory capability concept for permission-aware knowledge retrieval and temporal memory. It focuses on retrieving evidence-linked facts, entities, and relations with source references, confidence, corrections, and tenant/access filtering.

The concept addresses a recurring problem in knowledge-intensive applications: a stored statement may become detached from its source, timing, uncertainty, correction history, or authorization context.

## Problem context

Persistent application knowledge is not simply a set of text fragments. Information may change over time, be corrected, conflict with other evidence, or be visible only to a subset of users or tenants.

Without clear evidence and temporal context, an application may:
- Repeat stale information as though it were current.
- Present an unsupported statement as established fact.
- Lose the distinction between an observation and a later correction.
- Fail to explain which source supports a retrieved fact.
- Expose information outside the requester's authorization or tenant boundary.

## Product concept

The concept is to explore reusable knowledge and temporal-memory capabilities that preserve evidence links, entities and relations, temporal context, confidence, corrections, and permission-aware retrieval.

The focus is shared memory/retrieval capability. It is not a generic chatbot or a complete agent framework. Consumer applications remain responsible for their domain policies, user experience, identity, authorization decisions, and consequential actions.

## Potential consumers

The following are hypotheses, not validated adoption commitments:

- Application teams that need durable, evidence-linked retrieval.
- Products that maintain facts and relationships over time.
- Knowledge-intensive workflows requiring source traceability.
- Multi-tenant applications with explicit data-access boundaries.
- Teams that need to review corrections and conflicting evidence.

The initial consumer profile, primary workflow, owner, and supported domain remain unresolved.

## Capability areas to explore

- **Evidence-linked facts:** retrieve facts with references to source material and relevant context.
- **Entities and relations:** connect information to entities and relationships while retaining evidence provenance.
- **Temporal context:** distinguish when information was observed, recorded, corrected, or applicable.
- **Confidence and uncertainty:** preserve confidence context and avoid overstating weak or conflicting evidence.
- **Corrections:** represent corrected or superseded information while retaining the history needed for review.
- **Permission-aware retrieval:** constrain retrieval according to requester authorization and tenant boundaries.
- **Traceable explanations:** make the sources and relevant temporal context behind retrieved information reviewable.

These are conceptual capability areas. They do not specify a data model, temporal algorithm, permission engine, API, package, service, or implementation.

## Expected value hypotheses

Potential value to validate includes better traceability, clearer handling of changing information, reviewable corrections, and safer retrieval in multi-tenant applications. No retrieval accuracy, factual correctness, temporal correctness, tenant isolation, or downstream business outcome has been measured or established.

## Consumer authority and responsibility

A memory/retrieval capability does not decide the truth of every source or define the consumer's business policy. Consumers remain responsible for identity, authorization, data rights, domain-specific interpretation, and consequential actions. Conflicting or incomplete evidence should remain visible.

See [Product scope and boundaries](scope.md).
