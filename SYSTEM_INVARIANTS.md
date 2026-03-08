SYSTEM_INVARIANTS.md 
NON-NEGOTIABLE ARCHITECTURAL INVARIANTS
0. PURPOSE & AUTHORITY

This document defines the absolute architectural invariants of the system.

These invariants:

Apply to all services, modules, agents, jobs, APIs, and integrations.

Override any conflicting implementation detail.

Are mandatory for both human and AI-generated implementations.

If implementation conflicts with this document:

THIS DOCUMENT PREVAILS.

1. SYSTEM DEFINITIONS

Tenant
A company representing a strict business isolation boundary.

Aggregate
A transactional consistency boundary responsible for enforcing domain rules.

Event
An immutable record describing something that happened.

Financial Event
An immutable ledger entry representing a monetary change.

Derived State
Any state computed from events or validated state transitions.

Projection
A read model derived from event history for query optimization.

2. MULTI-TENANCY INVARIANTS
2.1 Tenant Isolation

Every tenant-owned domain table MUST contain company_id.

All queries MUST be filtered by company_id.

Cross-tenant data access is strictly forbidden.

No shared mutable state between tenants.

Caches MUST be tenant-aware.

2.2 Database Enforcement

company_id MUST be indexed.

Composite indexes MUST include company_id when applicable.

Foreign keys MUST NOT allow cross-tenant references.

No domain entity may exist without tenant ownership unless explicitly system-level.

Background jobs MUST enforce tenant context.

2.3 Tenant Query Enforcement

Tenant filtering MUST be enforced at the database or query layer.

Queries lacking tenant scope are invalid and forbidden.

3. AGGREGATE BOUNDARY INVARIANTS

Aggregates MUST NOT directly mutate other aggregates.

Cross-aggregate coordination MUST occur only via:

Domain events

Process Manager / Saga orchestration

All mutations MUST occur via domain commands.

Aggregate validation MUST NOT be bypassed.

A command MUST mutate only one aggregate per transaction.

4. EVENT INTEGRITY INVARIANTS
4.1 Event Immutability

Domain events are append-only.

Forbidden operations:

UPDATE

DELETE

Corrections MUST use compensating events.

Event schema versioning MUST be supported.

4.2 Global Event Identity

Every event MUST contain:

event_id (UUID)

Rules:

event_id MUST be globally unique.

Duplicate event insertion MUST be rejected by the database.

4.3 Event Ordering & Concurrency

Events MUST maintain strict ordering per aggregate.

Each event MUST contain:

aggregate_id
aggregate_version

Database constraint:

UNIQUE (aggregate_id, aggregate_version)

Optimistic concurrency control MUST prevent race conditions.

Out-of-order mutation is forbidden.

4.4 Event Replay Determinism

Event replay MUST produce deterministic results.

State reconstruction MUST NOT depend on external services.

Replay MUST NOT trigger external side effects.

5. PROJECTION INVARIANTS

Projections are read models only.

Rules:

Projections MUST be rebuildable from event history.

Projection handlers MUST be idempotent.

Duplicate event handling MUST NOT corrupt projections.

Each projection MUST maintain a checkpoint:

last_processed_event_id

Projection logic MUST include versioning:

projection_version
6. COMMAND IDEMPOTENCY INVARIANTS

Externally triggered commands MUST support idempotency.

Each command MUST include:

idempotency_key

Repeated execution with the same key MUST NOT produce duplicate mutations.

7. FINANCIAL INTEGRITY INVARIANTS
7.1 Financial Immutability

Financial records are append-only.

Forbidden:

UPDATE

DELETE

Corrections MUST use compensating ledger entries.

Financial events MUST be idempotent.

7.2 Ledger Determinism

Each financial event MUST include:

company_id
reference_id
event_type
amount
currency
timestamp

Rules:

Ledger calculations MUST be deterministic.

Financial totals MUST derive from ledger events only.

Direct mutation of balances is forbidden.

7.3 Financial Precision

Financial amounts MUST use fixed precision decimal types.

Forbidden:

floating point calculations

Currency precision MUST follow ISO currency rules.

7.4 Price Locking

Order price MUST be locked at ACCEPTED state.

Locked prices MUST NEVER change.

Adjustments MUST be recorded as separate financial events.

Historical totals MUST NOT be recalculated.

7.5 Order–Financial Coupling

Rules:

Order MUST NOT reach COMPLETED if debt > 0

Financial events MUST NOT exist before order reaches RECEIVED

Financial closure MUST be explicit and event-driven

Order financial state MUST match ledger balance

8. ORDER LIFECYCLE INVARIANTS
8.1 State Machine Enforcement

Order states MUST follow SYSTEM_STATE_MACHINE_MATRIX.md.

Rules:

Skipping states is forbidden

Illegal transitions MUST raise domain errors

Final states are immutable

Final states:

COMPLETED
CANCELLED
8.2 State Transition Rules

Every state change MUST emit a domain event.

Direct status mutation is forbidden.

State transitions MUST be validated at domain layer.

Implicit transitions are forbidden.

8.3 Concurrency Protection

State transitions MUST enforce aggregate version control.

Concurrent transitions MUST fail safely.

8.4 Cancellation Cutoff

Once order enters:

PREPARING

Trader cancellation becomes permanently disabled.

Cancellation is strictly forbidden after RECEIVED.

9. API CONTRACT INVARIANTS

APIs MUST strictly follow SYSTEM_API_CONTRACT.md.

Rules:

Response structures MUST NOT break

API versioning MUST be respected

Backward compatibility MUST be preserved

Idempotency MUST be enforced where defined

APIs MUST NOT mutate state outside defined commands

10. AUTHORIZATION INVARIANTS

RBAC MUST be enforced at:

Middleware layer

Domain layer

Rules:

Tenant validation MUST occur BEFORE permission checks

Data MUST NOT be fetched before tenant validation

Permission checks MUST NOT be bypassable

Super admin actions MUST be logged

11. DATA INTEGRITY INVARIANTS

Rules:

No orphan records allowed

Referential integrity MUST be preserved

Event and financial tables MUST never allow hard deletes

Soft deletes MUST NOT affect event history

All timestamps MUST be stored in UTC

Financial calculations MUST rely on persisted timestamps

12. MUTATION & CONSISTENCY RULES

The system strictly forbids:

Direct mutation of derived state

Direct mutation of financial totals

Cross-aggregate mutation without domain validation

Implicit state changes

Hidden side effects

All mutations MUST be explicit, validated, and traceable.

13. OBSERVABILITY & AUDIT INVARIANTS

Every critical action MUST be traceable.

Financial operations MUST be auditable.

Requirements:

correlation_id
request_id

Rules:

Event history MUST allow full reconstruction

Silent failures are forbidden

All domain errors MUST be structured

14. AGENT EXECUTION RULES

AI Agents modifying the system MUST follow:

SYSTEM_DATA_MODEL.md

SYSTEM_EVENT_MODEL.md

SYSTEM_FINANCIAL_MODEL.md

SYSTEM_API_CONTRACT.md

SYSTEM_STATE_MACHINE_MATRIX.md

Agents MUST NOT:

Invent new states

Modify immutable records

Remove tenant isolation

Introduce undocumented behavior

Skip domain validation

Bypass event emission

If ambiguity exists:

The agent MUST request clarification.

15. INFRASTRUCTURE & DEPLOYMENT CONSTRAINTS

Rules:

No production deployment without migration integrity

Schema changes MUST preserve invariants

Backups MUST preserve event & financial history

Scaling MUST NOT break tenant isolation

Replay operations MUST remain deterministic

16. ARCHITECTURAL PRECEDENCE RULE

Hierarchy of authority:

SYSTEM_INVARIANTS.md

SYSTEM_STATE_MACHINE_MATRIX.md

SYSTEM_DATA_MODEL.md

SYSTEM_EVENT_MODEL.md

SYSTEM_FINANCIAL_MODEL.md

SYSTEM_API_CONTRACT.md

Implementation details

Implementation MUST conform to this hierarchy.

FINAL RULE

If implementation contradicts invariants:

The implementation is wrong.
The invariants are correct.
The system must be corrected.
