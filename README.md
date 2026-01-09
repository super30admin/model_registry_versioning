# Week 12 — Day 2: Model Registry & Versioning

## Goal
Understand why production ML needs a **model registry** and how to implement one (locally):
- register trained models with metadata + metrics
- version models deterministically
- promote models through stages (`staging` → `production`)
- reproduce and audit: “what model served this prediction?”

This lab is offline and uses the filesystem as the registry backend.

## Outcome
By the end you will be able to:
- Define a minimal model registry data model (run, model version, stage)
- Compute a **model version id** from artifacts/config (hash)
- Implement `register_model()`, `list_models()`, `promote_model()`
- Enforce gates for promotion (metric threshold + metadata checks)
- Explain how this maps to MLflow/DVC/registry systems

## How to Start
Open:
- `registry_student_lab.ipynb`

Run top-to-bottom.

## Lab Rules
- Offline-only.
- Deterministic RNG.
- No hardcoded outputs.

## Out of Scope
- MLflow server / UI
- Real artifact stores (S3/GCS)
- Full lineage/feature store integration

---

## Sections / Tasks

### 0 — Registry layout
- Define a directory structure:
  - `registry/models/<name>/versions/<version_id>/...`
  - `registry/models/<name>/stages/<stage>.txt` (pointer)

### 1 — Register
- Save artifacts + `metadata.json` (config, metrics, timestamp)
- Compute a stable `version_id` (hash)

### 2 — Resolve + list
- List versions and read metadata
- Resolve stage pointers

### 3 — Promote
- Enforce promotion rules:
  - metric gate (e.g. accuracy >= threshold)
  - required metadata fields
- Update stage pointer atomically

### 4 — Audit
- Show how to retrieve the exact artifacts for `production`
- Show what changed between two versions

---

## Submission Expectations
- Completed notebook
- Registered 2+ versions and promoted one to `production`
- Demonstrated a failed promotion gate and fixed it

## Stretch Problems
- Add rollback (promote previous `production` back).
- Add a simple changelog diff between metadata files.
- Add “canary” stage and rule-based routing.
