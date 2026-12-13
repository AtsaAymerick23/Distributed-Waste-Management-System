# Tenant CRUD guide (Feature 15)

**Service:** API Gateway · **Owners (DOC):** Yann Aymerick and Tamasang Jesse-Francis · **IMP:** Yann Aymerick and Soufouo Tembe​​g Christian · **Status:** design draft, pending implementation and contract review

> This page documents the planned tenant-management capability. The repository currently assigns it to Feature 15 (`feat/obj3/tenant-crud`), dependent on Feature 12 (JWT login & refresh), for Week 3. Endpoint names, persistence, and exact authorization rules must be confirmed against the implementation before this page is marked stable.

## What tenancy means in DWMS

Tenancy lets multiple municipalities or districts use one DWMS deployment while keeping each authority's users and operational data within its own jurisdiction. A **tenant** is the organizational boundary; a **membership** connects a user to a tenant and a role. Tenant CRUD manages tenant records. Membership and role policy belong to Feature 16 (RBAC & membership), while enforcing the boundary on every data access belongs to Feature 17 (tenant isolation proof).

Tenant identity must come from trusted authenticated context and be checked by the server. A client-supplied tenant identifier is not proof of access. Tenant filtering must apply to reads, writes, nested resources, and background/event flows that carry tenant-owned data. A tenant administrator must not gain access to another tenant by changing an identifier.

## Scope and ownership

Feature 15 covers creating, retrieving, updating, listing, and (if approved) deactivating tenant records through the gateway. It does not define user login, membership role semantics, or the complete isolation mechanism. Deletion behavior, tenant slug uniqueness, immutable fields, pagination, and who may create tenants remain contract decisions until agreed with the RBAC and isolation teams.

## Planned request flow

```mermaid
flowchart LR
  A[Authorized operator] -->|HTTPS + access token| G[API Gateway]
  G -->|authenticate and authorize| T[Tenant CRUD]
  T --> D[(Tenant records)]
  G -->|tenant context on protected requests| S[DWMS services]
  S -->|scope every operation| X[Tenant-owned data]
  R[Feature 16: RBAC] -. role policy .-> G
  I[Feature 17: isolation proof] -. verifies boundary .-> S
```

The exact storage owner and internal service boundary are implementation decisions. Services must not query another service's database directly; agree on the tenant context contract and propagation mechanism with service owners.

## Implementation plan

1. **Agree the contract:** confirm tenant fields, lifecycle, authorization matrix, error shape, and whether tenant CRUD is gateway-owned or delegated. Coordinate with JWT Feature 12 and Feature 16.
2. **Implement tenant records and CRUD:** validate inputs, enforce uniqueness and lifecycle rules, and return a consistent response/error format. Avoid exposing internal fields.
3. **Propagate trusted context:** establish how authenticated tenant context reaches downstream services, including asynchronous work where applicable.
4. **Integrate and prove boundaries:** work with Feature 17 to exercise cross-tenant read/write attempts and verify denial; work with Feature 15 TEST on CRUD behavior.
5. **Update this guide after implementation:** replace provisional details with the actual API, schema, configuration, commands, examples, and known gaps. Keep the docs and implementation contract in sync.

## Coordination

| Partner | We need from them | They should expect from Tenant CRUD |
|---|---|---|
| Feature 12 — JWT login & refresh | Token claims and authenticated user identity available to the gateway | Tenant operations depend on authenticated identity; report mismatches in claims/context early |
| Feature 16 — RBAC & membership | Roles, membership model, permission matrix, and tenant-admin rules | Tenant CRUD exposes tenant lifecycle operations for their policy to authorize; we will share proposed fields and operations for review |
| Feature 17 — tenant isolation proof | Required context/guard contract and cross-tenant attack cases | Stable tenant identifiers and documented request semantics to target; timely notice of contract changes |
| Feature 15 TEST — tenant E2E | Acceptance cases, expected errors, and setup assumptions | Endpoint and payload contract, implementation changes, and reproducible local setup |
| Other service teams | How they receive tenant context and scope owned resources | Early coordination on propagation; no assumption that tenant CRUD alone isolates their data |

Share a short contract proposal before implementation locks endpoint or schema choices. Record unresolved decisions here or in the relevant ADR, rather than treating draft examples as shipped behavior.

## Security and behavior checklist

- Require a valid authenticated identity for administrative operations.
- Authorize every operation server-side; never trust a request body/header tenant ID alone.
- Validate and normalize tenant input; define uniqueness and immutable fields.
- Avoid leaking whether another tenant's private resource exists; agree consistent `403`/`404` behavior with the API contract.
- Audit tenant creation, updates, and lifecycle changes where the platform's audit policy requires it.
- Ensure tenant context is preserved or explicitly re-established in asynchronous jobs and events.
- Test cross-tenant access, missing context, forged context, and tenant changes during updates.

## API and data contract

**Not yet finalized.** The API specification should be added under `docs/api/` when paths and schemas are agreed. At minimum, document list/detail/create/update/lifecycle operations, required permissions, validation, pagination, and error responses. Do not copy speculative endpoint examples into client documentation.

## Validation and release

Before the implementation is considered documented, verify this page against the code and tests, link the agreed OpenAPI contract, document local run/test commands, and build the site with `mkdocs build --strict`. The broader tenancy milestone is not safe to call complete until Feature 17 isolation tests pass.

## Related

- [Documentation contribution policy](../CONTRIBUTING-docs.md)
- [Group 3 member assignments](../../GROUP-THREE-MEMBERS.md)
- [Feature catalogue: Group 3 — Tenancy](../../SUB_MODULES.md#group-3--tenancy-3-features-9-modules)
- [DWMS Objective 3](../../README.md#-project-objectives)
