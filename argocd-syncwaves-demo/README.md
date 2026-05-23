# ArgoCD Sync Waves + Hooks Demo

## What are Sync Waves?

Sync waves control the **order** in which resources are applied **within each phase**.
Annotation: `argocd.argoproj.io/sync-wave: "N"`

- Lower numbers deploy first.
- Resources in the same wave deploy together.
- ArgoCD waits for a wave to be **healthy** before moving to the next.
- Default wave is `0` if not specified.

## How Waves Interact with Hooks

The full execution order is:

```
Phase 1: PreSync hooks (ordered by their sync-wave)
  └─ wave -2 → wave -1 → wave 0 ...

Phase 2: Sync resources (ordered by their sync-wave)
  └─ wave -1 → wave 0 → wave 1 → wave 2 ...

Phase 3: PostSync hooks (ordered by their sync-wave)
  └─ wave 0 → wave 1 ...
```

Hooks respect waves too! A PreSync hook at wave -2 runs before
a PreSync hook at wave -1.

## This Demo: Online Bookstore

A multi-tier bookstore app where deploy order matters:

```
PRESYNC PHASE
  wave -2  →  Check cluster readiness (hook)
  wave -1  →  Run DB schema migration (hook)

SYNC PHASE
  wave  0  →  Namespace + ConfigMap + Secret (foundation)
  wave  1  →  PostgreSQL StatefulSet + Service (database)
  wave  2  →  Redis Deployment + Service (cache layer)
  wave  3  →  Backend API Deployment + Service
  wave  4  →  Frontend Deployment + Service

POSTSYNC PHASE
  wave  0  →  Smoke test (hook)
  wave  1  →  Notify team (hook)
```

## Files

```
├── 00-presync-check-cluster.yaml     PreSync hook, wave -2
├── 01-presync-db-schema.yaml         PreSync hook, wave -1
├── 10-namespace-config.yaml          Sync wave 0 (foundation)
├── 20-postgres.yaml                  Sync wave 1 (database)
├── 30-redis.yaml                     Sync wave 2 (cache)
├── 40-backend-api.yaml               Sync wave 3 (API)
├── 50-frontend.yaml                  Sync wave 4 (UI)
├── 60-postsync-smoke-test.yaml       PostSync hook, wave 0
├── 61-postsync-notify.yaml           PostSync hook, wave 1
├── argocd-application.yaml           ArgoCD Application manifest
└── README.md
```

## How to Use

1. Push this folder to a Git repo (separate from the hooks demo).
2. Edit `argocd-application.yaml` with your repo URL.
3. `kubectl apply -f argocd-application.yaml`
4. Open ArgoCD UI → click Sync → watch the waves roll in order.

## What to Observe

- In the ArgoCD UI, you'll see resources appear in wave order.
- Each wave waits for health before the next wave starts.
- The PreSync hooks fire BEFORE any Sync wave.
- Within PreSync, wave -2 fires before wave -1.
- PostSync wave 0 (smoke test) fires before wave 1 (notify).
- Try changing a wave number and see how the order shifts.
