# Parallel Completion — fixed count

## Cel
Wykonać N identycznych zadań równolegle (`completions: N, parallelism: M`).

## Prereqs
- Działający klaster (k3d / kind).

## Manifest
- `job.yaml` — Job `parallel-completion`: `completions: 10`, `parallelism: 5`, `backoffLimit: 0`, image `busybox`.

## Linki
- [Job patterns](https://kubernetes.io/docs/concepts/workloads/controllers/job/#job-patterns)
