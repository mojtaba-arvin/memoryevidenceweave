# MemoryEvidenceWeave project positioning

## One-sentence description

MemoryEvidenceWeave is an exploratory capability concept for permission-aware knowledge retrieval and temporal memory, retrieving evidence-linked facts, entities, and relations with source references, confidence, corrections, and tenant/access filtering.

## Problem context

Applications that use persistent knowledge need to retrieve information across time while preserving where it came from and whether the current requester is authorized to access it. A simple text memory can lose the source, timing, uncertainty, correction history, or permission context behind a statement.

This creates risks such as stale information being treated as current, unsupported statements being repeated as facts, corrections being lost, or information crossing tenant and access boundaries.

## Product concept

The concept is to explore reusable knowledge and temporal-memory capabilities that preserve evidence links, entities and relations, temporal context, confidence, corrections, and permission-aware retrieval.

The intended consumer workflows, supported information types, temporal semantics, correction lifecycle, and authorization expectations remain open. The product is not a generic chatbot or an autonomous agent framework.

See the [product overview](product/overview.md), [scope and boundaries](product/scope.md), and [discovery questions](product/discovery-questions.md).

## Potential users and consumers

The following are hypotheses, not validated adoption commitments:

- Application teams that need durable, evidence-linked retrieval.
- Products that maintain facts and relationships over time.
- Knowledge-intensive workflows requiring source traceability.
- Multi-tenant applications with explicit data-access boundaries.
- Teams that need to review corrections and conflicting evidence.

The initial consumer profile, primary workflow, owner, and supported domain remain unresolved.

## Positioning boundaries

- Focuses on evidence-linked facts, entities, and relations.
- Preserves temporal context, confidence, and correction history.
- Makes source provenance available for review.
- Constrains retrieval by tenant and access permissions.
- Not a generic chatbot or complete agent framework.
- Not a substitute for consumer identity, authorization, or data-governance policies.
- No retrieval accuracy, factual correctness, temporal correctness, or tenant isolation claim is established.
- No API, schema, package, service, runtime, provider, architecture, deployment, implementation, or release decision is implied.

## Adjacent market

The initial competitive landscape includes Mem0, Zep, and Letta. These products address AI memory, context, and stateful-agent capabilities from different angles. The comparison is directional and should be validated against current first-party documentation and real consumer requirements.

## GitHub repository metadata

The repository description identifies permission-aware knowledge and temporal-memory primitives for retrieving evidence-linked facts, entities, and relations with source references, confidence, corrections, and tenant/access filtering.

Suggested topics:
- `knowledge-memory`
- `evidence-retrieval`
- `temporal-data`
- `entity-relations`
- `provenance`
- `permission-aware`
- `retrieval-infrastructure`

The name remains provisional and has not been legally cleared.
