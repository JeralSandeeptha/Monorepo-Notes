# Concepts

## Project Boundaries

Each app/lib should be:

- Independent
- Clearly scoped

Bad:

```bash
frontend imports backend logic ❌
```

Good:

```bash
frontend → shared-lib → backend API
```

<br />

## Dependency Graph

Think like this:

- frontend → ui-lib → utils
- backend → utils

This forms a graph, not just folders.

👉 Why it matters:

- Build only affected parts
- Avoid circular dependencies

<br />

## Shared Libraries

Instead of duplicating code:

- UI components
- Validation logic
- API clients

You centralize them.

Example:

```bash
libs/
 ├── ui/
 ├── auth/
 ├── data-access/
```

<br />

## Code Ownership & Boundaries

In real systems: Teams own parts of the repo

- Rules prevent bad imports

Example:

- frontend cannot directly access database layer

<br />

## Incremental Builds (Huge Concept)

Instead of rebuilding everything:

Only rebuild what changed

If you update: `libs/utils`

Then:
```bash
rebuild backend ✔
rebuild frontend ✔
```

But NOT unrelated apps.

<br />

## Affected vs Full Build

Full build → everything (slow ❌)
Affected build → only impacted parts (fast ✅)

This is where monorepos shine.

<br />

## Versioning Strategy

Two main styles:

1. Unified Version
Entire repo has one version
2. Independent Versioning
Each package has its own version

<br />

## CI/CD Optimization

Instead of:

Running all tests ❌

You:

Run only affected tests ✅

<br />

## Common Monorepo Structure

```bash
repo/
 ├── apps/
 │    ├── web-app/
 │    ├── mobile-app/
 │    ├── api/
 │
 ├── libs/
 │    ├── ui/
 │    ├── core/
 │    ├── utils/
 │
 ├── tools/
 ├── configs/
```

<br />

## Real-World Use Case

```bash
apps/
 ├── web-client (React)
 ├── admin-panel
 ├── api-gateway (Node)
 ├── java-service (Spring Boot)

libs/
 ├── ui-components
 ├── auth
 ├── api-client
 ├── shared-types
```