# NX Commands

## 🚀  Workspace & Setup

Create a new monorepo

```bash
npx create-nx-workspace@latest my-workspace
```

Add Nx to existing project

```bash
npx nx@latest init
```

<br />

📦 Generate Apps & Libraries

Create app

```bash
nx g app my-app
```

Create library

```bash
nx g lib my-lib
```

With specific tech

```bash
nx g @nx/react:app web
nx g @nx/node:app api
nx g @nx/js:lib shared-utils
```

👉 This enforces: Structure, Naming, Best practices

<br />

## ▶️ Run / Serve Projects

Start app

```bash
nx serve my-app
```

Run any target

```bash
nx run my-app:build
nx run my-app:test
nx run my-app:lint
```

<br />

## 🧠 AFFECTED

Run build only for affected projects

```bash
nx affected:build
```

Run tests only where needed

```bash
nx affected:test
```

See what is affected

```bash
nx affected:graph
```

👉 This is the core reason Nx exists

<br />

## 📊 Dependency Graph

Visualize project relationships
nx graph

👉 Helps you understand: Who depends on what, Architecture issues

<br />

## ⚡ Run Multiple Tasks

Run same task across all projects

```bash
nx run-many --target=build --all
```

Run for selected projects

```bash
nx run-many --target=test --projects=app1,app2
```

<br />

## 🧱 Build & Test

```bash
nx build my-app
nx test my-app
nx lint my-app
```

<br />

## 🧠 Caching (Silent Superpower)

Reset cache

```bash
nx reset
```

👉 Useful when:

- Weird build issues
- Cache inconsistency

<br />

## 🔍 Format & Code Quality

```bash
nx format:write
nx format:check
```

<br />

## 🧩 Workspace Info

List projects

```bash
nx show projects
```

Show project details

```bash
nx show project my-app
```

<br />

## 🔐 Enforce Boundaries (Advanced but Important)

Usually configured, but command:

```bash
nx lint
```

👉 This enforces:

- No illegal imports
- Clean architecture

<br />

## ⚙️ Migrations / Updates

```bash
nx migrate latest
nx migrate --run-migrations
```

<br />

## 🔥 Plugins (When Expanding)

```bash
nx add @nx/react
nx add @nx/node
```
