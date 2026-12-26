# Product scope and boundaries

## Scope statement

MemoryEvidenceWeave explores permission-aware knowledge retrieval and temporal memory for evidence-linked facts, entities, and relations with source references, confidence, corrections, and tenant/access filtering.

This document defines capability themes and boundaries to validate. It is not an API specification, data schema, or implementation plan.

## Included capability themes to validate

### Evidence-linked retrieval

- Associate retrieved facts with their supporting source references.
- Preserve enough context to review why a fact was retrieved.
- Distinguish source evidence from a derived summary or interpretation.
- Make missing, inaccessible, malformed, or conflicting evidence visible.
- Avoid fabricating source references or unsupported facts.

### Entities and relations

- Connect facts to relevant entities and relationships.
- Preserve evidence for entity identity and relationship claims.
- Represent ambiguity and possible entity collisions explicitly.
- Avoid silently merging entities when evidence is insufficient.
- Validate which entity and relation types matter to initial consumers.

### Temporal context

- Distinguish when information was observed from when it was recorded.
- Preserve applicable time ranges where the domain requires them.
- Make stale or superseded information identifiable.
- Preserve the context of corrections and changes.
- Avoid treating the latest recorded statement as automatically authoritative.

The exact temporal semantics remain open for discovery.

### Confidence and uncertainty

- Preserve confidence context associated with evidence and derived facts.
- Distinguish a source assertion from a verified fact.
- Make uncertainty, missing evidence, and disagreement visible.
- Avoid treating a confidence value as a guarantee of truth.
- Validate how consumers interpret and review uncertainty.

### Corrections and history

- Represent corrected or superseded information.
- Preserve the relationship between an earlier statement, its correction, and supporting evidence.
- Make correction provenance reviewable.
- Avoid silently erasing history where auditability is required.
- Validate who may propose, approve, and apply corrections.

### Permission-aware retrieval

- Constrain retrieval according to requester authorization.
- Preserve tenant boundaries across facts, entities, relations, and source references.
- Avoid returning unauthorized content through derived summaries or relationship traversal.
- Treat missing authorization context as a reason to fail closed rather than broaden access.
- Make access-denied and incomplete-result behavior understandable to consumers.

These are requirements to investigate, not claims that a particular permission system or tenant-isolation control has been implemented or verified.

## Explicit exclusions and unresolved boundaries

- **Generic chatbot:** the concept is not a conversational assistant or general-purpose chatbot.
- **Agent framework:** it does not define agent planning, tool execution, orchestration, or autonomous actions.
- **Consumer identity provider:** it does not replace the consumer's identity and authentication responsibilities.
- **Consumer policy authority:** it does not define business permissions or decide who should have access.
- **Universal truth engine:** provenance and confidence do not guarantee that source material is correct.
- **Unqualified memory:** retrieved information must not be detached from temporal and permission context.
- **Technology selection:** no API, schema, package, service, runtime, provider, architecture, deployment, implementation, or release decision is selected.

## Data rights, privacy, and security requirements to validate

- Confirm rights and authorization to ingest, retain, transform, and retrieve each source type.
- Define tenant and requester boundaries for facts, entities, relations, and source references.
- Prevent unauthorized information from leaking through summaries, derived facts, or graph traversal.
- Validate retention, deletion, correction, and audit requirements.
- Minimize sensitive data and preserve purpose limitations.
- Make access decisions traceable where required.
- Handle missing, expired, malformed, or ambiguous authorization context explicitly.

These are requirements to investigate, not claims of compliance or implemented controls.

## Consumer responsibility

Consumers remain responsible for:
- Authenticating users and supplying trustworthy authorization context.
- Defining domain-specific access policies and data rights.
- Interpreting evidence in the relevant business or application context.
- Approving consequential actions based on retrieved information.
- Defining retention and deletion obligations.

## Open product boundary questions

The initial consumer profile, supported information types, temporal semantics, correction lifecycle, permission expectations, and ownership model remain unresolved. Validate these with actual consumer teams before recording product decisions.
