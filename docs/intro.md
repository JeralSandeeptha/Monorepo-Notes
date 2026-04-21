# What is a Monorepo

A monorepo (monolithic repository) is a single Git repository that contains multiple projects.

Monorepo is NOT about one repo. It’s about managing dependencies and change efficiently at scale.

Instead of:

```bash
repo-frontend/
repo-backend/
repo-shared-lib/
```

You have:

```bash
repo/
 ├── apps/
 │    ├── frontend/
 │    ├── backend/
 │
 ├── libs/
 │    ├── shared-ui/
 │    ├── utils/
```

Key Idea: One repo → many apps + shared code

<br />

## 🔥 Problems Monorepos Solve

- Code duplication
- Dependency mismatch
- Version conflicts
- Hard refactoring across repos

<br />

## ⚠️ Problems of Monorepos

Don’t romanticize it.

- Slow builds (if not optimized)
- Complex tooling
- Requires strict architecture rules
- Hard onboarding if messy

<br />
